
-------------EventHelper----------
@Slf4j
public class EventHelper {

    static Random random = new Random();
    /**
     * Validates and generates a ClEvent object with default values for missing fields.
     *
     * @param clEvent The ClEvent object to validate and generate.
     * @return A validated and generated ClEvent object.
     */
    public static ClEvent validateAndGenerateClEvent(ClEvent clEvent) {

        if (clEvent == null) {
            clEvent = new ClEvent();
        }

        // Check and generate ID
        if (clEvent.getId() == null || clEvent.getId().isEmpty()) {
            clEvent.setId(String.valueOf((long) (Math.random() * 1_000_000_000L)));
        }

        // Check and generate Created Date
        if (clEvent.getCreatedDate() == 0) {
            clEvent.setCreatedDate(Instant.now().toEpochMilli());
        }

        // Check and generate Created By
        if (clEvent.getCreatedBy() == null || clEvent.getCreatedBy().isEmpty()) {
            clEvent.setCreatedBy("UN99999");
        }

        // Check and generate Last Modified Date
        if (clEvent.getLastModifiedDate() == null) {
            clEvent.setLastModifiedDate(Instant.now().toEpochMilli());
        }

        // Check and generate Last Modified By
        if (clEvent.getLastModifiedBy() == null || clEvent.getLastModifiedBy().isEmpty()) {
            clEvent.setLastModifiedBy("UN99999");
        }

        // Check and generate Submission Date
        if (clEvent.getSubmissionDate() == null) {
            clEvent.setSubmissionDate(Instant.now().toEpochMilli());
        }
        String memberGuid = UUID.randomUUID().toString();

        // Validate and generate AmlSubmission
        clEvent.setAmlSubmission(EventHelper.validateAndGenerateAmlSubmissions(clEvent.getAmlSubmission()));

        // Check and set default values for other fields
        if (clEvent.getState() == null || clEvent.getState().isEmpty()) {
            clEvent.setState("Default State");
        }
        if (clEvent.getOriginationChannel() == null || clEvent.getOriginationChannel().isEmpty()) {
            clEvent.setOriginationChannel("Default Channel");
        }
        // Validate and set default for purchaseSource
        if (clEvent.getPurchaseSource() == null || clEvent.getPurchaseSource().isEmpty()) {
            clEvent.setPurchaseSource("Default Purchase Source");
        }

        // Validate and set default for paycheckFrequency
        if (clEvent.getPaycheckFrequency() == null || clEvent.getPaycheckFrequency().isEmpty()) {
            clEvent.setPaycheckFrequency("Default Frequency");
        }

        // Validate and set default for requestedAmount
        if (clEvent.getRequestedAmount() == null || clEvent.getRequestedAmount().compareTo(BigDecimal.ZERO) <= 0) {
            clEvent.setRequestedAmount(BigDecimal.valueOf(1000.99)); // Default amount
        }

        // Validate and generate Applicants
        clEvent.setApplicants(EventHelper.validateAndGenerateApplicants(clEvent.getApplicants()));

        if (clEvent.getLoanPurpose() == null || clEvent.getLoanPurpose().isEmpty()) {
            clEvent.setLoanPurpose("Default Purpose");
        }
        if (clEvent.getLoanType() == null || clEvent.getLoanType().isEmpty()) {
            clEvent.setLoanType("Default Type");
        }
        // Validate and set default for specialCategory
        if (clEvent.getSpecialCategory() == null || clEvent.getSpecialCategory().isEmpty()) {
            clEvent.setSpecialCategory("Default Special Category");
        }

        // Validate and set default for useOfFunds
        if (clEvent.getUseOfFunds() == null || clEvent.getUseOfFunds().isEmpty()) {
            clEvent.setUseOfFunds("Default Use of Funds");
        }

        // Validate and set default for originationTerritory
        if (clEvent.getOriginationTerritory() == null || clEvent.getOriginationTerritory().isEmpty()) {
            clEvent.setOriginationTerritory("Default Origination Territory");
        }
        // Validate and set default for sessionRiskScore
        if (clEvent.getSessionRiskScore() == null || clEvent.getSessionRiskScore() <= 0) {
            clEvent.setSessionRiskScore(50); // Default risk score
        }
        // Validate and set default for isLoanAccountBankError
        if (clEvent.getIsLoanAccountBankError() == null) {
            clEvent.setIsLoanAccountBankError(false);
        }
        clEvent.setSecuredDetails(EventHelper.validateAndGenerateSecuredDetails(clEvent.getSecuredDetails()));
        clEvent.setRefinanceInformation(
                EventHelper.validateAndGenerateRefinanceInformation(clEvent.getRefinanceInformation()));
        clEvent.setProductDetails(EventHelper.validateAndGenerateProductDetails(clEvent.getProductDetails()));
        return clEvent;
    }


