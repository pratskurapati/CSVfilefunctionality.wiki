----------WebClientConfiguration---------------

@Slf4j
@Configuration
public class WebClientConfiguration {
    private static final String CONSUMER_API_SERVICE_ACCOUNT_NAME = "consumer-api-client";

    private static final String API_KEY_HEADER = "api-key";

    @Bean("clMemberNotificationsClient")
    public WebClient buildCLMemberNotificationsClient(@Value("${usaa.api-key}") String apiKey,
                                                 @Value("${usaa.consumer-lending-member-notifications-api.base-url}") String baseUrl,
                                                 AuthorizationProvider idClaimAuth) {
        WebClient.Builder webClientBuilder = WebClient.builder();
        return webClientBuilder
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(API_KEY_HEADER, apiKey)
                .baseUrl(baseUrl)
                .filter(idClaimAuth.exchangeFilterFunction(CONSUMER_API_SERVICE_ACCOUNT_NAME, AuthorizationProvider.ID_CLAIM_PROVIDER_NAME))
                .filter(LogFilter.logRequest())
                .filter(LogFilter.logResponse())
                .build();
    }


    @Bean("pilotWebClient")
    public WebClient buildPilotClient(@Value("${usaa.api-key}") String apiKey,
                                                      @Value("${usaa.pilot-api.base-url}") String baseUrl) {
        WebClient.Builder webClientBuilder = WebClient.builder();
        return webClientBuilder
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader(API_KEY_HEADER, apiKey)
                .baseUrl(baseUrl)
                .filter(LogFilter.logRequest())
                .filter(LogFilter.logResponse())
                .build();
    }

}
----------------------------------------------------------------------------------------------------------
------AvroEventHelper--------
public class AvroEventHelper {
    public static ApplicationEvent buildApplicationEvent(ClEvent clEvent) {
        if (clEvent == null) {
            return null; // Return null if input is null
        }

        ApplicationEvent.Builder applicationEventBuilder = ApplicationEvent.newBuilder();

        // Map simple fields
        applicationEventBuilder.setId(clEvent.getId());
        applicationEventBuilder.setCreatedDate(clEvent.getCreatedDate());
        applicationEventBuilder.setCreatedBy(clEvent.getCreatedBy());
        applicationEventBuilder.setLastModifiedDate(clEvent.getLastModifiedDate());
        applicationEventBuilder.setLastModifiedBy(clEvent.getLastModifiedBy());
        applicationEventBuilder.setSubmissionDate(clEvent.getSubmissionDate());
        applicationEventBuilder.setState(mapClEventStateToApplicationState(clEvent.getState()));
        applicationEventBuilder.setOriginationChannel(mapOriginationChannel(clEvent.getOriginationChannel()));
        applicationEventBuilder.setPaycheckFrequency(mapFrequency(clEvent.getPaycheckFrequency()));
        applicationEventBuilder.setPurchaseSource(clEvent.getPurchaseSource());
//        applicationEventBuilder.setRequestedAmount(clEvent.getRequestedAmount());
        applicationEventBuilder.setLoanPurpose(mapLoanPurpose(clEvent.getLoanPurpose()));
        applicationEventBuilder.setLoanType(mapLoanType(clEvent.getLoanType()));
        applicationEventBuilder.setSpecialCategory(mapSpecialCategory(clEvent.getSpecialCategory()));
        applicationEventBuilder.setUseOfFunds(mapUseOfFunds(clEvent.getUseOfFunds()));
        applicationEventBuilder.setOriginationTerritory(clEvent.getOriginationTerritory());
        applicationEventBuilder.setSessionRiskScore(clEvent.getSessionRiskScore());
        applicationEventBuilder.setIsLoanAccountBankError(clEvent.getIsLoanAccountBankError());

        // Map nested objects and lists
        applicationEventBuilder.setApplicants(buildApplicants(clEvent.getApplicants()));
        applicationEventBuilder.setAmlSubmission(buildAmlSubmissions(clEvent.getAmlSubmission()));
        applicationEventBuilder.setSecuredDetails(mapSecuredDetails(clEvent.getSecuredDetails()));
        applicationEventBuilder.setRefinanceInformation(mapRefinanceInformation(clEvent.getRefinanceInformation()));
        applicationEventBuilder.setProductDetails(mapProductDetails(clEvent.getProductDetails()));

        return applicationEventBuilder.build();
    }



