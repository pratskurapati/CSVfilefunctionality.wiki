Constants 
public class Constants {
    public static final String LOG_TRANSACTION_ACTIVITY_PROCESS_START_PREFIX = "Processing a CLOE Event::";
    public static final String LOG_TRANSACTION_ACTIVITY_PROCESS_SUCCESS_PREFIX =
            "CLOE Event Processed Successfully::";
    public static final String LOG_TRANSACTION_ACTIVITY_PROCESS_ERROR_PREFIX =
            "CLOE Event Processed Unsuccessfully::";

    public static final String LOG_USAA_EVENT_ID = "usaa_event_id";
    public static final String LOG_CLOE_EVENT = "cloe_event";
    public static final String LOG_TRANSACTION_TIME = "TransactionTime";
    public static final String LOG_FAILURE_REASON = "FailureReason";
    public static final String LOG_APPLICATION_ID = "ApplicationId";
    public static final String LOG_APPLICATION_STATE = "ApplicationState";

    public static final List<String> VALID_APPLICATION_STATES = List.of(ApplicationState.RISK_ASSESSMENT_APPROVED.name(),
            ApplicationState.RISK_ASSESSMENT_COUNTER_OFFER.name(), ApplicationState.FUNDING_COMPLETED.name()
    );

    public static final Set<LoanPurpose> VALID_LOAN_PURPOSES = Set.of(
            LoanPurpose.AUTO,
            LoanPurpose.BOAT,
            LoanPurpose.RECREATIONAL_VEHICLE,
            LoanPurpose.MOTORCYCLE);

    //Headers
    //usaa_event_id
    public static final String HEADER_USAA_EVENT_ID = "usaa_event_id";
    //usaa_invocation_ts
    public static final String HEADER_USAA_INVOCATION_TS = "usaa_invocation_ts";
    //usaa_client_instance_id
    public static final String HEADER_USAA_CLIENT_INSTANCE_ID = "usaa_client_instance_id";
    //usaa_event_name
    public static final String HEADER_USAA_EVENT_NAME = "usaa_event_name";
    //usaa_event_ts
    public static final String HEADER_USAA_EVENT_TS = "usaa_event_ts";
    //usaa_parent_event_id
    public static final String HEADER_USAA_PARENT_EVENT_ID = "usaa_parent_event_id";
    //Kafka_workgroup
    public static final String HEADER_KAFKA_WORKGROUP = "kafka_workgroup";
    //cloe_event
    public static final String HEADER_CLOE_EVENT = "cloe_event";
    public static final String HEADER_SCHEMA_NAME = "schema.name";
    //application_id
    public static final String HEADER_USAA_KAFKA_EVENT_TRACKER_KAFKA_KEY = "usaa-kafka-eventtracker-kafka_key";


    //Isolation strategy
    public static final String BRANCH_NAME = getBranchName();


}
-------------------
----DTO- Applicant -----
@Builder
@Data
@AllArgsConstructor
public class Applicant {
    @NotBlank @Pattern(regexp="^[a-fA-F\\d]{8}-[a-fA-F\\d]{4}-[a-fA-F\\d]{4}-[a-fA-F\\d]{4}-[a-fA-F\\d]{12}$", message = "Invalid member's guid")
    String memberGuid;

    @NotBlank @Pattern(regexp="[A-Z]+", message = "Invalid applicant type")
    String type;
}
------------------------
----DTO-ApplicationActivityRequest------

@Builder
@Data
@AllArgsConstructor
public class ApplicationActivityRequest {
    @NotBlank @Pattern(regexp="[0-9]+", message = "Invalid application id")
    String applicationId;

    @NotBlank
    String applicationCreatedOn;

    @NotBlank @Pattern(regexp = "[A-Z_]+", message = "Invalid event name")
    String eventName;

    @NotBlank
    String eventCreatedOn;

    @NotNull @NotEmpty @Valid
    List<Applicant> applicants;

    @NotBlank @Pattern(regexp = "[A-Z_]+", message = "Invalid loan purpose")
    String loanPurpose;

    @NotBlank @Pattern(regexp = "[A-Z_]+", message = "Invalid loan type")
    String loanType;
}
------------------------------
--------DTO-EventActivityLogData ---
@Builder
@Data
@AllArgsConstructor
public class EventActivityLogData {
    private String eventName; //cloe_event
    private String usaaEventId; //usaa_event_id
    private String applicationId; //applicationId
    private String usaaEventTs; //usaa_event_ts
    private String failureReason;
}
_____________________________________
