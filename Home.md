----constant----
------constant.go-----
package constant

const (
	HeaderContentType = "content-type"
	HeaderIDClaim     = "id-claim"
	HeaderAPIKey      = "api-key"
	HeaderAccept      = "accept"
	ContentTypeJSON   = "application/json"

	// GAIA/Hercules constants

	Usaa                         = "USAA"
	Primary                      = "PRIMARY"
	Generated                    = "GENERATED"
	ComposerType                 = "BTCH"
	ConsumerLendingNotifications = "CLNOTIF"
	MainTableGroup               = "MAIN_TABLE"
	None                         = "NONE"
	Batch                        = "Batch"
	SmartlinkPush                = "ENT_SMARTLINK_PUSH"
	SmartlinkInbox               = "ENT_SMARTLINK_INBOX"
	AutoLoanTemplate             = "518219_NT_Auto_Loan_Aprvl_Flw"

	// Smartlink

	PushSmartlinkID     = "vwCMLqzyF"
	InboxSmartlinkID    = "vwCMLt33Y"
	SmartlinkQueryParam = "applicationID"

	// Golang ISO 8601 TimeFormat

	RFC3339Milli = "2006-01-02T15:04:05.999Z"

	// EventName

	RiskAssessmentApproved     = "RISK_ASSESSMENT_APPROVED"
	RiskAssessmentCounterOffer = "RISK_ASSESSMENT_COUNTER_OFFER"
	FundingCompleted           = "FUNDING_COMPLETED"

	// EventType indicates if the event is a start or complete event.
	EventTypeStart    string = "START"
	EventTypeComplete string = "COMPLETE"

	// CategoryName
	LoanApprovedFundingNotCompleted = "LOAN_APPROVED_FUNDING_NOT_COMPLETED"

	RetentionInDays = 30

	// Dynamo DB - Partition Key and Sort Key and Index Keys

	PartitionKey                 = "BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"
	SortKey                      = "BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"
	EventCreatedTimestamp        = "EVENT_CREA_TS"
	NotificationPendingIndicator = "NTFY_PEND_IND"
	GsiPendNtfyEventSortKey      = "GSI_PEND_NTFY_EVENT_SORT_KEY_ID"

	//Dynamo DB - Columns/Field Names

	NotificationCategoryName = "NTFY_CTGY_NM"
	NotificationAttemptCount = "NTFY_ATMPT_CNT"

	// Dynamo DB - Query criteria constants

	LoanApprovedFundingNotCompletedCutOffTime = 24 //in hours
	NotificationRetryAttempts                 = "3"

	// Dynamo DB - Notification Status Code

	NtfyStatusSuccess = "SUCCESS"
	NtfyStatusFailure = "FAILURE"

	// Dynamo DB - Minimum Timestamp
	DynamoDBMinTimestamp = "0000-01-01T00:00:00.000Z"

	// Dynamo DB - Notification Pending Indicator
	NtfyPendingIndicatorTrue = "TRUE"

	// Dynamo DB - Created_By and Modified_by

	WorkflowLoanApproved     = "WORKFLOW_LOAN_APPROVED"
	WorkflowFundingCompleted = "WORKFLOW_FUNDING_COMPLETED"
	WorkflowSendNotification = "WORKFLOW_SEND_NOTIFICATION"
	WorkflowUpdateStatus     = "WORKFLOW_UPDATE_STATUS"
)
__________________________________________________________
---domain---
-----models.go----

// Package domain contains data models that are used across multiple packages in the application.
// Defining these models in a separate package helps to avoid import cycle errors.
// The models in this file are used for request/response bodies, DynamoDB operations, and context management.
package domain

import "context"

// This struct is used in request bodies, response bodies,and as an attribute value in DynamoDB operations.
// The `validate` tags ensure that the struct fields are validated (in lambdaRequest) according to the specified rules (e.g., required fields, regex patterns, and custom date format validation).
// The `dynamodbav` tags are used for mapping struct fields to DynamoDB attribute values
// The `json` tags are used for JSON serialization and deserialization.
type PendingNotificationEventIndexKey struct {
	PartitionKey                 string `json:"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID,omitempty" validate:"required,regex=^[0-9a-fA-F-]+$" dynamodbav:"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"`
	SortKey                      string `json:"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID,omitempty" validate:"required,regex=^.*#LOAN#.*$" dynamodbav:"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"`
	GsiPendNtfyEventSortKey      string `json:"GSI_PEND_NTFY_EVENT_SORT_KEY_ID,omitempty" validate:"required,regex=^[A-Z_]+#[0-9T:\\.-]+Z$" dynamodbav:"GSI_PEND_NTFY_EVENT_SORT_KEY_ID"`
	NotificationPendingIndicator string `json:"NTFY_PEND_IND,omitempty" validate:"required,regex=^TRUE$" dynamodbav:"NTFY_PEND_IND"`
}

