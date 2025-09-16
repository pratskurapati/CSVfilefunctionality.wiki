-------------CLMemberNotificationsService------------

@Slf4j
@Service
public class CLMemberNotificationsService {

    private final CLMemberNotificationsClient clMemberNotificationsClient;

    @Autowired
    CLMemberNotificationsService(CLMemberNotificationsClient clMemberNotificationsClient) {
        this.clMemberNotificationsClient = clMemberNotificationsClient;
    }

    public ResponseEntity<Void> postApplicationActivityEvent(MessageHeaders messageHeaders, ApplicationEvent applicationEvent) {
        return Mono.just(buildApplicationActivityRequest(messageHeaders, applicationEvent))
                .doOnNext(request -> log.info("request {} ", request))
                .flatMap(clMemberNotificationsClient::postApplicationActivityRequest)
                .doOnSuccess(resp -> log.info("postApplicationActivityEvent succeeded for {} - {}", kv(Constants.LOG_APPLICATION_ID, applicationEvent.getId()), kv("statusCode", resp.getStatusCode())))
                .doOnError(error -> log.error("postApplicationActivityEvent failed for {} - {}", kv(Constants.LOG_APPLICATION_ID, applicationEvent.getId()), kv("error", error.getMessage())))
                .block();
    }

    public ApplicationActivityRequest buildApplicationActivityRequest(MessageHeaders messageHeaders, ApplicationEvent applicationEvent) {
        List<Applicant> applicants = buildApplicantList(applicationEvent);
        String eventTimeStampString = Utils.getMessageHeaderValue(messageHeaders, Constants.HEADER_USAA_EVENT_TS);
        ApplicationActivityRequest applicationActivityRequest = ApplicationActivityRequest.builder()
                .applicationId(applicationEvent.getId())
                .applicationCreatedOn(DateTimeUtil.timeStampStringToISO8601(applicationEvent.getCreatedDate().toString()))
                .eventName(String.valueOf(applicationEvent.getState()))
                .eventCreatedOn(DateTimeUtil.timeStampStringToISO8601(eventTimeStampString))
                .applicants(applicants)
                .loanPurpose(String.valueOf(applicationEvent.getLoanPurpose()))
                .loanType(String.valueOf(applicationEvent.getLoanType()))
                .build();

        Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
        var violations = validator.validate(applicationActivityRequest);
        if (!violations.isEmpty()) {
            violations.forEach(v -> {
                log.error("Validation error: {}", kv(v.getPropertyPath().toString(), v.getMessage()));
            });
            throw new RuntimeException("There is validation error when constructing an application activity request payload");
        }
        return applicationActivityRequest;
    }

    public List<Applicant> buildApplicantList(ApplicationEvent applicationEvent) {
        ArrayList<Applicant> applicants = new ArrayList<>();
        applicationEvent.getApplicants().forEach(ap -> {
            Applicant applicant = Applicant.builder()
                    .memberGuid(ap.getMemberGuid())
                    .type(String.valueOf(ap.getType()))
                    .build();
            applicants.add(applicant);
        });
        return applicants;
    }
}
-------------------------------------------------------------------------
-----------ConsumerService-----------
 */
@Slf4j
@KafkaListener(topics = "evt_banking_consumerlending_applicationactivity")
@Service
public class ConsumerService {

    private final CLMemberNotificationsService clMemberNotificationsService;
    private final ConsumerMetricsRegistry metricsRegistry;

    @Autowired
    ConsumerService(CLMemberNotificationsService clMemberNotificationsService, ConsumerMetricsRegistry metricsRegistry) {
        this.clMemberNotificationsService = clMemberNotificationsService;
        this.metricsRegistry = metricsRegistry;
    }

    @KafkaHandler
    public void consumeTopicCreatedEvent(@Payload final ApplicationEvent applicationEvent, @Headers MessageHeaders headers) {
        EventActivityLogData eventActivityLogData = createTransactionActivityLogData(applicationEvent, headers);
        long startTimeStamp = System.currentTimeMillis();

        incrementCounter(eventActivityLogData);
        Mono.just(applicationEvent)
                .flatMap(event -> Mono.just(clMemberNotificationsService.postApplicationActivityEvent(headers, event)))
                .doOnSuccess(resp -> logProcessSuccess(eventActivityLogData))
                .subscribe(resp -> {
                        },
                        error -> {
                            if (StringUtils.isBlank(eventActivityLogData.getFailureReason())) {
                                eventActivityLogData.setFailureReason(error.getMessage());
                            }
                            logAndRecordProcessingFailure(eventActivityLogData);
                        },
                        () -> metricsRegistry.recordConsumerEventProcessingTime(startTimeStamp, "Consumer total processing time :: {}"));
    }

    @KafkaHandler(isDefault = true)
    public void consumeOther(Object o) {
        log.warn("Received unsupported message: {}", o);
    }

    private String getHeaderValue(MessageHeaders headers, String key) {
        return Utils.getMessageHeaderValue(headers, key);
    }