    public static List<Accounts> mapAccounts(List<ClEvent.RefinanceInformation.Account> clAccounts) {
        if (clAccounts == null || clAccounts.isEmpty()) {
            return new ArrayList<>(); // Return an empty list if input is null or empty
        }

        List<Accounts> accountsList = new ArrayList<>();
        for (ClEvent.RefinanceInformation.Account clAccount : clAccounts) {

            if (clAccount == null) {
                return null; // Return null if input is null
            }

            Accounts.Builder accountsBuilder = Accounts.newBuilder();

            accountsBuilder.setLoanAccountId(clAccount.getLoanAccountId());
            accountsBuilder.setDisplayAccountNumber(clAccount.getDisplayAccountNumber());
            accountsBuilder.setAccountHolderGuid(clAccount.getAccountHolderGuid());

            if (clAccount.getPayoffAmount() != null) {
                accountsBuilder.setPayoffAmount(clAccount.getPayoffAmount());
            } else {
                accountsBuilder.setPayoffAmount(null);
            }

            accountsBuilder.setRecipientId(clAccount.getRecipientId());

            if (clAccount.getMonthlyPayment() != null) {
                accountsBuilder.setMonthlyPayment(clAccount.getMonthlyPayment());

            } else {
                accountsBuilder.setMonthlyPayment(null);
            }
            accountsList.add(accountsBuilder.build());
        }

        return accountsList;
    }


    public static RefinanceInformation mapRefinanceInformation(ClEvent.RefinanceInformation clRefinanceInformation) {
        if (clRefinanceInformation == null) {
            return null; // Return null if input is null
        }

        RefinanceInformation.Builder refinanceInformationBuilder = RefinanceInformation.newBuilder();

        // Map accounts
        if (clRefinanceInformation.getAccounts() != null) {

            refinanceInformationBuilder.setAccounts(mapAccounts(clRefinanceInformation.getAccounts()));
        }

        return refinanceInformationBuilder.build();
    }

    /**
     *
     * @param clProductDetails
     * @return
     */
    public static ProductDetails mapProductDetails(ClEvent.ProductDetails clProductDetails) {
        if (clProductDetails == null) {
            return null; // Return null if input is null
        }

        ProductDetails.Builder productDetailsBuilder = ProductDetails.newBuilder();
        productDetailsBuilder.setMinimumAmount(clProductDetails.getMinimumAmount());
        productDetailsBuilder.setMaximumAmount(clProductDetails.getMaximumAmount());
        return productDetailsBuilder.build();
    }

    /**
     * Maps the ClEvent secured details collateral to the corresponding Collateral object.
     *
     * @param clCollateral The collateral of the ClEvent.
     * @return The corresponding Collateral object.
     */
    public static Collateral mapCollateral(ClEvent.SecuredDetails.Collateral clCollateral) {
        if (clCollateral == null) {
            return null; // Return null if input is null
        }

        Collateral.Builder collateralBuilder = Collateral.newBuilder();
        collateralBuilder.setDisplayAgeCategory(clCollateral.getDisplayAgeCategory());
        return collateralBuilder.build();
    }


    /**
     * Maps the ClEvent secured details to the corresponding SecuredDetails object.
     *
     * @param clSecuredDetails The secured details of the ClEvent.
     * @return The corresponding SecuredDetails object.
     */
    public static SecuredDetails mapSecuredDetails(ClEvent.SecuredDetails clSecuredDetails) {
        if (clSecuredDetails == null) {
            return null; // Return null if input is null
        }

        SecuredDetails.Builder securedDetailsBuilder = SecuredDetails.newBuilder();

        securedDetailsBuilder.setIsTradingInCollateral(clSecuredDetails.isTradingInCollateral());
        securedDetailsBuilder.setTradeInMonthlyPayment(clSecuredDetails.getTradeInMonthlyPayment());
        securedDetailsBuilder.setIsLeaseBuyOut(clSecuredDetails.getIsLeaseBuyOut());
        securedDetailsBuilder.setLeaseMonthlyPayment(clSecuredDetails.getLeaseMonthlyPayment());
        securedDetailsBuilder.setPlannedPurchaseWindow(clSecuredDetails.getPlannedPurchaseWindow());

        if (clSecuredDetails.getCollateral() != null) {
            securedDetailsBuilder.setCollateral(mapCollateral(clSecuredDetails.getCollateral()));
        }

        securedDetailsBuilder.setIsDwellingOrResidence(clSecuredDetails.getIsDwellingOrResidence());

        return securedDetailsBuilder.build();
    }


