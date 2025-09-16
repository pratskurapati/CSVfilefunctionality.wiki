---------------ConsumerMetricsRegistry-----------

@Slf4j
@Component
public class ConsumerMetricsRegistry {
    private static final String CONSUMER_TOTAL_EVENTS_COUNTER = "bk-cl-loan-activity-kafka-consumer_events_processed";
    private static final String CONSUMER_FAILURE_COUNTER = "bk-cl-loan-activity-kafka-consumer_events_processed_failure";
    private static final String CONSUMER_EVENT_PROCESSING_TIMER = "bk-cl-loan-activity-kafka-consumer_events_processing_timer";

    private final Counter consumerTotalEventsCounter;
    private final Counter consumerFailureCounter;
    private final Timer consumerEventProcessingTimer;

    @Autowired
    public ConsumerMetricsRegistry(MeterRegistry meterRegistry) {
        this.consumerFailureCounter = meterRegistry.counter(CONSUMER_FAILURE_COUNTER);
        this.consumerTotalEventsCounter = meterRegistry.counter(CONSUMER_TOTAL_EVENTS_COUNTER);

        this.consumerEventProcessingTimer = Timer.builder(CONSUMER_EVENT_PROCESSING_TIMER)
                .sla(   Duration.ofMillis(100),
                        Duration.ofMillis(200),
                        Duration.ofMillis(300),
                        Duration.ofMillis(400),
                        Duration.ofMillis(500),
                        Duration.ofMillis(1000),
                        Duration.ofMillis(2000),
                        Duration.ofMillis(3000),
                        Duration.ofMillis(4000),
                        Duration.ofMillis(5000),
                        Duration.ofMillis(10000),
                        Duration.ofMillis(20000),
                        Duration.ofMillis(30000)
                )
                .register(meterRegistry);
    }

    public void incrementConsumerTotalEventsCounter() {
        log.debug("incrementConsumerTotalCloeEventsCounter");
        consumerTotalEventsCounter.increment();
    }

    public void incrementConsumerFailureCounter() {
        log.debug("incrementConsumerFailureCloeEventCounter");
        consumerFailureCounter.increment();
    }

    public void recordConsumerEventProcessingTime(long startTime, String logMsg) {
        long totalTime = System.currentTimeMillis() - startTime;
        log.debug(logMsg, totalTime);
        consumerEventProcessingTimer.record(totalTime, TimeUnit.MILLISECONDS);
    }

}

------------------------------------------------------------------------
----------------ClEvent-------------

@Data
public class ClEvent {
    private String id;
    private long createdDate;
    private String createdBy;
    private Long lastModifiedDate;
    private String lastModifiedBy;
    private Long submissionDate;
    private List<AmlSubmission> amlSubmission;
    private String state;
    private String originationChannel;
    private String paycheckFrequency;
    private String purchaseSource;
    private BigDecimal requestedAmount;
    private List<Applicant> applicants;
    private String loanPurpose;
    private String loanType;
    private String specialCategory;
    private String useOfFunds;
    private String originationTerritory;
    private Integer sessionRiskScore;
    private Boolean isLoanAccountBankError;
    private SecuredDetails securedDetails;
    private RefinanceInformation refinanceInformation;
    private ProductDetails productDetails;

    // Getters and Setters

    @Data
    public static class AmlSubmission {
        private String id;
        private String memberGuid;
        private List<Response> responses;

        // Getters and Setters

        @Data
        public static class Response {
            private String question;
            private String answer;

            // Getters and Setters
        }
    }

    @Data
    public static class Applicant {
        private String id;
        private String applicationId;
        private String memberGuid;
        private boolean hasPowerOfAttorney;
        private String type;
        private boolean isValidationMember;
        private boolean isIntentToApplyForJointCredit;
        private boolean isFirstBankProduct;

        // Getters and Setters
    }

    @Data
    public static class SecuredDetails {
        private boolean isTradingInCollateral;
        private BigDecimal tradeInMonthlyPayment;
        private Boolean isLeaseBuyOut;
        private BigDecimal leaseMonthlyPayment;
        private Collateral collateral;
        private Boolean isDwellingOrResidence;
        private String plannedPurchaseWindow;

        // Getters and Setters

        @Data
        public static class Collateral {
            private String displayAgeCategory;

            // Getters and Setters
        }
    }
    @Data
    public static class RefinanceInformation { // New class
        private List<Account> accounts;
        private Object cashout;

        // Getters and Setters

        @Data
        public static class Account { // Nested class
            private String loanAccountId;
            private String displayAccountNumber;
            private String accountHolderGuid;
            private BigDecimal payoffAmount;
            private String payoffDate;
            private String recipientId;
            private BigDecimal monthlyPayment;

            // Getters and Setters
        }
    }

    @Data
    public static class ProductDetails {
        private BigDecimal minimumAmount;
        private BigDecimal maximumAmount;

        // Getters and Setters
    }
}
--------------------------------------------------------------
----------CreateTopic-----------

@JsonAutoDetect(fieldVisibility = Visibility.ANY)
@JsonInclude(JsonInclude.Include.NON_DEFAULT)
@JsonIgnoreProperties(ignoreUnknown = true)
@Accessors(fluent = true)
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CreateTopic {
  @NotNull @NotBlank private String requestId;

  @NotNull @NotBlank private String taskId;

  @NotNull @NotBlank private String clusterId;

  @NotNull @NotBlank private String topicName;

  @NotNull @Positive private Integer partitions;

  @NotNull @Positive Long retentionMillis;

  @NotNull @NotBlank private String dataOwner;

  @Nullable
  @AvroDefault("null")
  private String wolfpack;

  @NotNull private Boolean isSensitive;

  @NotNull @NotBlank private String assignmentGroup;

  @NotNull @NotBlank private String tpmApplicationUuid;

  @Nullable
  @AvroDefault("null")
  private String cosa;
}