    public static List<ClEvent.AmlSubmission> validateAndGenerateAmlSubmissions(List<ClEvent.AmlSubmission> amlSubmissions) {
    if (amlSubmissions == null || amlSubmissions.isEmpty()) {
        amlSubmissions = new ArrayList<>();
        amlSubmissions.add(new ClEvent.AmlSubmission());
    }

    for (ClEvent.AmlSubmission amlSubmission : amlSubmissions) {
        if (amlSubmission == null) {
            amlSubmission = new ClEvent.AmlSubmission();
        }

        // Check and generate ID
        if (amlSubmission.getId() == null || amlSubmission.getId().isEmpty()) {
            amlSubmission.setId(generate27DigitNumber());
        }

        // Check and generate Member GUID
        if (amlSubmission.getMemberGuid() == null || amlSubmission.getMemberGuid().isEmpty()) {
            amlSubmission.setMemberGuid(UUID.randomUUID().toString());
        }

        // Check and generate Responses
        if (amlSubmission.getResponses() == null || amlSubmission.getResponses().isEmpty()) {
            List<ClEvent.AmlSubmission.Response> responses = new ArrayList<>();
            for (int i = 0; i < 2; i++) { // Generate 2 mock responses
                ClEvent.AmlSubmission.Response response = new ClEvent.AmlSubmission.Response();
                response.setQuestion("Mock Question " + (i + 1));
                response.setAnswer("Mock Answer " + (i + 1));
                responses.add(response);
            }
            amlSubmission.setResponses(responses);
        } else {
            // Validate existing responses
            for (ClEvent.AmlSubmission.Response response : amlSubmission.getResponses()) {
                if (response.getQuestion() == null || response.getQuestion().isEmpty()) {
                    response.setQuestion("Default Question");
                }
                if (response.getAnswer() == null || response.getAnswer().isEmpty()) {
                    response.setAnswer("Default Answer");
                }
            }
        }
    }

    return amlSubmissions;
}

    private static String generate27DigitNumber() {

        StringBuilder number = new StringBuilder("1"); // Ensure the first digit is not zero
        for (int i = 1; i < 27; i++) {
            number.append(random.nextInt(10)); // Append random digits (0-9)
        }
        return number.toString();
    }

    public static List<ClEvent.Applicant> validateAndGenerateApplicants(List<ClEvent.Applicant> applicants) {
        if (applicants == null || applicants.isEmpty()) {
            applicants = new ArrayList<>();
            applicants.add(new ClEvent.Applicant());
        }

        for (ClEvent.Applicant applicant : applicants) {
            if (applicant == null) {
                applicant = new ClEvent.Applicant();
            }

            // Check and generate ID
            if (applicant.getId() == null || applicant.getId().isEmpty()) {
                applicant.setId(UUID.randomUUID().toString());
            }

            // Check and generate Application ID
            if (applicant.getApplicationId() == null || applicant.getApplicationId().isEmpty()) {
                applicant.setApplicationId(UUID.randomUUID().toString());
            }

            // Check and generate Member GUID
            if (applicant.getMemberGuid() == null || applicant.getMemberGuid().isEmpty()) {
                applicant.setMemberGuid(UUID.randomUUID().toString());
            }

            // Set default values for boolean fields
            if (!applicant.isHasPowerOfAttorney()) {
                applicant.setHasPowerOfAttorney(false);
            }
            if (!applicant.isValidationMember()) {
                applicant.setValidationMember(false);
            }
            if (!applicant.isIntentToApplyForJointCredit()) {
                applicant.setIntentToApplyForJointCredit(false);
            }
            if (!applicant.isFirstBankProduct()) {
                applicant.setFirstBankProduct(false);
            }

            // Check and set default type if missing
            if (applicant.getType() == null || applicant.getType().isEmpty()) {
                applicant.setType("Default Type");
            }
        }

        return applicants;
    }