    /**
     * Maps the ClEvent use of funds to the corresponding UseOfFunds enum.
     *
     * @param clUseOfFunds The use of funds of the ClEvent.
     * @return The corresponding UseOfFunds enum.
     */
    public static UseOfFunds mapUseOfFunds(String clUseOfFunds) {
        if (clUseOfFunds == null || clUseOfFunds.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clUseOfFunds.toUpperCase()) {
            case "ADOPTION":
                return UseOfFunds.ADOPTION;
            case "CONTRACTOR_REPAIR":
                return UseOfFunds.CONTRACTOR_REPAIR;
            case "DEBT_CONSOLIDATION":
                return UseOfFunds.DEBT_CONSOLIDATION;
            case "FAMILY_OR_EMERGENCY":
                return UseOfFunds.FAMILY_OR_EMERGENCY;
            case "INVESTMENTS":
                return UseOfFunds.INVESTMENTS;
            case "LEGAL_FEES":
                return UseOfFunds.LEGAL_FEES;
            case "MOVING":
                return UseOfFunds.MOVING;
            case "OTHER_COLLATERAL_PURCHASE":
                return UseOfFunds.OTHER_COLLATERAL_PURCHASE;
            case "PURCHASE_PROPERTY":
                return UseOfFunds.PURCHASE_PROPERTY;
            case "SHORT_SALE":
                return UseOfFunds.SHORT_SALE;
            case "TAXES":
                return UseOfFunds.TAXES;
            case "VACATION":
                return UseOfFunds.VACATION;
            case "WEDDING_OR_ENGAGEMENT":
                return UseOfFunds.WEDDING_OR_ENGAGEMENT;
            case "EMERGENCY_EXPENSES":
                return UseOfFunds.EMERGENCY_EXPENSES;
            case "PROPERTY_HOME_IMPROVEMENT":
                return UseOfFunds.PROPERTY_HOME_IMPROVEMENT;
            case "LIFE_FAMILY_EVENT":
                return UseOfFunds.LIFE_FAMILY_EVENT;
            case "PURCHASE_NEW_LV":
                return UseOfFunds.PURCHASE_NEW_LV;
            case "PURCHASE_USED_LV":
                return UseOfFunds.PURCHASE_USED_LV;
            case "OTHER_MAJOR_EXPENSE":
                return UseOfFunds.OTHER_MAJOR_EXPENSE;
            default:
                return null; // Return null for unrecognized values
        }
    }
    /**
     * Maps the ClEvent special category to the corresponding SpecialCategory enum.
     *
     * @param clSpecialCategory The special category of the ClEvent.
     * @return The corresponding SpecialCategory enum.
     */
    public static SpecialCategory mapSpecialCategory(String clSpecialCategory) {
        if (clSpecialCategory == null || clSpecialCategory.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clSpecialCategory.toUpperCase()) {

            case "GOVERNMENT_SHUTDOWN":
                return SpecialCategory.GOVERNMENT_SHUTDOWN;
            case "DISASTER":
                return SpecialCategory.DISASTER;
            case "PRECOMMISSION":
                return SpecialCategory.PRECOMMISSION;
            case "ACADEMY":
                return SpecialCategory.ACADEMY;
            default:
                return null; // Return null for unrecognized values
        }
    }