type FetchPendingNotificationRecordContext struct {
	Context                 context.Context
	NotificationCategory    string
	PageSize                int
	CutoffDate              string
	ExclusiveStartKeyObject PendingNotificationEventIndexKey
}
____________________________________________________________________
>>>>>>handler>>>>>
-----application_activity----
----application_activity_test.go----
package application_activity

import (
	"context"
	"errors"
	"testing"
	"time"

	"github.com/aws/aws-lambda-go/events"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

// validRequestBodyJSON is a sample valid request body as a JSON string.
const validLoanApprovedRequestBodyJSON = `
{
  "applicationId": "501216488",
  "applicationCreatedOn": "2023-10-01T12:34:56.789Z",
  "eventName": "RISK_ASSESSMENT_APPROVED",
  "eventCreatedOn": "2023-10-01T12:34:56.789Z",
  "applicants": [
    {
      "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f888",
      "type": "PRIMARY"
    },
    {
      "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f999",
      "type": "COAPPLICANT"
    }
  ],
  "loanPurpose": "AUTO",
  "loanType": "PERSONAL"
}
`

func TestHandler_ValidRequestAndDBProcessing(t *testing.T) {

	var loanApplicationEventRecordArgs []repository.LoanApplicationEventRecord
	stub := gostub.Stub(&PutLoanApplicationEventRecordsToDynamoDB, func(ctx context.Context, records []repository.LoanApplicationEventRecord) error {
		loanApplicationEventRecordArgs = records
		return nil // Simulate success
	})
	defer stub.Reset()

	req := events.APIGatewayProxyRequest{
		Body: validLoanApprovedRequestBodyJSON,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 204, resp.StatusCode)

	assert.Len(t, loanApplicationEventRecordArgs, 2)
	assert.Equal(t, "501216488", loanApplicationEventRecordArgs[0].LoanApplicationID)
	assert.Equal(t, "2023-10-01T12:34:56.789Z", loanApplicationEventRecordArgs[0].ApplicationCreatedTimestamp)
	assert.Equal(t, "RISK_ASSESSMENT_APPROVED", loanApplicationEventRecordArgs[0].EventName)
	assert.Equal(t, "2023-10-01T12:34:56.789Z", loanApplicationEventRecordArgs[0].EventCreatedTimestamp)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", loanApplicationEventRecordArgs[0].MemberGUID)

	expectedPayload := `{
		"loanPurpose":   "AUTO",
		"loanType":      "PERSONAL",
		"memberGuid":    "87629cca-7ff4-4d96-bafd-295ceea0f888",
		"applicantType": "PRIMARY"
	}`
	assert.JSONEq(t, expectedPayload, loanApplicationEventRecordArgs[0].EventPayload)

	assert.Equal(t, "TRUE", loanApplicationEventRecordArgs[1].NotificationPendingIndicator)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", loanApplicationEventRecordArgs[1].NotificationCategory)
	expectedTTL := time.Now().Add(30 * 24 * time.Hour).Unix()
	actualTTL := loanApplicationEventRecordArgs[1].TTL
	// Allow a 1-minute window for timing differences in test execution
	assert.InDelta(t, expectedTTL, actualTTL, 60, "TTL should be ~30 days from now")

	assert.Equal(t, "501216488", loanApplicationEventRecordArgs[1].LoanApplicationID)
	assert.Equal(t, "2023-10-01T12:34:56.789Z", loanApplicationEventRecordArgs[1].ApplicationCreatedTimestamp)
	assert.Equal(t, "RISK_ASSESSMENT_APPROVED", loanApplicationEventRecordArgs[1].EventName)
	assert.Equal(t, "2023-10-01T12:34:56.789Z", loanApplicationEventRecordArgs[1].EventCreatedTimestamp)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f999", loanApplicationEventRecordArgs[1].MemberGUID)
	expectedPayload = `{
		"loanPurpose":   "AUTO",
		"loanType":      "PERSONAL",
		"memberGuid":    "87629cca-7ff4-4d96-bafd-295ceea0f999",
		"applicantType": "COAPPLICANT"
	}`

	assert.JSONEq(t, expectedPayload, loanApplicationEventRecordArgs[1].EventPayload)

	assert.Equal(t, "TRUE", loanApplicationEventRecordArgs[1].NotificationPendingIndicator)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", loanApplicationEventRecordArgs[1].NotificationCategory)

	expectedTTL = time.Now().Add(30 * 24 * time.Hour).Unix()
	actualTTL = loanApplicationEventRecordArgs[1].TTL
	// Allow a 1-minute window for timing differences in test execution
	assert.InDelta(t, expectedTTL, actualTTL, 60, "TTL should be ~30 days from now")

}

func TestHandler_InvalidJSON(t *testing.T) {
	req := events.APIGatewayProxyRequest{
		Body: "{invalid-json}",
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 400, resp.StatusCode)
}

func TestHandler_MissingRequiredFields(t *testing.T) {
	// Missing required fields (empty JSON)
	invalidBody := `{}`

	req := events.APIGatewayProxyRequest{
		Body: invalidBody,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 400, resp.StatusCode)
}

func TestHandler_InvalidDateFormats(t *testing.T) {
	// Invalid applicant type
	invalidApplicantTypeJSON := `
    {
      "applicationId": "501216488",
      "applicationCreatedOn": "2023-10-01T12:34:56",
      "eventName": "RISK_ASSESSMENT_APPROVED",
      "eventCreatedOn": "2023-10-01T12:34Z",
      "applicants": [
        {
          "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f888",
          "type": "PRIMARY"
        }
      ],
      "loanPurpose": "AUTO",
      "loanType": "PERSONAL"
    }
    `
	req := events.APIGatewayProxyRequest{
		Body: invalidApplicantTypeJSON,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 400, resp.StatusCode)
}

func TestHandler_ValidRequestButBadReqFromDB(t *testing.T) {

	stub := gostub.Stub(&PutLoanApplicationEventRecordsToDynamoDB, func(ctx context.Context, records []repository.LoanApplicationEventRecord) error {
		return errors.New("Bad Request")
	})
	defer stub.Reset()

	req := events.APIGatewayProxyRequest{
		Body: validLoanApprovedRequestBodyJSON,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 400, resp.StatusCode)

}

func TestHandler_ValidRequestButServerErrorFromDB(t *testing.T) {

	stub := gostub.Stub(&PutLoanApplicationEventRecordsToDynamoDB, func(ctx context.Context, records []repository.LoanApplicationEventRecord) error {
		return errors.New("Internal Server Error")
	})
	defer stub.Reset()

	req := events.APIGatewayProxyRequest{
		Body: validLoanApprovedRequestBodyJSON,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 500, resp.StatusCode)

}

const validFundingCompletedRequestBodyJSON = `
{
  "applicationId": "501216488",
  "applicationCreatedOn": "2023-10-01T12:34:56.789Z",
  "eventName": "FUNDING_COMPLETED",
  "eventCreatedOn": "2023-10-01T12:34:56.789Z",
  "applicants": [
    {
      "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f888",
      "type": "PRIMARY"
    },
    {
      "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f999",
      "type": "COAPPLICANT"
    }
  ],
  "loanPurpose": "AUTO",
  "loanType": "PERSONAL"
}
`

func TestHandler_ValidFundingCompletedReqButBadReqFromDB(t *testing.T) {

	stub := gostub.Stub(&UpdateNotificationWithDetails, func(ctx context.Context, records []repository.UpdateApplicationEvent) error {
		return errors.New("Bad Request")
	})
	defer stub.Reset()

	req := events.APIGatewayProxyRequest{
		Body: validFundingCompletedRequestBodyJSON,
	}
	resp, err := Handler(context.Background(), req)
	assert.NoError(t, err)
	assert.Equal(t, 400, resp.StatusCode)

}
_____________________________
-----application_activity.go----
package application_activity

import (
	"context"
	"encoding/json"
	"fmt"
	"strings"

	"github.com/aws/aws-lambda-go/events"
	"github.com/go-playground/validator/v10"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/response_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/validator_util"
)

var (
	log                                      = logger.GetLogger()
	PutLoanApplicationEventRecordsToDynamoDB = repository.PutLoanApplicationEventRecordsToDynamoDB
	UpdateNotificationWithDetails            = repository.UpdateNotificationWithDetails
)

// EventMeta maps event name to category and event type.
type EventMeta struct {
	CategoryName string
	EventType    string
}

// eventMetaMap maps EventName to its metadata.
var eventMetaMap = map[string]EventMeta{
	constant.RiskAssessmentApproved: {
		CategoryName: constant.LoanApprovedFundingNotCompleted,
		EventType:    constant.EventTypeStart,
	},
	constant.RiskAssessmentCounterOffer: {
		CategoryName: constant.LoanApprovedFundingNotCompleted,
		EventType:    constant.EventTypeStart,
	},
	constant.FundingCompleted: {
		CategoryName: constant.LoanApprovedFundingNotCompleted,
		EventType:    constant.EventTypeComplete,
	},
}

// Handler for Lambda function invocation.
func Handler(ctx context.Context, request events.APIGatewayProxyRequest) (events.APIGatewayProxyResponse, error) {
	// Parse Request Body
	var requestBody ApplicationActivity
	err := json.Unmarshal([]byte(strings.TrimSpace(request.Body)), &requestBody)
	if err != nil {
		return response_util.BuildError400()
	}

	if apiGwRes, _ := validateRequestBody(requestBody); apiGwRes.StatusCode > 299 {
		return apiGwRes, nil
	}

	meta, ok := eventMetaMap[requestBody.EventName]
    if !ok {
        return response_util.BuildError400()
    }

	var hasDBError error
	switch meta.EventType {
	case constant.EventTypeStart:
		applicationEvents := mapLoanApplicationEventToRecord(requestBody, meta.CategoryName)
		hasDBError = PutLoanApplicationEventRecordsToDynamoDB(ctx, applicationEvents)
	case constant.EventTypeComplete:
		updateEvents := mapFundingCompletedEventToDB(requestBody, meta.CategoryName)
		hasDBError = UpdateNotificationWithDetails(ctx, updateEvents)
	default:
		return response_util.BuildError400()
	}

	if hasDBError != nil {
		log.WithError(hasDBError).Error("Database operation failed")
		if strings.Contains(hasDBError.Error(), response_util.BadRequest) {
			return response_util.BuildError400()
		}
		return response_util.BuildError500()
	}

	log.Infof("Successfully processed event for LoanApplicationID=%s, LoanType=%s", requestBody.ApplicationID, requestBody.LoanType)
	return response_util.BuildResponse204()
}

func validateRequestBody(requestBody ApplicationActivity) (events.APIGatewayProxyResponse, error) {
	validate, err := initializeValidator()
	if err != nil {
		return response_util.BuildError500()
	}
	err = validate.Struct(requestBody)

	if err != nil {
		var validationErrors []string
		for _, err := range err.(validator.ValidationErrors) {
			validationErrors = append(validationErrors, fmt.Sprintf("Field=%s, Value=%s, Error=%s", err.Field(), err.Value(), err.Tag()))
		}
		log.Errorf("RequestBody Validation Failed - Details: %s", strings.Join(validationErrors, "; "))
		return response_util.BuildError400()
	}
	return events.APIGatewayProxyResponse{}, nil
}

func initializeValidator() (*validator.Validate, error) {
	validate := validator.New(validator.WithRequiredStructEnabled())
	err := validate.RegisterValidation("hasValidDateFormat", validator_util.HasValidDateFormat)
	if err != nil {
		log.WithError(err).Error("Failed to register custom validation function: hasValidEventCreatedOn")
		return nil, fmt.Errorf("failed to register validation: hasValidEventCreatedOn, %w", err)
	}
	return validate, nil
}
__________________________________________________________________________
----mapper_test.go---
package application_activity

import (
	"encoding/json"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

// Sample ApplicationActivity for testing
var counterOffer = ApplicationActivity{
	ApplicationID:        "501216488",
	ApplicationCreatedOn: "2023-10-01T12:34:56.789Z",
	EventName:            "RISK_ASSESSMENT_COUNTER_OFFER",
	EventCreatedOn:       "2023-10-01T12:34:56.789Z",
	Applicants: []Applicant{
		{MemberGUID: "87629cca-7ff4-4d96-bafd-295ceea0f888", Type: "PRIMARY"},
		{MemberGUID: "87629cca-7ff4-4d96-bafd-295ceea0f999", Type: "COAPPLICANT"},
	},
	LoanPurpose: "AUTO",
	LoanType:    "PERSONAL",
}

func TestMapLoanApplicationEventToRecord(t *testing.T) {
	records := mapLoanApplicationEventToRecord(counterOffer, "LOAN_APPROVED_FUNDING_NOT_COMPLETED")
	assert.Equal(t, 2, len(records))

	for i, applicant := range counterOffer.Applicants {
		record := records[i]
		assert.Equal(t, applicant.MemberGUID, record.PK)
		assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#"+counterOffer.ApplicationID, record.SK)
		assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#"+counterOffer.EventCreatedOn, record.GsiPendNtfyEventSK)
		assert.Equal(t, counterOffer.ApplicationID, record.LoanApplicationID)
		assert.Equal(t, counterOffer.ApplicationCreatedOn, record.ApplicationCreatedTimestamp)
		assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", record.NotificationCategory)
		assert.Equal(t, counterOffer.EventName, record.EventName)
		assert.Equal(t, counterOffer.EventCreatedOn, record.EventCreatedTimestamp)
		assert.Equal(t, applicant.MemberGUID, record.MemberGUID)
		assert.Equal(t, "TRUE", record.NotificationPendingIndicator)
		assert.Equal(t, constant.WorkflowLoanApproved, record.CreatedBy)
		assert.NotEmpty(t, record.CreatedTimestamp)
		expectedTTL := time.Now().Add(30 * 24 * time.Hour).Unix()
		// Allow a 1-minute window for timing differences in test execution
		assert.InDelta(t, expectedTTL, record.TTL, 60, "TTL should be ~30 days from now")

		//validate fields are not inserted as part of
		assert.Empty(t, record.CompletedEventName)
		assert.Empty(t, record.CompletedEventTimestamp)
		assert.Empty(t, record.NotificationStatusCode)
		assert.Empty(t, record.NotificationTimestamp)
		assert.Empty(t, record.NotificationAttemptCount)
		assert.Empty(t, record.UpdatedBy)
		assert.Empty(t, record.UpdatedTimestamp)

		// Check EventPayload JSON
		var payload repository.EventPayload
		err := json.Unmarshal([]byte(record.EventPayload), &payload)
		assert.NoError(t, err)
		assert.Equal(t, counterOffer.LoanPurpose, payload.LoanPurpose)
		assert.Equal(t, counterOffer.LoanType, payload.LoanType)
		assert.Equal(t, applicant.MemberGUID, payload.MemberGUID)
		assert.Equal(t, applicant.Type, payload.ApplicantType)

	}
}

func TestMapFundingCompletedEventToDB(t *testing.T) {
	var fundingCompleted = ApplicationActivity{
		ApplicationID:        "501216499",
		ApplicationCreatedOn: "2023-10-01T12:34:56.789Z",
		EventName:            "FUNDING_COMPLETED",
		EventCreatedOn:       "2023-10-01T12:34:56.789Z",
		Applicants: []Applicant{
			{MemberGUID: "87629cca-7ff4-4d96-bafd-295ceea0f888", Type: "PRIMARY"},
			{MemberGUID: "87629cca-7ff4-4d96-bafd-295ceea0f999", Type: "COAPPLICANT"},
		},
		LoanPurpose: "AUTO",
		LoanType:    "PERSONAL",
	}

	records := mapFundingCompletedEventToDB(fundingCompleted, "LOAN_APPROVED_FUNDING_NOT_COMPLETED")
	assert.Equal(t, 2, len(records))

	for i, applicant := range fundingCompleted.Applicants {
		record := records[i]
		assert.Equal(t, applicant.MemberGUID, record.PK)
		assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#"+fundingCompleted.ApplicationID, record.SK)
		assert.Equal(t, applicant.MemberGUID, record.MemberGUID)
		assert.Equal(t, fundingCompleted.EventName, record.CompletedEventName)
		assert.Equal(t, fundingCompleted.EventCreatedOn, record.CompletedEventTimestamp)
		assert.NotEmpty(t, record.UpdatedTimestamp)
		assert.Equal(t, constant.WorkflowFundingCompleted, record.UpdatedBy)
	}
}
______________________________________________________________
-----mapper.go------
package application_activity

import (
	"encoding/json"
	"time"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

func mapLoanApplicationEventToRecord(activity ApplicationActivity, category string) []repository.LoanApplicationEventRecord {
	var events []repository.LoanApplicationEventRecord

	for _, applicant := range activity.Applicants {
		// Map ApplicationActivity to LoanApplicationEventRecord for each applicant
		event := repository.LoanApplicationEventRecord{}
		event.PK = applicant.MemberGUID
		event.SK = category + "#LOAN#" + activity.ApplicationID
		event.GsiPendNtfyEventSK = category + "#" + activity.EventCreatedOn
		event.LoanApplicationID = activity.ApplicationID
		event.ApplicationCreatedTimestamp = activity.ApplicationCreatedOn
		event.NotificationCategory = category
		event.EventName = activity.EventName
		event.EventCreatedTimestamp = activity.EventCreatedOn

		var payLoadString []byte
		var err error
		payLoadString, err = json.Marshal(repository.EventPayload{
			LoanPurpose:   activity.LoanPurpose,
			LoanType:      activity.LoanType,
			MemberGUID:    applicant.MemberGUID,
			ApplicantType: applicant.Type,
		})

		if err != nil {
			log.Errorf("Failed to marshal EventPayload: %v", err)
		}

		event.EventPayload = string(payLoadString)
		event.MemberGUID = applicant.MemberGUID
		event.NotificationPendingIndicator = "TRUE" // set to True to consider this event for notification processing

		event.CreatedTimestamp = time.Now().UTC().Format(constant.RFC3339Milli)
		event.CreatedBy = constant.WorkflowLoanApproved
		event.TTL = time.Now().Unix() + constant.RetentionInDays*24*60*60 // 30 days in seconds

		// Append the event to the slice
		events = append(events, event)
	}

	return events
}

func mapFundingCompletedEventToDB(activity ApplicationActivity, category string) []repository.UpdateApplicationEvent {
	var events []repository.UpdateApplicationEvent

	for _, applicant := range activity.Applicants {
		// Map ApplicationActivity to LoanApplicationEventRecord for each applicant
		event := repository.UpdateApplicationEvent{}
		event.PK = applicant.MemberGUID
		event.SK = category + "#LOAN#" + activity.ApplicationID
		event.MemberGUID = applicant.MemberGUID
		event.CompletedEventName = activity.EventName // "FUNDING_COMPLETED"
		event.CompletedEventTimestamp = activity.EventCreatedOn
		event.UpdatedTimestamp = time.Now().UTC().Format(constant.RFC3339Milli)
		event.UpdatedBy = constant.WorkflowFundingCompleted

		// Append the event to the slice
		events = append(events, event)
	}

	return events
}
________________________________________________________
----model.go---
package application_activity

type ApplicationActivity struct {
	ApplicationID        string      `json:"applicationId" validate:"required"`                           // The unique identifier for the application.
	ApplicationCreatedOn string      `json:"applicationCreatedOn" validate:"required,hasValidDateFormat"` // The timestamp when the application was created (ISO 8601 date-time-with-zone).
	EventName            string      `json:"eventName" validate:"required"`                               // The name of the event (e.g., RISK_ASSESSMENT_APPROVED). Validated in API Gateway.
	EventCreatedOn       string      `json:"eventCreatedOn" validate:"required,hasValidDateFormat"`       // The timestamp when the event was created (ISO 8601 date-time-with-zone).
	Applicants           []Applicant `json:"applicants" validate:"dive"`                                  // A list of applicants associated with the application.
	LoanPurpose          string      `json:"loanPurpose"`                                                 // The purpose of the loan (e.g., AUTO). Validated in API Gateway.
	LoanType             string      `json:"loanType"`                                                    // The type of loan (e.g., PERSONAL).
}

type Applicant struct {
	MemberGUID string `json:"memberGuid" validate:"required"` // The unique identifier for the member.
	Type       string `json:"type" validate:"required"`       // The type of applicant (e.g., PRIMARY, COAPPLICANT).
}
___________________________________________________