    public static ClEvent.SecuredDetails validateAndGenerateSecuredDetails(ClEvent.SecuredDetails securedDetails) {
        if (securedDetails == null) {
            securedDetails = new ClEvent.SecuredDetails();
        }

        // Check and set default for isTradingInCollateral
        if (!securedDetails.isTradingInCollateral()) {
            securedDetails.setTradingInCollateral(false);
        }

        // Check and set default for tradeInMonthlyPayment
        if (securedDetails.getTradeInMonthlyPayment() == null || securedDetails.getTradeInMonthlyPayment().compareTo(BigDecimal.ZERO) < 0) {
            securedDetails.setTradeInMonthlyPayment(BigDecimal.ZERO);
        }

        // Check and set default for isLeaseBuyOut
        if (securedDetails.getIsLeaseBuyOut() == null) {
            securedDetails.setIsLeaseBuyOut(false);
        }

        // Check and set default for leaseMonthlyPayment
        if (securedDetails.getLeaseMonthlyPayment() == null) {
            securedDetails.setLeaseMonthlyPayment(BigDecimal.ZERO);
        }

        // Check and set default for isDwellingOrResidence
        if (securedDetails.getIsDwellingOrResidence() == null) {
            securedDetails.setIsDwellingOrResidence(false);
        }

        // Check and set default for plannedPurchaseWindow
        if (securedDetails.getPlannedPurchaseWindow() == null || securedDetails.getPlannedPurchaseWindow().isEmpty()) {
            securedDetails.setPlannedPurchaseWindow("Default Purchase Window");
        }

        // Validate and generate Collateral
        securedDetails.setCollateral(validateAndGenerateCollateral(securedDetails.getCollateral()));

        return securedDetails;
    }

    private static ClEvent.SecuredDetails.Collateral validateAndGenerateCollateral(ClEvent.SecuredDetails.Collateral collateral) {
        if (collateral == null) {
            collateral = new ClEvent.SecuredDetails.Collateral();
        }

        // Check and set default for displayAgeCategory
        if (collateral.getDisplayAgeCategory() == null || collateral.getDisplayAgeCategory().isEmpty()) {
            collateral.setDisplayAgeCategory("Default Age Category");
        }

        return collateral;
    }

    public static ClEvent.RefinanceInformation validateAndGenerateRefinanceInformation(ClEvent.RefinanceInformation refinanceInformation) {
        if (refinanceInformation == null) {
            refinanceInformation = new ClEvent.RefinanceInformation();
        }

        // Validate and generate accounts
        if (refinanceInformation.getAccounts() == null) {
            refinanceInformation.setAccounts(new ArrayList<>());
        }
        if (refinanceInformation.getAccounts().isEmpty()) {
            refinanceInformation.getAccounts().add(new ClEvent.RefinanceInformation.Account());
        }

        for (ClEvent.RefinanceInformation.Account account : refinanceInformation.getAccounts()) {
            if (account.getLoanAccountId() == null || account.getLoanAccountId().isEmpty()) {
                account.setLoanAccountId(UUID.randomUUID().toString());
            }
            if (account.getPayoffDate() == null || account.getPayoffDate().isEmpty()) {
                account.setPayoffDate("Default Payoff Date");
            }
            if (account.getRecipientId() == null || account.getRecipientId().isEmpty()) {
                account.setRecipientId(UUID.randomUUID().toString());
            }
        }


        // Validate and set default for cashout
        if (refinanceInformation.getCashout() == null) {
            refinanceInformation.setCashout("Default Cashout");
        }

        return refinanceInformation;
    }