    /**
     * Maps the ClEvent loan type to the corresponding LoanType enum.
     *
     * @param clLoanType The loan type of the ClEvent.
     * @return The corresponding LoanType enum.
     */
    public static LoanType mapLoanType(String clLoanType) {
        if (clLoanType == null || clLoanType.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clLoanType.toUpperCase()) {
            case "PERSONAL":
                return LoanType.PERSONAL;
            case "FINANCE_A_PURCHASE":
                return LoanType.FINANCE_A_PURCHASE;
            case "RENEW_EXISTING_USAA_LOAN":
                return LoanType.RENEW_EXISTING_USAA_LOAN;
            case "REFINANCE_NON_USAA_LOAN":
                return LoanType.REFINANCE_NON_USAA_LOAN;
            default:
                return null; // Return null for unrecognized values
        }
    }


    /**
     * Maps the ClEvent loan purpose to the corresponding LoanPurpose enum.
     *
     * @param clLoanPurpose The loan purpose of the ClEvent.
     * @return The corresponding LoanPurpose enum.
     */
    public static LoanPurpose mapLoanPurpose(String clLoanPurpose) {
        if (clLoanPurpose == null || clLoanPurpose.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clLoanPurpose.toUpperCase()) {
        case "UNSECURED":
            return LoanPurpose.UNSECURED;
        case "AUTO":
            return LoanPurpose.AUTO;
        case "BOAT":
            return LoanPurpose.BOAT;
        case "RECREATIONAL_VEHICLE":
            return LoanPurpose.RECREATIONAL_VEHICLE;
        case "LEISURE_VEHICLE":
            return LoanPurpose.LEISURE_VEHICLE;
        case "MOTORCYCLE":
            return LoanPurpose.MOTORCYCLE;
        default:
            return LoanPurpose.UNSECURED;
        }

    }



    /**
     * Maps the ClEvent applicant type to the corresponding ApplicantType enum.
     *
     * @param clApplicantType The applicant type of the ClEvent.
     * @return The corresponding ApplicantType enum.
     */
    public static ApplicantType mapApplicantType(String clApplicantType) {
        if (clApplicantType == null || clApplicantType.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clApplicantType.toUpperCase()) {
            case "PRIMARY":
                return ApplicantType.PRIMARY;
            case "COAPPLICANT":
                return ApplicantType.COAPPLICANT;
            case "NBOC":
                return ApplicantType.NBOC;
            default:
                return null; // Return null for unrecognized values
        }
    }

    /**
     * Converts a list of ClEvent.Applicant objects to a list of Avro Applicant objects.
     *
     * @param clApplicants The list of ClEvent.Applicant objects.
     * @return The list of Avro Applicant objects.
     */
    public static List<Applicant> buildApplicants(List<ClEvent.Applicant> clApplicants) {
        if (clApplicants == null || clApplicants.isEmpty()) {
            return new ArrayList<>(); // Return an empty list if input is null or empty
        }

        List<Applicant> applicants = new ArrayList<>();

        for (ClEvent.Applicant clApplicant : clApplicants) {
            if (clApplicant == null) {
                continue; // Skip null entries
            }

            // Map ClEvent.Applicant to Avro Applicant
            Applicant applicant = Applicant.newBuilder()
                    .setId(clApplicant.getId())
                    .setApplicationId(clApplicant.getApplicationId())
                    .setMemberGuid(clApplicant.getMemberGuid())
                    .setHasPowerOfAttorney(clApplicant.isHasPowerOfAttorney())
                    .setType(mapApplicantType(clApplicant.getType()))
                    .setIsValidationMember(clApplicant.isValidationMember())
                    .setIsIntentToApplyForJointCredit(clApplicant.isIntentToApplyForJointCredit())
                    .setIsFirstBankProduct(clApplicant.isFirstBankProduct())
                    .build();

            applicants.add(applicant);
        }

        return applicants;
    }