    private EventActivityLogData createTransactionActivityLogData(ApplicationEvent event,
                                                                  MessageHeaders headers) {
        return EventActivityLogData.builder()
                .eventName(event.getState().name())
                .usaaEventId(getHeaderValue(headers, Constants.HEADER_USAA_EVENT_ID))
                .usaaEventTs(getHeaderValue(headers, Constants.HEADER_USAA_EVENT_TS))
                .applicationId(getHeaderValue(headers, Constants.HEADER_USAA_KAFKA_EVENT_TRACKER_KAFKA_KEY))
                .failureReason("")
                .build();
    }


    private void incrementCounter(EventActivityLogData eventActivityLogData) {
        metricsRegistry.incrementConsumerTotalEventsCounter();
    }

    private void logProcessSuccess(EventActivityLogData eventActivityLogData) {
        log.info(Constants.LOG_TRANSACTION_ACTIVITY_PROCESS_SUCCESS_PREFIX + " {}, {}, {}, {}",
                kv(Constants.LOG_CLOE_EVENT, eventActivityLogData.getEventName()),
                kv(Constants.LOG_APPLICATION_ID, eventActivityLogData.getApplicationId()),
                kv(Constants.LOG_USAA_EVENT_ID, eventActivityLogData.getUsaaEventId()),
                kv(Constants.LOG_TRANSACTION_TIME, eventActivityLogData.getUsaaEventTs())
        );
    }

    private void logAndRecordProcessingFailure(EventActivityLogData eventActivityLogData) {
        metricsRegistry.incrementConsumerFailureCounter();
        log.error(Constants.LOG_TRANSACTION_ACTIVITY_PROCESS_ERROR_PREFIX + " {}, {}, {}, {} - {}",
                kv(Constants.LOG_CLOE_EVENT, eventActivityLogData.getEventName()),
                kv(Constants.LOG_APPLICATION_ID, eventActivityLogData.getApplicationId()),
                kv(Constants.LOG_USAA_EVENT_ID, eventActivityLogData.getUsaaEventId()),
                kv(Constants.LOG_TRANSACTION_TIME, eventActivityLogData.getUsaaEventTs()),
                kv(Constants.LOG_FAILURE_REASON, eventActivityLogData.getFailureReason())
        );
    }
}
-----------------------------------------------------------------
---------ProducerService---------

@Slf4j
@Validated
@Profile("!prod")
public class ProducerService {


    @Value("${spring.kafka.template.default-topic}")
    String topic;

    /**
     * This bean is created as part of the Spring autoconfiguration, and will be autowired
     * into this service through constructor injection.
     */
    private final KafkaTemplate<Object, Object> producer;

    @Autowired
    public ProducerService(KafkaTemplate<Object, Object> producer) {
        this.producer = producer;
    }


    public CompletableFuture<SendResult<Object, Object>> sendCreateTopicCommand(@Valid @NotNull ApplicationEvent clEvent, String key, List<Header> headers) {
        log.info("send consumer lending event: {}", clEvent);
        ProducerRecord<Object, Object> record = new ProducerRecord<>(topic, null, key, clEvent, headers);
        return producer.send(record);
    }
}
----------------------------------------------------
-------DateTimeUtil-------

public class DateTimeUtil {
    private static final DateTimeFormatter ISO8601_FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'")
            .withZone(ZoneOffset.UTC);

    public static String timeStampStringToISO8601(String timeStampString) {
        long timeStamp = Long.parseLong(timeStampString);
        return ISO8601_FORMATTER.format(Instant.ofEpochMilli(timeStamp));
    }
}
------------------------------------------------
-----------Utils--------

public class Utils {
    public static String getMessageHeaderValue(MessageHeaders headers, String key) {
        if (headers == null || key == null) {
            return null;
        }
        Object value = headers.get(key);
        if (value == null) return null;
        else return new String((byte[]) value);
    }

    public static String getKafkaHeaderValue(Headers headers, String key) {
        if (headers == null || key == null) {
            return null;
        }
        for (org.apache.kafka.common.header.Header header : headers) {
            if (key.equals(header.key())) {
                byte[] value = header.value();
                return value != null ? new String(value) : null;
            }
        }
        return null;
    }

    public static String getBranchName() {
        // Check the BRANCH_NAME environment variable
        String branchName = System.getenv("BRANCH_NAME");
        if (branchName != null && !branchName.isEmpty()) {
            return branchName;
        }

        // If BRANCH_NAME is not set, retrieve the branch name from the Git repository
        try {
            String headContent = Files.readString(Paths.get(".git/HEAD")).trim();
            if (headContent.startsWith("ref:")) {
                return "local_" + headContent.substring(headContent.lastIndexOf("/") + 1);
            }
        } catch (IOException e) {
            throw new RuntimeException("Failed to retrieve the Git branch name", e);
        }

        return "unknown"; // Default value if branch name cannot be determined
    }

}