    public static ClEvent.ProductDetails validateAndGenerateProductDetails(ClEvent.ProductDetails productDetails) {

        if (productDetails == null) {
            productDetails = new ClEvent.ProductDetails();
        }

        // Validate and set default for minimumAmount
        if (productDetails.getMinimumAmount() == null || productDetails.getMinimumAmount().compareTo(BigDecimal.ZERO) <= 0) {
            productDetails.setMinimumAmount(BigDecimal.valueOf(500.99).add(BigDecimal.valueOf(random.nextInt(501)))); // Default minimum amount
        }

        // Validate and set default for maximumAmount
        if (productDetails.getMaximumAmount() == null || productDetails.getMaximumAmount().compareTo(BigDecimal.ZERO) <= 0) {
            productDetails.setMaximumAmount(BigDecimal.valueOf(1000.99));
            // Default maximum amount
        }

        return productDetails;
    }

    /**
     * Generates a list of Kafka headers for a given event with the mandatory attributes
     * Generates a list of Kafka headers for a given event with the mandatory attributes
     *
     * @param event The event name to include in the headers.
     * @return A list of Kafka headers.
     */
    public static List<Header> generateHeaders(ClEvent event) {
        List<Header> headers = new ArrayList<>();

        //usaa_event_id
        headers.add(new RecordHeader(Constants.HEADER_USAA_EVENT_ID, generateMockApplicationId().getBytes(StandardCharsets.UTF_8)));
        //usaa_invocation_ts
        headers.add(new RecordHeader(Constants.HEADER_USAA_INVOCATION_TS, String.valueOf(Instant.now().toEpochMilli()).getBytes(StandardCharsets.UTF_8)));
        //usaa_client_instance_id
        headers.add(new RecordHeader(Constants.HEADER_USAA_CLIENT_INSTANCE_ID, UUID.randomUUID().toString().getBytes(StandardCharsets.UTF_8)));
        //usaa_event_name
        String usaaEventName =  "BANK.LENDING.CLOE.APPLICATION."+event.getState();
        headers.add(new RecordHeader(Constants.HEADER_USAA_EVENT_NAME, usaaEventName.getBytes(StandardCharsets.UTF_8)));
        //usaa_event_ts
        headers.add(new RecordHeader(Constants.HEADER_USAA_EVENT_TS, String.valueOf(Instant.now().toEpochMilli()).getBytes(StandardCharsets.UTF_8)));
        //usaa_parent_event_id - Identifies the parent event, uses PARENT if none present 9 digits number
        headers.add(new RecordHeader(Constants.HEADER_USAA_PARENT_EVENT_ID, generateMockApplicationId().getBytes(StandardCharsets.UTF_8)));
        //Kafka_workgroup - Used for test isolation; generally the Open Shift environment or review_branch-name for review pods
        headers.add(new RecordHeader(Constants.HEADER_KAFKA_WORKGROUP, getBranchName().getBytes(StandardCharsets.UTF_8)));
        //cloe_event - Topic specific event name
        headers.add(new RecordHeader(Constants.HEADER_CLOE_EVENT, event.getState().getBytes(StandardCharsets.UTF_8)));
        headers.add(new RecordHeader(Constants.HEADER_SCHEMA_NAME, "evt_banking_consumerlending_applicationactivity-com.usaa.bank.lending.avro.application.event.ApplicationEvent".getBytes(StandardCharsets.UTF_8)));
        headers.add(new RecordHeader(Constants.HEADER_USAA_EVENT_ID, UUID.randomUUID().toString().getBytes(StandardCharsets.UTF_8)));
        // usaa-kafka-eventtracker-kafka_key - Used for event tracking, typically the application ID
        headers.add(new RecordHeader(Constants.HEADER_USAA_KAFKA_EVENT_TRACKER_KAFKA_KEY, event.getId().getBytes()));
        log.debug("branch name: {}", getBranchName());
        return headers;
    }