    /**
     * Maps the ClEvent frequency to the corresponding Frequency enum.
     *
     * @param clFrequency The frequency of the ClEvent.
     * @return The corresponding Frequency enum.
     */
    public static Frequency mapFrequency(String clFrequency) {
        if (clFrequency == null || clFrequency.isEmpty()) {
            return null; // Return null if input is null or empty
        }

        switch (clFrequency.toUpperCase()) {
            case "ANNUAL":
                return Frequency.ANNUAL;
            case "BIWEEKLY":
                return Frequency.BIWEEKLY;
            case "MONTHLY":
                return Frequency.MONTHLY;
            case "SEMIMONTHLY":
                return Frequency.SEMIMONTHLY;
            case "WEEKLY":
                return Frequency.WEEKLY;
            default:
                return null; // Return null for unrecognized values
        }
    }
    /**
     * Maps the ClEvent origination channel to the corresponding OriginationChannel enum.
     *
     * @param clOriginationChannel The origination channel of the ClEvent.
     * @return The corresponding OriginationChannel enum.
     */
    public static OriginationChannel mapOriginationChannel(String clOriginationChannel) {
        if (clOriginationChannel == null || clOriginationChannel.isEmpty()) {
            return OriginationChannel.UNKNOWN; // Default to UNKNOWN if input is null or empty
        }

        switch (clOriginationChannel.toUpperCase()) {
            case "DOTCOM":
                return OriginationChannel.DOTCOM;
            case "MOBILE":
                return OriginationChannel.MOBILE;
            case "MSR":
                return OriginationChannel.MSR;
            default:
                return OriginationChannel.UNKNOWN; // Default for unrecognized values
        }
    }


    /**
     * Maps the ClEvent state to the corresponding ApplicationState enum.
     *
     * @param clEventState The state of the ClEvent.
     * @return The corresponding ApplicationState enum.
     * @throws IllegalArgumentException if the input is null or empty.
     */
    public static ApplicationState mapClEventStateToApplicationState(String clEventState) {
        if (clEventState == null || clEventState.isEmpty()) {
            throw new IllegalArgumentException("ClEvent.state cannot be null or empty");
        }

        switch (clEventState) {
        case "APPLICATION_STARTED":
            return ApplicationState.APPLICATION_STARTED;
        case "APPLICATION_SUBMITTED":
            return ApplicationState.APPLICATION_SUBMITTED;
        case "APPLICATION_EXPIRED":
            return ApplicationState.APPLICATION_EXPIRED;
        case "RISK_ASSESSMENT_MANUAL_UNDERWRITING":
            return ApplicationState.RISK_ASSESSMENT_MANUAL_UNDERWRITING;
        case "RISK_ASSESSMENT_MANUAL_RBA":
            return ApplicationState.RISK_ASSESSMENT_MANUAL_RBA;
        case "RISK_ASSESSMENT_BATCH_RETRY":
            return ApplicationState.RISK_ASSESSMENT_BATCH_RETRY;
        case "RISK_ASSESSMENT_MANUAL_ERROR_RESOLVER":
            return ApplicationState.RISK_ASSESSMENT_MANUAL_ERROR_RESOLVER;
        case "RISK_ASSESSMENT_REQUEST_ADDITIONAL_INFORMATION":
            return ApplicationState.RISK_ASSESSMENT_REQUEST_ADDITIONAL_INFORMATION;
        case "RISK_ASSESSMENT_REVIEW":
            return ApplicationState.RISK_ASSESSMENT_REVIEW;
        case "RISK_ASSESSMENT_APPROVED":
            return ApplicationState.RISK_ASSESSMENT_APPROVED;
        case "RISK_ASSESSMENT_DECLINED":
            return ApplicationState.RISK_ASSESSMENT_DECLINED;
        case "RISK_ASSESSMENT_COUNTER_OFFER":
            return ApplicationState.RISK_ASSESSMENT_COUNTER_OFFER;
        case "RISK_ASSESSMENT_REQUEST_ADDITIONAL_FUND":
            return ApplicationState.RISK_ASSESSMENT_REQUEST_ADDITIONAL_FUND;
        case "LOAN_SETUP_STARTED":
            return ApplicationState.LOAN_SETUP_STARTED;
        case "COMMUNICATIONS_MSR_ROUTE_TO_ESIGN":
            return ApplicationState.COMMUNICATIONS_MSR_ROUTE_TO_ESIGN;
        case "COMMUNICATIONS_SIGN_STARTED":
            return ApplicationState.COMMUNICATIONS_SIGN_STARTED;
        case "COMMUNICATIONS_ESIGN_STARTED":
            return ApplicationState.COMMUNICATIONS_ESIGN_STARTED;
        case "COMMUNICATIONS_ESIGN_COMPLETED":
            return ApplicationState.COMMUNICATIONS_ESIGN_COMPLETED;
        case "FUNDING_COMPLETED":
            return ApplicationState.FUNDING_COMPLETED;
        case "BOOKING_BOOKED":
            return ApplicationState.BOOKING_BOOKED;
        case "UNDERWRITER_DISCONTINUE":
            return ApplicationState.UNDERWRITER_DISCONTINUE;
        case "DISCONTINUED_CREDIT_RESCIND":
            return ApplicationState.DISCONTINUED_CREDIT_RESCIND;
        case "FUNDER_DISCONTINUE":
            return ApplicationState.FUNDER_DISCONTINUE;
        case "LOAN_SETUP_RECLOSE":
            return ApplicationState.LOAN_SETUP_RECLOSE;
        case "FUNDING_READY_TO_BOOK":
            return ApplicationState.FUNDING_READY_TO_BOOK;
        case "ELIGIBILITY_APPROVED":
            return ApplicationState.ELIGIBILITY_APPROVED;
        case "ELIGIBILITY_DECLINED":
            return ApplicationState.ELIGIBILITY_DECLINED;
        case "ELIGIBILITY_DISCONTINUED":
            return ApplicationState.ELIGIBILITY_DISCONTINUED;
        case "ELIGIBILITY_REVIEW":
            return ApplicationState.ELIGIBILITY_REVIEW;
        case "RISK_ASSESSMENT_CONDITIONAL_APPROVED":
            return ApplicationState.RISK_ASSESSMENT_CONDITIONAL_APPROVED;
        case "RISK_ASSESSMENT_DISCONTINUED":
            return ApplicationState.RISK_ASSESSMENT_DISCONTINUED;
        case "APPLICATION_DISCONTINUE_STARTED":
            return ApplicationState.APPLICATION_DISCONTINUE_STARTED;
        case "APPLICATION_DISCONTINUED":
            return ApplicationState.APPLICATION_DISCONTINUED;
        default:
        throw new IllegalArgumentException("Unknown ClEvent.state: " + clEventState);
}
    }