    public static String generateMockApplicationId() {
        StringBuilder number = new StringBuilder();
        number.append(random.nextInt(9) + 1); // First digit: 1-9
        for (int i = 1; i < 9; i++) {
            number.append(random.nextInt(10)); // Next digits: 0-9
        }
        return number.toString();
    }


    public static ApplicationEvent generateApplicationEvent(String filePath) throws Exception {
        ObjectMapper objectMapper = new ObjectMapper();

        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(new FileInputStream(filePath), StandardCharsets.UTF_8))) {
            Object data = objectMapper.readValue(reader, Object.class);
            String sData = objectMapper.writeValueAsString(data);
            return objectMapper.readValue(sData, ApplicationEvent.class);
        }
    }

    public static MessageHeaders generateMockEventHeaders(ApplicationEvent applicationEvent) {
        Map<String, Object> headers = new HashMap<>();
        headers.put(Constants.HEADER_USAA_KAFKA_EVENT_TRACKER_KAFKA_KEY, applicationEvent.getId().getBytes());
        headers.put(Constants.HEADER_USAA_EVENT_TS, "1748360158456".getBytes());
        headers.put(Constants.HEADER_USAA_EVENT_ID, "8e4211b4-a341-4996-978c-96b1102b999c".getBytes());
        return new MessageHeaders(headers);
    }
}
---------------------------------------------------------------------------------------
----------------ProducerTestController-----------
*/
@RestController
@AllArgsConstructor
@Slf4j
@Profile("!prod")
public class ProducerTestController {

    private ProducerService producerService;

    private static final Random RANDOM = new Random();


    @PostMapping(path = "/mockTopic", consumes = MediaType.APPLICATION_JSON_VALUE, produces = MediaType.APPLICATION_JSON_VALUE)
    public ClEvent sendMockTopic(@RequestBody ClEvent mockClEvent
                                ,@RequestParam(value = "event", required = false) String event) {
        String cloe_event = event == null ? "" : event.trim();
        if (cloe_event.isEmpty()) {
            log.warn("Command parameter is missing or empty, generating a random event");
            cloe_event = Constants.VALID_APPLICATION_STATES.get(RANDOM.nextInt(Constants.VALID_APPLICATION_STATES.size()));
        }

        log.debug("event received : {}", mockClEvent);
        ClEvent generatedMockEvent = validateAndGenerateClEvent(mockClEvent);
        log.debug("mockClEvent 2 : {}", generatedMockEvent);

        switch (cloe_event.toLowerCase()) {
            case "application_started":
                generatedMockEvent.setState("APPLICATION_STARTED");
                break;

            case "risk_assessment_counter_offer":
                generatedMockEvent.setState("RISK_ASSESSMENT_COUNTER_OFFER");
                break;

            case "risk_assessment_approved":
                generatedMockEvent.setState("RISK_ASSESSMENT_APPROVED");
                break;
            case "funding_completed":
                generatedMockEvent.setState("FUNDING_COMPLETED");
                break;
            default:
                break;
        }

        ApplicationEvent applicationEvent = AvroEventHelper.buildApplicationEvent(generatedMockEvent);
        List<Header> headers = generateHeaders(generatedMockEvent);
        var future = producerService.sendCreateTopicCommand(applicationEvent,applicationEvent.getId(),headers);
        future.whenComplete((result, ex) -> {
            if (ex == null) {
                log.info("Successfully produced message: {}", applicationEvent.getState());
            }
            else {
                log.error("Exception occurred: " + ex);
            }
        });
        return  mockClEvent;
    }
}
-----------------------------------------------------------------------------------------------------
---------CustomRecordFilterStrategy------------
@Slf4j
@Component
public class CustomRecordFilterStrategy implements RecordFilterStrategy<Object, Object> {

    private static final String UNKNOWN_VALUE = "unknown";

    @Value("${RUNTIME_ENV:dev}")
    private String runtimeEnv;

    @Autowired
    private PilotClient pilotClient;

    @Override
    public boolean filter(ConsumerRecord<Object, Object> consumerRecord) {
        String loanApplicationId = getKafkaHeaderValue(consumerRecord.headers(), Constants.HEADER_USAA_KAFKA_EVENT_TRACKER_KAFKA_KEY);
        String usaaEventId = getKafkaHeaderValue(consumerRecord.headers(), Constants.HEADER_USAA_EVENT_ID);
        String usaaEventTs = getKafkaHeaderValue(consumerRecord.headers(), Constants.HEADER_USAA_EVENT_TS);
        log.debug("Filtering record with loan application ID: {}", loanApplicationId);

        if (shouldSkipDueToEnvironmentOrWorkgroup(consumerRecord)) {
            return true;
        }

        String cloeEvent = getKafkaHeaderValue(consumerRecord.headers(), Constants.HEADER_CLOE_EVENT);
        if (shouldSkipDueToInvalidApplicationState(cloeEvent, loanApplicationId)) {
            return true;
        }

        if (shouldSkipDueToNullValue(consumerRecord, cloeEvent, loanApplicationId)) {
            return true;
        }

        if (shouldSkipDueToLoanPurpose(consumerRecord)) {
            return true;
        }

        if (shouldSkipDueToMemberNotInPilot(consumerRecord)) {
            return true;
        }

        ApplicationEvent event = (ApplicationEvent) consumerRecord.value();
        log.info(Constants.LOG_TRANSACTION_ACTIVITY_PROCESS_START_PREFIX + " {}, {}, {}, {}",
                kv(Constants.LOG_APPLICATION_STATE, event.getState()),
                kv(Constants.LOG_APPLICATION_ID, event.getId()),
                kv(Constants.LOG_USAA_EVENT_ID, usaaEventId),
                kv(Constants.LOG_TRANSACTION_TIME, usaaEventTs)
        );
        return false; // Process this record
    }

    private boolean shouldSkipDueToEnvironmentOrWorkgroup(ConsumerRecord<Object, Object> consumerRecord) {
        if (isDevOrReviewEnvironment() && !isValidKafkaWorkgroup(consumerRecord)) {
            log.warn("Branch header is missing or invalid. Skipping record");
            return true;
        }
        return false;
    }

    private boolean shouldSkipDueToInvalidApplicationState(String cloeEvent, String loanApplicationId) {
        if (cloeEvent == null || cloeEvent.isEmpty()) {
            log.info("Application state header is missing or empty. Skipping record");
            return true;
        }
        if (!Constants.VALID_APPLICATION_STATES.contains(cloeEvent)) {
            log.info("Application state not in filter list. Skipping event: {} for application ID: {}",
                    cloeEvent, loanApplicationId != null ? loanApplicationId : UNKNOWN_VALUE);
            return true;
        }
        return false;
    }

    private boolean shouldSkipDueToNullValue(ConsumerRecord<Object, Object> consumerRecord, String cloeEvent, String loanApplicationId) {
        if (consumerRecord.value() == null) {
            log.info("Consumer record value is null. Skipping event: {} for application ID: {}",
                    cloeEvent, loanApplicationId != null ? loanApplicationId : UNKNOWN_VALUE);
            return true;
        }
        return false;
    }

    private boolean shouldSkipDueToLoanPurpose(ConsumerRecord<Object, Object> consumerRecord) {
        if (!isValidLoanPurpose(consumerRecord)) {
            ApplicationEvent event = (ApplicationEvent) consumerRecord.value();
            log.info("Loan Purpose not supported. Skipping event: {} for application ID: {}",
                    event != null ? event.getLoanPurpose() : UNKNOWN_VALUE,
                    event != null ? event.getId() : UNKNOWN_VALUE);
            return true;
        }
        return false;
    }