    /**
     * Converts a list of ClEvent.AmlSubmission objects to a list of AmlSubmission objects.
     *
     * @param clAmlSubmissions The list of ClEvent.AmlSubmission objects.
     * @return The list of AmlSubmission objects.
     */
    public static List<AmlSubmission> buildAmlSubmissions(List<ClEvent.AmlSubmission> clAmlSubmissions) {
        if (clAmlSubmissions == null || clAmlSubmissions.isEmpty()) {
            return new ArrayList<>(); // Return an empty list if input is null or empty
        }

        List<AmlSubmission> amlSubmissions = new ArrayList<>();

        for (ClEvent.AmlSubmission clAmlSubmission : clAmlSubmissions) {
            if (clAmlSubmission == null) {
                continue; // Skip null entries
            }

            // Map ClEvent.AmlSubmission to AmlSubmission
            AmlSubmission amlSubmission = AmlSubmission.newBuilder()
                    .setId(clAmlSubmission.getId())
                    .setMemberGuid(clAmlSubmission.getMemberGuid())
                    .setResponses(buildResponses(clAmlSubmission.getResponses()))
                    .build();

            amlSubmissions.add(amlSubmission);
        }

        return amlSubmissions;
    }

    /**
     * Converts a list of ClEvent.AmlSubmission.Response objects to a list of AmlResponse objects.
     *
     * @param clResponses The list of ClEvent.AmlSubmission.Response objects.
     * @return The list of AmlResponse objects.
     */
    private static List<AmlResponse> buildResponses(List<ClEvent.AmlSubmission.Response> clResponses) {
        if (clResponses == null || clResponses.isEmpty()) {
            return new ArrayList<>(); // Return an empty list if input is null or empty
        }

        List<AmlResponse> responses = new ArrayList<>();

        for (ClEvent.AmlSubmission.Response clResponse : clResponses) {
            if (clResponse == null) {
                continue; // Skip null entries
            }

            // Map ClEvent.AmlSubmission.Response to AmlSubmission.Response
            AmlResponse response = AmlResponse.newBuilder()
                    .setQuestion(clResponse.getQuestion())
                    .setAnswer(clResponse.getAnswer())
                    .build();

            responses.add(response);
        }

        return responses;
    }
}