    private boolean shouldSkipDueToMemberNotInPilot(ConsumerRecord<Object, Object> consumerRecord) {
        if (!isMemberInPilot(consumerRecord)) {
            ApplicationEvent event = (ApplicationEvent) consumerRecord.value();
            log.info("Member not in Pilot. Skipping event: {} for application ID: {}",
                    event != null ? event.getLoanPurpose() : UNKNOWN_VALUE,
                    event != null ? event.getId() : UNKNOWN_VALUE);
            return true;
        }
        return false;
    }

    private boolean isMemberInPilot(ConsumerRecord<Object, Object> consumerRecord) {
        ApplicationEvent event = (ApplicationEvent) consumerRecord.value();
        // Assuming the first applicant's GUID is used for pilot check
        //Skip the entire if primary is not in pilot
        String memberGuid = event.getApplicants().getFirst().getMemberGuid();

        if (memberGuid == null || memberGuid.isEmpty()) {
            log.debug("Member GUID is missing. Skipping record.");
            return false;
        }
        try {
            ResponseEntity<String> response = pilotClient.isMemberInPilot(memberGuid);
            boolean isEnrolled = HttpStatus.NO_CONTENT.equals(response.getStatusCode());
            log.debug("Member with GUID: {}  is enrollment in pilot, continue processing", memberGuid);
            return isEnrolled;
        } catch (Exception e) {
            log.error("Member {} is not enrolled in Pilot, skipping :", memberGuid);
            return false;
        }
    }

    private boolean isDevOrReviewEnvironment() {
        log.debug("Checking if environment is dev or review: {}", runtimeEnv);
        return "dev".equalsIgnoreCase(runtimeEnv) || "review".equalsIgnoreCase(runtimeEnv);
    }

    private boolean isValidKafkaWorkgroup(ConsumerRecord<Object, Object> consumerRecord) {
        String branchName = getKafkaHeaderValue(consumerRecord.headers(), Constants.HEADER_KAFKA_WORKGROUP);
        log.debug("branchName: {} - expected: {}", branchName, BRANCH_NAME);
        if (branchName == null || branchName.isEmpty() || !branchName.equals(BRANCH_NAME)) {
            log.debug("Invalid branch header: {}", branchName);
            return false;
        }
        log.debug("Valid branch header: {}", branchName);
        return true;
    }

    private boolean isValidLoanPurpose(ConsumerRecord<Object, Object> consumerRecord) {
        ApplicationEvent event = (ApplicationEvent) consumerRecord.value();
        return event != null && event.getLoanPurpose() == LoanPurpose.AUTO;
    }
}
-----------------------------------------------------------------------------------
-----------LogFilter----------

@Slf4j
public class LogFilter {
    private LogFilter() {}

    /**
     * Filter to log request.
     *
     * @return {@link ExchangeFilterFunction} filter function for web clients
     */
    public static ExchangeFilterFunction logRequest() {
        return ExchangeFilterFunction.ofRequestProcessor(
                clientRequest -> {
                    log.debug("Request: {} {}", clientRequest.method(), clientRequest.url());
                    clientRequest
                            .headers()
                            .forEach(
                                    (name, values) -> {
                                        if (!"Authorization".equals(name)) {
                                            values.forEach(value -> log.trace("headers {}={}", name, value));
                                        }
                                    });
                    clientRequest
                            .cookies()
                            .forEach(
                                    (name, values) -> values.forEach(
                                            value -> log.trace("cookies {}={}", name, value)));
                    return Mono.just(clientRequest);
                });
    }

    /**
     * Filter to log response.
     *
     * @return {@link ExchangeFilterFunction} filter function for web clients
     */
    public static ExchangeFilterFunction logResponse() {
        return ExchangeFilterFunction.ofResponseProcessor(
                clientResponse -> {
                    log.debug("Response status code: {}", clientResponse.statusCode());
                    clientResponse
                            .headers()
                            .asHttpHeaders()
                            .forEach((name, values) -> values.forEach(
                                    value -> log.trace("response headers {}={}", name, value)));
                    return Mono.just(clientResponse);
                });
    }
}