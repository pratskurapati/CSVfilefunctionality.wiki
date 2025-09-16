______fetch_events_test.go--------

package fetch_events

import (
	"context"
	"encoding/json"
	"errors"
	"testing"

	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/domain"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

func TestHandler_SuccessWithNoLastEvaluatedKeyinRes(t *testing.T) {

	mockRecords := []repository.LoanApplicationEventRecord{
		{
			LoanApplicationID:    "1748963983568",
			NotificationCategory: "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
			MemberGUID:           "87629cca-7ff4-4d96-bafd-295ceea0f888",
		},
		{
			LoanApplicationID:    "274896398",
			NotificationCategory: "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
			MemberGUID:           "87629cca-7ff4-4d96-bafd-295ceea0f889",
		},
	}

	stubs := gostub.StubFunc(&GetPendingNotificationRecords, mockRecords, nil, nil)
	defer stubs.Reset()

	jsonInput := `{
	  "pageSize": 3,
	  "notificationCategory":
		"LOAN_APPROVED_FUNDING_NOT_COMPLETED",
	  "exclusiveStartKey": {
		"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": "94875ac6-dab4-4220-b8d8-6f1cc85ab654",
		"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750695380121",
		"GSI_PEND_NTFY_EVENT_SORT_KEY_ID": "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-23T16:16:20.122Z",
		"NTFY_PEND_IND": "TRUE"
	  }
	}`

	var request FetchEventsRequest
	err := json.Unmarshal([]byte(jsonInput), &request)
	if err != nil {
		panic(err)
	}
	resp, err := Handler(context.Background(), request)

	assert.NoError(t, err)
	assert.Len(t, resp.Events, 2)
	assert.Equal(t, "1748963983568", resp.Events[0].ApplicationID)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", resp.Events[0].NotificationCategory)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", resp.Events[0].MemberGUID)
	assert.Equal(t, "274896398", resp.Events[1].ApplicationID)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", resp.Events[1].NotificationCategory) // always set to category from request
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", resp.Events[1].MemberGUID)
}

func TestHandler_RequestWithStartKeyValidationError(t *testing.T) {

	jsonInput := `{
	  "pageSize": 0,
	  "notificationCategory": "",
	  "exclusiveStartKey": {
		"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": "1750695-38Z",
		"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN94875ac6-dab4-4220-b8d8-6f1cc85ab654",
		"GSI_PEND_NTFY_EVENT_SORT_KEY_ID": "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-23T16:16:20.122GMT",
		"NTFY_PEND_IND": "FALSE"
	  }
	}`

	var request FetchEventsRequest
	err := json.Unmarshal([]byte(jsonInput), &request)
	if err != nil {
		panic(err)
	}

	_, err = Handler(context.Background(), request)
	assert.Error(t, err)
	assert.EqualError(t, err, "request Validation Failed - Details: "+
		"Field=PageSize, Value=%!s(int=0), Error=required; "+
		"Field=NotificationCategory, Value=, Error=required; "+
		"Field=PartitionKey, Value=1750695-38Z, Error=regex; "+
		"Field=SortKey, Value=LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN94875ac6-dab4-4220-b8d8-6f1cc85ab654, Error=regex; "+
		"Field=GsiPendNtfyEventSortKey, Value=LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-23T16:16:20.122GMT, Error=regex; "+
		"Field=NotificationPendingIndicator, Value=FALSE, Error=regex")

}

func TestHandler_DynamoDBError(t *testing.T) {
	stubs := gostub.Stub(&GetPendingNotificationRecords, func(fetchCtx domain.FetchPendingNotificationRecordContext) ([]repository.LoanApplicationEventRecord, domain.PendingNotificationEventIndexKey, error) {
		return nil, domain.PendingNotificationEventIndexKey{}, errors.New("db error")
	})
	defer stubs.Reset()

	request := FetchEventsRequest{
		PageSize:               1,
		NotificationCategory: "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
	}

	resp, err := Handler(context.Background(), request)
	assert.Empty(t, resp.Events)
	assert.Error(t, err)
	assert.EqualError(t, err, "error fetching records from dynamodb: db error")
}
___________________________________________
-------fetch_events.go--------
package fetch_events

import (
	"context"
	"fmt"
	"strings"
	"time"

	"github.com/go-playground/validator/v10"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/domain"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/validator_util"
)

var (
	log                           = logger.GetLogger()
	GetPendingNotificationRecords = repository.GetPendingNotificationRecords
)

// Handler retrieves the loan application events eligible for the notification.
func Handler(ctx context.Context, requestPayload FetchEventsRequest) (FetchEventsResponse, error) {
	log.Debug("FetchEventsHandler received request payload with PageSize: ", requestPayload.PageSize, ", ExclusiveStartKey: ", requestPayload.ExclusiveStartKey)

	if err := validateRequest(requestPayload); err != nil {
		return FetchEventsResponse{}, err
	}

	// Calculate the cutoff time (24 hours ago)
	cutoff := time.Now().Add(-constant.LoanApprovedFundingNotCompletedCutOffTime * time.Hour).UTC().Format(constant.RFC3339Milli)

	fetchRecordsContext := domain.FetchPendingNotificationRecordContext{
		Context:                 ctx,
		NotificationCategory:    requestPayload.NotificationCategory,
		PageSize:                requestPayload.PageSize,
		CutoffDate:              cutoff,
		ExclusiveStartKeyObject: requestPayload.ExclusiveStartKey,
	}

	records, lastEvaluatedKey, err := GetPendingNotificationRecords(fetchRecordsContext)

	if err != nil {
		log.WithError(err).Error("Error fetching records from dynamodb")
		return FetchEventsResponse{}, fmt.Errorf("error fetching records from dynamodb: %w", err)
	}

	var events []Event = make([]Event, 0)
	log.Info("Total Fetched records from dynamodb. Total count: ", len(records))
	for _, record := range records {
		if constant.NtfyStatusSuccess == record.NotificationStatusCode {
			log.Warn("Ignoring the record since Notification status is already SUCCESS for LoanApplicationID: ", record.LoanApplicationID)
			continue
		}
		events = append(events, Event{
			ApplicationID:        record.LoanApplicationID,
			NotificationCategory: record.NotificationCategory,
			MemberGUID:           record.MemberGUID,
		})
	}

	return FetchEventsResponse{
		Events:           events,
		LastEvaluatedKey: lastEvaluatedKey,
	}, nil
}

func validateRequest(request FetchEventsRequest) error {
	validate, err := initializeValidator()
	if err != nil {
		log.WithError(err).Error("Validation Initialize Error")
		return fmt.Errorf("validation Initialize Error")
	}
	err = validate.Struct(request)

	if err != nil {
		var validationErrors []string
		for _, err := range err.(validator.ValidationErrors) {
			validationErrors = append(validationErrors, fmt.Sprintf("Field=%s, Value=%s, Error=%s", err.Field(), err.Value(), err.Tag()))
		}

		if len(validationErrors) != 0 {
			log.Errorf("Request Validation Failed - Details: %s", strings.Join(validationErrors, "; "))
			return fmt.Errorf("request Validation Failed - Details: %s", strings.Join(validationErrors, "; "))
		}
	}
	return nil
}

func initializeValidator() (*validator.Validate, error) {
	validate := validator.New(validator.WithRequiredStructEnabled())
	err := validate.RegisterValidation("hasValidDateFormat", validator_util.HasValidDateFormat)
	if err != nil {
		log.WithError(err).Error("Failed to register custom validation function: hasValidEventCreatedOn")
		return nil, fmt.Errorf("failed to register validation: hasValidEventCreatedOn, %w", err)
	}

	if err := validate.RegisterValidation("regex", validator_util.ValidateWithRegex); err != nil {
		log.Errorf("Failed to register custom validation function: %v", err)
		return nil, fmt.Errorf("failed to register validation: hasValidEventCreatedOn, %w", err)
	}

	return validate, nil
}
_________________________________________________________
------model.go-------
package fetch_events

import "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/domain"

type FetchEventsRequest struct {
	PageSize             int                                     `json:"pageSize" validate:"required,min=1"`
	NotificationCategory string                                  `json:"notificationCategory" validate:"required,gt=0"`
	ExclusiveStartKey    domain.PendingNotificationEventIndexKey `json:"exclusiveStartKey" validate:"omitempty"` // Optional, used for pagination
}

type FetchEventsResponse struct {
	Events           []Event                                 `json:"Events"`
	LastEvaluatedKey domain.PendingNotificationEventIndexKey `json:"lastEvaluatedKey"` // Optional, used for pagination
}

type Event struct {
	NotificationCategory string `json:"notificationCategory"`
	ApplicationID        string `json:"applicationId"`
	MemberGUID           string `json:"memberGuid"`
}
______________________________________________________________________
send_notifications
-----mapper_test.go---------
package send_notification

import (
	"encoding/json"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestBuildHerculesRequest(t *testing.T) {
	// Mock input
	requestConfig := HerculesRequestConfig{
		RequestID:      "ApplicationId1234_LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		MemberNumber:   "123456789",
		pushSmartlink:  "https://l.usaa.us/vwCMLqzyF?applicationID=app123",
		inboxSmartlink: "https://l.usaa.us/vwCMLt33Y?applicationID=app123",
	}

	// Expected output as JSON string
	expectedJSON := `{
        "clientSystemType": "Batch",
        "composerParty": {
            "id": "",
            "type": "BTCH"
        },
        "subjectParty": {
            "id": "123456789",
            "type": "USAA"
        },
        "deliveryRequests": [
            {
                "recipientParty": {
                    "id": "123456789",
                    "type": "USAA"
                },
                "recipientType": "PRIMARY"
            }
        ],
        "generationInformation": {
            "assemblyVariables": [],
            "communications": [
                {
                    "generationType": "GENERATED",
                    "name": "518219_NT_Auto_Loan_Aprvl_Flw",
                    "variables": [
                        {
                            "name": "MAIN_TABLE",
                            "variables": [
                                {
                                    "name": "ENT_SMARTLINK_INBOX",
                                    "value": "https://l.usaa.us/vwCMLt33Y?applicationID=app123",
                                    "tokenizationStatus": "NONE",
                                    "tokenizationType": "NONE"
                                },
                                {
                                    "name": "ENT_SMARTLINK_PUSH",
                                    "value": "https://l.usaa.us/vwCMLqzyF?applicationID=app123",
                                    "tokenizationStatus": "NONE",
                                    "tokenizationType": "NONE"
                                }
                            ]
                        }
                    ]
                }
            ]
        },
        "trackingInformation": {
            "requestId": "ApplicationId1234_LOAN_APPROVED_FUNDING_NOT_COMPLETED",
            "subsystemIdentifier": "CLNOTIF"
        }
    }`

	// Call the function
	actualRequest, err := BuildHerculesRequest(requestConfig)
	assert.NoError(t, err)

	// Convert the actual request to JSON for comparison
	actualJSON, err := json.MarshalIndent(actualRequest, "", "  ")
	assert.NoError(t, err)

	// Compare the actual JSON with the expected JSON
	assert.JSONEq(t, expectedJSON, string(actualJSON), "The generated Hercules request does not match the expected output.")
}
___________________________________
send_notifications
------mapper.go------

package send_notification

import (
	"encoding/json"
	"sort"
	"strings"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/hercules"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
)

func BuildHerculesRequest(requestConfig HerculesRequestConfig) (hercules.Request, error) {

	var herculesRequest = hercules.Request{
		ClientSystemType: constant.Batch,
		ComposerParty: hercules.PartyObj{
			ID:   environment_util.GetServiceAccountName(),
			Type: constant.ComposerType,
		},
		SubjectParty: hercules.PartyObj{
			ID:   requestConfig.MemberNumber,
			Type: constant.Usaa,
		},
		DeliveryRequests: []hercules.DeliveryRequestObj{
			{
				RecipientParty: hercules.PartyObj{
					ID:   requestConfig.MemberNumber,
					Type: constant.Usaa,
				},
				RecipientType: constant.Primary,
			},
		},
		GenerationInformation: hercules.GenerationInformation{
			AssemblyVariables: []hercules.SimpleVariable{},
			Communications: []hercules.CommunicationObj{
				{
					GenerationType: constant.Generated,
					Name:           constant.AutoLoanTemplate,
					Variables: []hercules.VariableGroup{
						{
							Name:      constant.MainTableGroup,
							Variables: GetVariableGroup(getTemplateVariables(requestConfig)),
						},
					},
				},
			},
		},
		TrackingInformation: hercules.TrackingInformation{
			RequestID:           requestConfig.RequestID,
			SubsystemIdentifier: constant.ConsumerLendingNotifications,
		},
	}

	logHerculesRequest(&herculesRequest)
	return herculesRequest, nil
}

func getTemplateVariables(requestConfig HerculesRequestConfig) map[string]string {

	templateVars := make(map[string]string)
	templateVars[constant.SmartlinkInbox] = requestConfig.inboxSmartlink
	templateVars[constant.SmartlinkPush] = requestConfig.pushSmartlink

	return templateVars
}

func logHerculesRequest(request *hercules.Request) {
	if environment_util.GetPipelineEnv() == "review" {
		requestJSON, err := json.MarshalIndent(request, "", "  ")
		if err != nil {
			log.Errorf("Error marshalling HerculesRequest: %v", err)
			return
		}
		singleLineJSON := strings.ReplaceAll(string(requestJSON), "\n", " ")
		log.Debugf("HerculesRequest: %s", singleLineJSON)
	}
}

func GetVariableGroup(vars map[string]string) []hercules.SimpleVariable {
	var variables []hercules.SimpleVariable

	for _, key := range sortedKeys(vars) {
		value := vars[key]
		variables = append(variables, hercules.SimpleVariable{
			Name:               key,
			Value:              value,
			TokenizationStatus: constant.None,
			TokenizationType:   constant.None,
		})
	}

	return variables
}

func sortedKeys(vars map[string]string) []string {
	keys := make([]string, 0, len(vars))
	for key := range vars {
		keys = append(keys, key)
	}
	sort.Strings(keys)
	return keys
}
__________________________________________________________________
send_notification
-------model.go----------
package send_notification

import (
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/core_customer"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/pushdevice"
)

type Event struct {
	ApplicationID        string `json:"applicationId"`
	NotificationCategory string `json:"notificationCategory"`
	MemberGUID           string `json:"memberGuid"`
}

type HerculesRequestConfig struct {
	RequestID      string
	MemberNumber   string
	pushSmartlink  string
	inboxSmartlink string
}

type NotificationResponse struct {
	HerculesRequestID     string `json:"herculesRequestId"`
	HerculesResponseID    string `json:"herculesResponseId"`
	NotificationTimestamp string `json:"notificationTimestamp"`
}

type memberResult struct {
	response core_customer.Response
	err      error
}

type pushDeviceResult struct {
	devices []pushdevice.PushResponse
	err     error
}
___________________________________________________
send_notifications
---------send_notification_test.go----------

package send_notification

import (
	"context"
	"errors"
	"os"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/pushdevice"
	"regexp"
	"testing"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"

	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/core_customer"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/hercules"
)

// Mock data
var event = Event{
	ApplicationID:        "appln12345",
	NotificationCategory: "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
	MemberGUID:           "59811634-92da-47ab-835b-9d2985a5491d",
}

func TestNotificationHandler_Success(t *testing.T) {

	_ = os.Setenv("AWS_ENV", "test")
	_ = os.Setenv("SMARTLINK_HOST", "https://rl.usaa.us")
	_ = os.Setenv("ENTERPRISE_API_HOST", "https://rintapi-ent.usaa.com")
	_ = os.Setenv("PIPELINE_ENV", "local")
	defer os.Clearenv()

	//var memberNumber = "987654321"
	var memberNumber = "55737201"
	var coreCustomerResponse = core_customer.Response{
		UsaaNumber: memberNumber,
	}
	stubs := gostub.StubFunc(&GetMemberNumber, coreCustomerResponse, nil)
	defer stubs.Reset()

	// Mock push device service
	mockDevices := []pushdevice.PushResponse{
		{DeviceID: "device1"},
		{DeviceID: "device2"},
	}
	stubs.StubFunc(&GetPushDeviceList, mockDevices, nil)

	var herculesResponse = hercules.Response{
		ID: "HERC:323d7ac9-79f1-43ac-b5c3-533feed98346",
	}

	var capturedHerculesRequest hercules.Request
	stubs.Stub(&SendNotification, func(req hercules.Request) (hercules.Response, error) {
		capturedHerculesRequest = req
		return herculesResponse, nil
	})
	defer stubs.Reset()

	expectedHerculesRequest := hercules.Request{
		ClientSystemType: constant.Batch,
		ComposerParty: hercules.PartyObj{
			ID:   environment_util.GetServiceAccountName(),
			Type: constant.ComposerType,
		},
		SubjectParty: hercules.PartyObj{
			ID:   memberNumber,
			Type: constant.Usaa,
		},
		DeliveryRequests: []hercules.DeliveryRequestObj{
			{
				RecipientParty: hercules.PartyObj{
					ID:   memberNumber,
					Type: constant.Usaa,
				},
				RecipientType: constant.Primary,
			},
		},
		GenerationInformation: hercules.GenerationInformation{
			AssemblyVariables: []hercules.SimpleVariable{},
			Communications: []hercules.CommunicationObj{
				{
					GenerationType: constant.Generated,
					Name:           constant.AutoLoanTemplate,
					Variables: []hercules.VariableGroup{
						{
							Name: constant.MainTableGroup,
							Variables: []hercules.SimpleVariable{
								{
									Name:               constant.SmartlinkInbox,
									Value:              "https://rl.usaa.us/vwCMLt33Y?applicationID=appln12345",
									TokenizationStatus: constant.None,
									TokenizationType:   constant.None,
								},
								{
									Name:               constant.SmartlinkPush,
									Value:              "https://rl.usaa.us/vwCMLqzyF?applicationID=appln12345",
									TokenizationStatus: constant.None,
									TokenizationType:   constant.None,
								},
							},
						},
					},
				},
			},
		},
		TrackingInformation: hercules.TrackingInformation{
			RequestID:           event.ApplicationID + "_" + event.NotificationCategory + "_" + memberNumber,
			SubsystemIdentifier: constant.ConsumerLendingNotifications,
		},
	}

	// Call the handler
	res, err := Handler(context.Background(), event)

	// Assertions
	assert.NoError(t, err)
	assert.Equal(t, expectedHerculesRequest, capturedHerculesRequest)
	assert.Equal(t, expectedHerculesRequest.TrackingInformation.RequestID, res.HerculesRequestID)
	assert.Equal(t, herculesResponse.ID, res.HerculesResponseID)

	// Validate NotificationTimestamp is set and not empty
	assert.NotEmpty(t, res.NotificationTimestamp, "NotificationTimestamp should not be empty")

	// Validate NotificationTimestamp format (ISO 8601 with milliseconds)
	timestampRegex := regexp.MustCompile(`^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$`)
	assert.True(t, timestampRegex.MatchString(res.NotificationTimestamp), "NotificationTimestamp should be in RFC3339 with milliseconds format")

}

func TestNotificationHandler_CoreCustomerError(t *testing.T) {
	// Mock dependencies
	var coreCustomerResponse = core_customer.Response{}
	stubs := gostub.StubFunc(&GetMemberNumber, coreCustomerResponse, assert.AnError)
	defer stubs.Reset()

	// Call the handler
	_, err := Handler(context.Background(), event)

	// Assertions
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "error during corecustomer api for party guid= 59811634-92da-47ab-835b-9d2985a5491d")
}

func TestNotificationHandler_UnSupportedCategory(t *testing.T) {

	unSupportedEvent := Event{
		ApplicationID:        "appln12345",
		NotificationCategory: "DOCUMENT_REQUIRED",
		MemberGUID:           "59811634-92da-47ab-835b-9d2985a5491d",
	}

	_, err := Handler(context.Background(), unSupportedEvent)

	assert.Error(t, err)
	assert.Contains(t, err.Error(), "unsupported notification category= DOCUMENT_REQUIRED")
}

func TestNotificationHandler_HerculesError(t *testing.T) {

	var coreCustomerResponse = core_customer.Response{
		UsaaNumber: "987654321",
	}
	stubs := gostub.StubFunc(&GetMemberNumber, coreCustomerResponse, nil)
	defer stubs.Reset()

	// Mock push device service
	mockDevices := []pushdevice.PushResponse{
		{DeviceID: "device1"},
		{DeviceID: "device2"},
	}
	stubs.StubFunc(&GetPushDeviceList, mockDevices, nil)

	var herculesResponse = hercules.Response{
		ID: "HERC:323d7ac9-79f1-43ac-b5c3-533feed98346",
	}
	stubs.StubFunc(&SendNotification, herculesResponse, assert.AnError)
	defer stubs.Reset()

	// Call the handler
	_, err := Handler(context.Background(), event)

	// Assertions
	assert.Error(t, err)

}

func Test_getMemberAndDevicesConcurrently(t *testing.T) {
	// Save original functions and restore after test
	origGetMemberNumber := GetMemberNumber
	origGetPushDeviceList := GetPushDeviceList
	defer func() {
		GetMemberNumber = origGetMemberNumber
		GetPushDeviceList = origGetPushDeviceList
	}()

	memberGUID := "test-guid"
	mockMember := core_customer.Response{UsaaNumber: "12345"}
	mockDevices := []pushdevice.PushResponse{{DeviceID: "dev1"}, {DeviceID: "dev2"}}

	t.Run("success", func(t *testing.T) {
		GetMemberNumber = func(guid string) (core_customer.Response, error) {
			if guid != memberGUID {
				t.Errorf("unexpected guid: got %s, want %s", guid, memberGUID)
			}
			return mockMember, nil
		}
		GetPushDeviceList = func(guid string) ([]pushdevice.PushResponse, error) {
			if guid != memberGUID {
				t.Errorf("unexpected guid: got %s, want %s", guid, memberGUID)
			}
			return mockDevices, nil
		}

		member, devices, err := getMemberAndDevicesConcurrently(memberGUID)
		assert.NoError(t, err)
		assert.Equal(t, mockMember, member)
		assert.Equal(t, mockDevices, devices)
	})

	t.Run("member error", func(t *testing.T) {
		GetMemberNumber = func(guid string) (core_customer.Response, error) {
			return core_customer.Response{}, errors.New("member error")
		}
		GetPushDeviceList = func(guid string) ([]pushdevice.PushResponse, error) {
			return mockDevices, nil
		}

		_, _, err := getMemberAndDevicesConcurrently(memberGUID)
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "corecustomer")
	})

	t.Run("devices error", func(t *testing.T) {
		GetMemberNumber = func(guid string) (core_customer.Response, error) {
			return mockMember, nil
		}
		GetPushDeviceList = func(guid string) ([]pushdevice.PushResponse, error) {
			return nil, errors.New("devices error")
		}

		_, _, err := getMemberAndDevicesConcurrently(memberGUID)
		assert.Error(t, err)
		assert.Contains(t, err.Error(), "push-device-management")
	})
}
___________________________________________________________
send_notification
-------send_notification.go--------

package send_notification

import (
	"context"
	"fmt"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/pushdevice"
	"time"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/core_customer"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/hercules"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
)

var (
	log               = logger.GetLogger()
	GetMemberNumber   = core_customer.GetMemberNumber
	SendNotification  = hercules.SendNotification
	GetPushDeviceList = pushdevice.GetPushDeviceList
)

func Handler(_ context.Context, event Event) (NotificationResponse, error) {

	var requestConfig HerculesRequestConfig
	var err error

	requestConfig, err = buildHerculesRequestConfig(event)
	if err != nil {
		return NotificationResponse{}, err
	}

	response, e := handleNotification(requestConfig)
	log.Infof("Notification sent successfully: LoanApplicationID=%s, partyId=%s, herculesId=%s, requestId=%s", event.ApplicationID, requestConfig.MemberNumber, response.HerculesResponseID, response.HerculesRequestID)

	return response, e
}

func getMemberAndDevicesConcurrently(memberGUID string) (core_customer.Response, []pushdevice.PushResponse, error) {
	memberCh := make(chan memberResult, 1)
	pushCh := make(chan pushDeviceResult, 1)

	go func() {
		resp, err := GetMemberNumber(memberGUID)
		memberCh <- memberResult{response: resp, err: err}
	}()

	go func() {
		devices, err := GetPushDeviceList(memberGUID)
		pushCh <- pushDeviceResult{devices: devices, err: err}
	}()

	memberRes := <-memberCh
	pushRes := <-pushCh

	// Handle member API error (critical)
	if memberRes.err != nil {
		log.Error("Error during core-customer call: party guid=" + memberGUID)
		return core_customer.Response{}, nil, fmt.Errorf("error during corecustomer api for party guid= %s", memberGUID)
	}

	// Handle push device error (non-critical)
	pushDevices := pushRes.devices
	if pushRes.err != nil {
		log.Errorf("Failed to get push device list: %v", pushRes.err)
		//pushDevices = []pushdevice.PushResponse{} // Continue with empty slice
		return core_customer.Response{}, []pushdevice.PushResponse{}, fmt.Errorf("error during push-device-management api for party guid= %s", memberGUID)
	}

	log.Infof("Found %d push devices for member GUID: %s", len(pushDevices), memberGUID)

	return memberRes.response, pushDevices, nil
}

func buildHerculesRequestConfig(event Event) (HerculesRequestConfig, error) {
	requestConfig := HerculesRequestConfig{}

	if event.NotificationCategory != constant.LoanApprovedFundingNotCompleted {
		log.Error("Unsupported notification category: " + event.NotificationCategory)
		return HerculesRequestConfig{}, fmt.Errorf("unsupported notification category= %s", event.NotificationCategory)
	}

	customerResponse, pushDevices, err := getMemberAndDevicesConcurrently(event.MemberGUID)
	if err != nil {
		log.Error("Error during core-customer call: party guid=" + event.MemberGUID)
		return HerculesRequestConfig{}, fmt.Errorf("error during corecustomer api for party guid= %s", event.MemberGUID)
	}

	log.Infof("Found %d push devices for member GUID: %s", len(pushDevices), event.MemberGUID)

	requestConfig.RequestID = event.ApplicationID + "_" + event.NotificationCategory + "_" + customerResponse.UsaaNumber
	requestConfig.MemberNumber = customerResponse.UsaaNumber
	requestConfig.pushSmartlink = buildSmartlink(constant.PushSmartlinkID, event.ApplicationID)
	requestConfig.inboxSmartlink = buildSmartlink(constant.InboxSmartlinkID, event.ApplicationID)

	return requestConfig, nil
}

func handleNotification(requestConfig HerculesRequestConfig) (NotificationResponse, error) {

	herculesRequest, err := BuildHerculesRequest(requestConfig)
	if err != nil {
		log.WithError(err).Error("Error during hercules mapping: partyId=" + requestConfig.MemberNumber)
		return NotificationResponse{}, err
	}

	var response hercules.Response
	response, err = SendNotification(herculesRequest)
	if err != nil {
		log.WithError(err).Error("Error during hercules call: partyId=" + requestConfig.MemberNumber + ", requestId=" + herculesRequest.TrackingInformation.RequestID)
		return NotificationResponse{}, err
	}

	// Generate timestamp when notification is successfully sent
	notificationTimestamp := time.Now().UTC().Format(constant.RFC3339Milli)

	return NotificationResponse{
		HerculesRequestID:     herculesRequest.TrackingInformation.RequestID,
		HerculesResponseID:    response.ID,
		NotificationTimestamp: notificationTimestamp,
	}, nil
}

func buildSmartlink(smartlinkID string, applicationID string) string {
	if smartlinkID == "" || applicationID == "" {
		log.Error("Smartlink ID or Application ID is empty")
		return ""
	}

	smartlink := fmt.Sprintf("%s/%s?%s=%s", environment_util.GetSmartLinkHost(), smartlinkID, constant.SmartlinkQueryParam, applicationID)
	log.Debugf("Built smartlink: %s", smartlink)
	return smartlink
}
____________________________________________________________________________________
update_notification_status
------model.go----
package update_status

type UpdateNotificationStatusRequest struct {
	IsSuccess             bool   `json:"isSuccess"`
	NotificationCategory  string `json:"notificationCategory"`
	ApplicationID         string `json:"applicationId"`
	MemberGUID            string `json:"memberGuid"`
	HerculesRequestID     string `json:"herculesRequestId"`
	HerculesResponseID    string `json:"herculesResponseId"`
	NotificationTimestamp string `json:"notificationTimestamp"` // ISO 8601 format
}
_______________________________________
update_notification_status
------update_mapper_test.go----
package update_status

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
)

func TestMapNotificationUpdateStatusEventToDB_WithNotificationTimestamp(t *testing.T) {
	// Arrange
	activity := UpdateNotificationStatusRequest{
		IsSuccess:             true,
		NotificationCategory:  "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		ApplicationID:         "1750124308489",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		HerculesRequestID:     "323d7ac9-79f1-43ac-b5c3-533feed98345",
		HerculesResponseID:    "323d7ac9-79f1-43ac-b5c3-533feed98346",
		NotificationTimestamp: "2024-01-15T10:30:45.123Z",
	}

	// Act
	result := mapNotificationUpdateStatusEventToDB(activity)

	// Assert
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", result.PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489", result.SK)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", result.MemberGUID)
	assert.Equal(t, constant.WorkflowUpdateStatus, result.UpdatedBy)
	assert.Equal(t, constant.NtfyStatusSuccess, result.NotificationStatus)
	assert.Equal(t, "2024-01-15T10:30:45.123Z", result.NotificationTimestamp)
	assert.NotEmpty(t, result.UpdatedTimestamp)
}

func TestMapNotificationUpdateStatusEventToDB_WithoutNotificationTimestamp(t *testing.T) {
	// Arrange
	activity := UpdateNotificationStatusRequest{
		IsSuccess:             false,
		NotificationCategory:  "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		ApplicationID:         "1750124308489",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		HerculesRequestID:     "",
		HerculesResponseID:    "",
		NotificationTimestamp: "", // Empty timestamp
	}

	// Act
	result := mapNotificationUpdateStatusEventToDB(activity)

	// Assert
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", result.PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489", result.SK)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", result.MemberGUID)
	assert.Equal(t, constant.WorkflowUpdateStatus, result.UpdatedBy)
	assert.Equal(t, constant.NtfyStatusFailure, result.NotificationStatus)
	assert.Equal(t, "", result.NotificationTimestamp)
	assert.NotEmpty(t, result.UpdatedTimestamp)
}

func TestMapNotificationUpdateStatusEventToDB_TimestampFormat(t *testing.T) {
	// Arrange
	activity := UpdateNotificationStatusRequest{
		IsSuccess:             true,
		NotificationCategory:  "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		ApplicationID:         "1750124308489",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		NotificationTimestamp: "2024-01-15T10:30:45.123Z",
	}

	// Act
	result := mapNotificationUpdateStatusEventToDB(activity)

	// Assert - Verify timestamp format is RFC3339 with milliseconds
	_, err := time.Parse(constant.RFC3339Milli, result.UpdatedTimestamp)
	assert.NoError(t, err, "UpdatedTimestamp should be in RFC3339 with milliseconds format")

	_, err = time.Parse(constant.RFC3339Milli, result.NotificationTimestamp)
	assert.NoError(t, err, "NotificationTimestamp should be in RFC3339 with milliseconds format")
}
____________________________________________________________
update_notification_status
------update_mapper.go-----
package update_status

import (
	"time"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

func mapNotificationUpdateStatusEventToDB(activity UpdateNotificationStatusRequest) repository.UpdateApplicationEvent {
	// Map ApplicationActivity to LoanApplicationEventRecord for each applicant
	event := repository.UpdateApplicationEvent{}
	event.PK = activity.MemberGUID
	event.SK = activity.NotificationCategory + "#LOAN#" + activity.ApplicationID
	event.MemberGUID = activity.MemberGUID
	event.UpdatedTimestamp = time.Now().UTC().Format(constant.RFC3339Milli)
	event.UpdatedBy = constant.WorkflowUpdateStatus
	event.NotificationStatus = constant.NtfyStatusFailure // Default to failure status
	event.NotificationTimestamp = activity.NotificationTimestamp

	if activity.IsSuccess {
		event.NotificationStatus = constant.NtfyStatusSuccess
	}

	return event
}
____________________________________________________________
update_notification_status
--------update_notification_status_test.go-----
package update_status

import (
	"context"
	"encoding/json"
	"errors"
	"testing"

	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
)

func TestHandler_Success(t *testing.T) {
	var updatedRecord = &repository.LoanApplicationEventRecord{
		PK:                       "87629cca-7ff4-4d96-bafd-295ceea0f888",
		SK:                       "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489",
		NotificationAttemptCount: 1,
		NotificationStatusCode:   constant.NtfyStatusSuccess,
	}

	stubs := gostub.Stub(&UpdateNotificationWithStatus, func(ctx context.Context, updateEvent repository.UpdateApplicationEvent) (*repository.LoanApplicationEventRecord, error) {
		return updatedRecord, nil
	})
	defer stubs.Reset()

	stubs.Stub(&CheckAndHandleMaxAttempts, func(ctx context.Context, record *repository.LoanApplicationEventRecord) error {
		return nil
	})

	jsonInput := `{
                          "isSuccess": true,
                          "notificationCategory": "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
                          "applicationId": "1750124308489",
                          "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f888",
                          "herculesRequestId": "323d7ac9-79f1-43ac-b5c3-533feed98345",
                          "herculesResponseId": "323d7ac9-79f1-43ac-b5c3-533feed98346",
                          "notificationTimestamp": "2024-01-15T10:30:45.123Z"
                  }`

	var request UpdateNotificationStatusRequest
	err := json.Unmarshal([]byte(jsonInput), &request)
	if err != nil {
		panic(err)
	}
	err = Handler(context.Background(), request)
	assert.NoError(t, err)
}

func TestHandlerFailure_Success(t *testing.T) {
	var updatedRecord = &repository.LoanApplicationEventRecord{
		PK:                       "87629cca-7ff4-4d96-bafd-295ceea0f888",
		SK:                       "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489",
		NotificationAttemptCount: 2,
		NotificationStatusCode:   constant.NtfyStatusFailure,
	}

	stubs := gostub.Stub(&UpdateNotificationWithStatus, func(ctx context.Context, updateEvent repository.UpdateApplicationEvent) (*repository.LoanApplicationEventRecord, error) {
		return updatedRecord, nil
	})
	defer stubs.Reset()

	stubs.Stub(&CheckAndHandleMaxAttempts, func(ctx context.Context, record *repository.LoanApplicationEventRecord) error {
		return nil
	})

	jsonInput := `{
                          "isSuccess": false,
                          "notificationCategory": "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
                          "applicationId": "1750124308489",
                          "memberGuid": "87629cca-7ff4-4d96-bafd-295ceea0f888",
                          "herculesRequestId": "",
                          "herculesResponseId": "",
						  "notificationTimestamp": ""
                  }`

	var request UpdateNotificationStatusRequest
	err := json.Unmarshal([]byte(jsonInput), &request)
	if err != nil {
		panic(err)
	}
	err = Handler(context.Background(), request)
	assert.NoError(t, err)
}

// TestHandler_ValidationError tests the scenario where the request payload is invalid.
func TestHandler_ValidationError(t *testing.T) {
	stubs := gostub.Stub(&UpdateNotificationWithStatus, func(ctx context.Context, updateEvent repository.UpdateApplicationEvent) (*repository.LoanApplicationEventRecord, error) {
		return nil, errors.New("db error")
	})
	defer stubs.Reset()

	// Invalid JSON input
	jsonInput := `{
		"isSuccess": true,
		"notificationCategory": "",
		"applicationId": "",
		"memberGuid": "",
		"herculesRequestId": "",
		"herculesResponseId": "",
		"notificationTimestamp": ""
	}`

	var request UpdateNotificationStatusRequest
	err := json.Unmarshal([]byte(jsonInput), &request)
	if err != nil {
		panic(err)
	}

	err = Handler(context.Background(), request)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "db error")
}

// TestHandler_WithNotificationTimestamp tests the scenario where NotificationTimestamp is provided from send_notification
func TestHandler_WithNotificationTimestamp(t *testing.T) {
	var updatedRecord = &repository.LoanApplicationEventRecord{
		PK:                       "87629cca-7ff4-4d96-bafd-295ceea0f888",
		SK:                       "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489",
		NotificationAttemptCount: 1,
	}

	stubs := gostub.Stub(&UpdateNotificationWithStatus, func(ctx context.Context, updateEvent repository.UpdateApplicationEvent) (*repository.LoanApplicationEventRecord, error) {
		return updatedRecord, nil
	})
	defer stubs.Reset()

	stubs.Stub(&CheckAndHandleMaxAttempts, func(ctx context.Context, record *repository.LoanApplicationEventRecord) error {
		return nil
	})

	request := UpdateNotificationStatusRequest{
		IsSuccess:             true,
		NotificationCategory:  "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		ApplicationID:         "1750124308489",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		HerculesRequestID:     "323d7ac9-79f1-43ac-b5c3-533feed98345",
		HerculesResponseID:    "323d7ac9-79f1-43ac-b5c3-533feed98346",
		NotificationTimestamp: "2024-01-15T10:30:45.123Z",
	}

	err := Handler(context.Background(), request)
	assert.NoError(t, err)
}

// TestHandler_WithoutNotificationTimestamp tests the scenario where NotificationTimestamp is empty
func TestHandler_WithoutNotificationTimestamp(t *testing.T) {
	var updatedRecord = &repository.LoanApplicationEventRecord{
		PK:                       "87629cca-7ff4-4d96-bafd-295ceea0f888",
		SK:                       "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1750124308489",
		NotificationAttemptCount: 1,
	}

	stubs := gostub.Stub(&UpdateNotificationWithStatus, func(ctx context.Context, updateEvent repository.UpdateApplicationEvent) (*repository.LoanApplicationEventRecord, error) {
		return updatedRecord, nil
	})
	defer stubs.Reset()

	stubs.Stub(&CheckAndHandleMaxAttempts, func(ctx context.Context, record *repository.LoanApplicationEventRecord) error {
		return nil
	})

	request := UpdateNotificationStatusRequest{
		IsSuccess:             false,
		NotificationCategory:  "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		ApplicationID:         "1750124308489",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		HerculesRequestID:     "",
		HerculesResponseID:    "",
		NotificationTimestamp: "", // Empty timestamp
	}

	err := Handler(context.Background(), request)
	assert.NoError(t, err)
}
____________________________________________
update_notification_status
-----update_notification_status.go-----
package update_status

import (
	"context"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/repository"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
)

var (
	log                          = logger.GetLogger()
	UpdateNotificationWithStatus = repository.UpdateNotificationWithStatus
	CheckAndHandleMaxAttempts    = repository.CheckAndHandleMaxAttempts
)

func Handler(ctx context.Context, requestPayload UpdateNotificationStatusRequest) error {
	log.WithField("requestPayload", requestPayload).Debug("UpdateNotificationStatusHandler received request payload")
	//build the update status event
	updateStatusEvent := mapNotificationUpdateStatusEventToDB(requestPayload)
	// Call repository to update NotificationStatusCode and UpdatedTimestamp
	updatedRecord, hasDBError := UpdateNotificationWithStatus(ctx, updateStatusEvent)

	if hasDBError != nil {
		log.WithError(hasDBError).Errorf("Failed to update notification status for ApplicationID: %s, herculesRequestId: %s, herculesResponseId: %s, Error: %v", requestPayload.ApplicationID, requestPayload.HerculesRequestID, requestPayload.HerculesResponseID, hasDBError)
		return hasDBError
	}
	err := CheckAndHandleMaxAttempts(ctx, updatedRecord)
	if err != nil {
		log.WithError(err).Errorf("Failed to handle max attempts for ApplicationID: %s, herculesRequestId: %s, herculesResponseId: %s, Error: %v", requestPayload.ApplicationID, requestPayload.HerculesRequestID, requestPayload.HerculesResponseID, err)
		return err
	}

	log.Infof("Notification status updated successfully for LoanApplicationID: %s, MemberGuid: %s", requestPayload.ApplicationID, requestPayload.MemberGUID)
	return nil
}
________________________________________________
repository
-------dynamo_db_test.go----------
package repository

import (
	"context"
	"errors"
	"regexp"
	"strings"
	"testing"
	"time"

	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb/types"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/domain"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/response_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
)

func TestPutLoanApplicationEventRecordsToDynamoDB_Success(t *testing.T) {
	var transactWriteItemsInput *dynamodb.TransactWriteItemsInput
	stub := gostub.Stub(&TransactWriteItems, func(ctx context.Context, input *dynamodb.TransactWriteItemsInput, optFns ...func(*dynamodb.Options)) (*dynamodb.TransactWriteItemsOutput, error) {
		transactWriteItemsInput = input
		return &dynamodb.TransactWriteItemsOutput{}, nil
	})

	defer stub.Reset()

	// Create a LoanApplicationEventRecord with all fields populated using sample values.
	events := []LoanApplicationEventRecord{
		{
			PK:                           "87629cca-7ff4-4d96-bafd-295ceea0f888",
			SK:                           "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#501216488",
			GsiPendNtfyEventSK:           "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2023-10-01T12:34:56.789Z",
			LoanApplicationID:            "501216488",
			ApplicationCreatedTimestamp:  "2023-10-01T12:34:56.789Z",
			NotificationCategory:         "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
			EventName:                    "RISK_ASSESSMENT_APPROVED",
			EventCreatedTimestamp:        "2023-10-01T12:34:56.789Z",
			EventPayload:                 `{"LoanPurpose":"AUTO","LoanType":"PERSONAL","MemberGuid":"87629cca-7ff4-4d96-bafd-295ceea0f888","ApplicantType":"PRIMARY"}`,
			MemberGUID:                   "87629cca-7ff4-4d96-bafd-295ceea0f888",
			NotificationPendingIndicator: "TRUE",
			CreatedTimestamp:             "2023-10-01T12:34:56.789Z",
			CreatedBy:                    "SystemUpdate",
			TTL:                          time.Now().Unix(), // Example TTL value (30 days from now)
		},
	}
	err := PutLoanApplicationEventRecordsToDynamoDB(context.Background(), events)

	assert.NoError(t, err)
	assert.NotNil(t, transactWriteItemsInput)
	assert.Len(t, transactWriteItemsInput.TransactItems, len(events))

	putItem := transactWriteItemsInput.TransactItems[0].Put.Item
	assert.NotNil(t, putItem)

	// Assert Actual DB Field Name and its Value
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", getStringValue(putItem, "BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"))
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#501216488", getStringValue(putItem, "BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"))
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2023-10-01T12:34:56.789Z", getStringValue(putItem, "GSI_PEND_NTFY_EVENT_SORT_KEY_ID"))
	assert.Equal(t, "501216488", getStringValue(putItem, "LOAN_APPL_ID"))
	assert.Equal(t, "2023-10-01T12:34:56.789Z", getStringValue(putItem, "APPL_CREA_TS"))
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", getStringValue(putItem, "NTFY_CTGY_NM"))
	assert.Equal(t, "RISK_ASSESSMENT_APPROVED", getStringValue(putItem, "EVENT_NM"))
	assert.Equal(t, "2023-10-01T12:34:56.789Z", getStringValue(putItem, "EVENT_CREA_TS"))
	assert.Equal(t, `{"LoanPurpose":"AUTO","LoanType":"PERSONAL","MemberGuid":"87629cca-7ff4-4d96-bafd-295ceea0f888","ApplicantType":"PRIMARY"}`, getStringValue(putItem, "EVENT_PYLD_TXT"))
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", getStringValue(putItem, "MBR_GUID_ID"))
	assert.Equal(t, "TRUE", getStringValue(putItem, "NTFY_PEND_IND"))
	assert.Equal(t, "2023-10-01T12:34:56.789Z", getStringValue(putItem, "CREA_TS"))
	assert.Equal(t, "SystemUpdate", getStringValue(putItem, "CREA_ID"))
	assert.IsType(t, &types.AttributeValueMemberN{}, putItem["TIME_TO_LIVE_EPOCH_TS"])

	assert.Nil(t, putItem["COMPL_EVENT_NM"])
	assert.Nil(t, putItem["COMPL_EVENT_TS"])
	assert.Nil(t, putItem["NTFY_STAT_CD"])
	assert.Nil(t, putItem["NTFY_TS"])
	assert.Nil(t, putItem["NTFY_ATMPT_CNT"])
	assert.Nil(t, putItem["UpdatedTimestamp"])
	assert.Nil(t, putItem["UpdatedBy"])
}

func getStringValue(item map[string]types.AttributeValue, key string) string {
	return item[key].(*types.AttributeValueMemberS).Value
}

func TestPutLoanApplicationEventRecordsToDynamoDB_ConditionalCheckFailed(t *testing.T) {
	stub := gostub.StubFunc(&TransactWriteItems, nil, &types.TransactionCanceledException{})
	defer stub.Reset()

	events := []LoanApplicationEventRecord{
		{PK: "pk1", SK: "sk1"},
	}
	err := PutLoanApplicationEventRecordsToDynamoDB(context.Background(), events)
	assert.Error(t, err)
	assert.Equal(t, response_util.BadRequest, err.Error())
}

func TestPutLoanApplicationEventRecordsToDynamoDB_InternalServerError(t *testing.T) {
	stub := gostub.StubFunc(&TransactWriteItems, nil, errors.New("some other DB error"))
	defer stub.Reset()

	events := []LoanApplicationEventRecord{
		{PK: "pk1", SK: "sk1"},
	}
	err := PutLoanApplicationEventRecordsToDynamoDB(context.Background(), events)
	assert.Error(t, err)
	assert.Equal(t, response_util.InternalServerError, err.Error())
}

func TestUpdateNotificationWithDetails_Success(t *testing.T) {
	var updateItem *dynamodb.UpdateItemInput
	stub := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		updateItem = input
		return &dynamodb.UpdateItemOutput{}, nil
	})
	defer stub.Reset()

	events := []UpdateApplicationEvent{
		{
			PK:                      "87629cca-7ff4-4d96-bafd-295ceea0f888",
			SK:                      "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#05281217",
			LoanApplicationID:       "05281217",
			MemberGUID:              "87629cca-7ff4-4d96-bafd-295ceea0f888",
			CompletedEventName:      "FUNDING_COMPLETED",
			CompletedEventTimestamp: "2023-10-01T12:34:56.789Z",
			UpdatedTimestamp:        "2023-10-01T12:34:56.789Z",
			UpdatedBy:               "SystemUpdate",
		},
	}
	err := UpdateNotificationWithDetails(context.Background(), events)
	assert.NoError(t, err)
	assert.NotNil(t, updateItem)

	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f888", updateItem.Key["BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#05281217", updateItem.Key["BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"].(*types.AttributeValueMemberS).Value)

	expectedUpdateExpression := `REMOVE NTFY_PEND_IND SET
        COMPL_EVENT_NM = :complEventName,
        COMPL_EVENT_TS = :complEventTimestamp,
        UPDT_TS = :updateTimestamp,
        UPDT_ID = :updateId`
	assert.Equal(t, removeFormattingAndExtraSpaces(*updateItem.UpdateExpression), removeFormattingAndExtraSpaces(expectedUpdateExpression))
}

func TestUpdateNotificationWithDetails_ConditionalCheckFailed(t *testing.T) {
	stub := gostub.StubFunc(&UpdateItem, nil, &types.ConditionalCheckFailedException{})
	defer stub.Reset()

	events := []UpdateApplicationEvent{
		{
			PK:                      "pk1",
			SK:                      "sk1",
			LoanApplicationID:       "pk1",
			MemberGUID:              "mg1",
			CompletedEventName:      "FUNDING_COMPLETED",
			CompletedEventTimestamp: "2023-10-01T12:34:56.789Z",
			UpdatedTimestamp:        "2023-10-01T12:34:56.789Z",
			UpdatedBy:               "SystemUpdate",
		},
	}
	err := UpdateNotificationWithDetails(context.Background(), events)
	assert.Error(t, err)
	assert.Equal(t, response_util.BadRequest, err.Error())
}

func TestUpdateNotificationWithDetails_InternalServerError(t *testing.T) {
	stub := gostub.StubFunc(&UpdateItem, nil, errors.New("some other DB error"))
	defer stub.Reset()

	events := []UpdateApplicationEvent{
		{
			PK:                      "pk1",
			SK:                      "sk1",
			LoanApplicationID:       "pk1",
			MemberGUID:              "mg1",
			CompletedEventName:      "FUNDING_COMPLETED",
			CompletedEventTimestamp: "2023-10-01T12:34:56.789Z",
			UpdatedTimestamp:        "2023-10-01T12:34:56.789Z",
			UpdatedBy:               "SystemUpdate",
		},
	}
	err := UpdateNotificationWithDetails(context.Background(), events)
	assert.Error(t, err)
	assert.Equal(t, response_util.InternalServerError, err.Error())
}

func TestGetPendingNotificationRecords_WithRecursive_InputValidation(t *testing.T) {
	var queryInput []*dynamodb.QueryInput
	dbCallCount := 0
	stub := gostub.Stub(&Query, func(ctx context.Context, input *dynamodb.QueryInput, optFns ...func(*dynamodb.Options)) (*dynamodb.QueryOutput, error) {
		queryInput = append(queryInput, input)
		dbCallCount++
		if input.Limit != nil && *input.Limit == 1 {
			return &dynamodb.QueryOutput{
				Items: []map[string]types.AttributeValue{
					{
						"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "94875ac6-dab4-4220-b8d8-6f1cc85ab654"},
						"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749643592"},
						"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-05T18:55:19.646Z"},
						"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "1749643592"},
						"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED"},
						"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "94875ac6-dab4-4220-b8d8-6f1cc85ab654"},
					},
					// Below item is returned only when the limit is set to 1 and to test this record is not processed in logic
					{
						"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "R"},
						"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "R"},
						"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "R"},
						"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "R"},
						"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "R"},
						"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "R"},
						"EVENT_NM":                          &types.AttributeValueMemberS{Value: "R"},
						"EVENT_CREA_TS":                     &types.AttributeValueMemberS{Value: "R"},
					},
				},
			}, nil
		}
		return &dynamodb.QueryOutput{
			// it simulates that everytime only one record is returned by the db irresepective of limit count
			Items: []map[string]types.AttributeValue{
				{
					"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "87629cca-7ff4-4d96-bafd-295ceea0f889"},
					"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749149719646"},
					"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-05T18:55:19.646Z"},
					"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "1749149719646"},
					"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED"},
					"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "87629cca-7ff4-4d96-bafd-295ceea0f889"},
					"EVENT_NM":                          &types.AttributeValueMemberS{Value: "RISK_ASSESSMENT_APPROVED"},
					"EVENT_CREA_TS":                     &types.AttributeValueMemberS{Value: "2025-06-05T18:55:19.646Z"},
				},
			},
			LastEvaluatedKey: map[string]types.AttributeValue{
				"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e450"},
				"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e498"},
				"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "0x400089e480"},
				"NTFY_PEND_IND":                     &types.AttributeValueMemberS{Value: "0x400089e468"},
			},
		}, nil
	})
	defer stub.Reset()

	cutOff := time.Now().Add(-24 * time.Hour).Unix()
	cutOffStr := time.Unix(cutOff, 0).UTC().Format("2006-01-02T15:04:00Z")

	startKey := "LOAN_APPROVED_FUNDING_NOT_COMPLETED" + "#0000-01-01T00:00:00.000Z"
    endKey := "LOAN_APPROVED_FUNDING_NOT_COMPLETED" + "#" + cutOffStr

	fetchCtx := domain.FetchPendingNotificationRecordContext{
		Context:                 context.Background(),
		NotificationCategory:    "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		PageSize:                3,
		CutoffDate:              cutOffStr,
		ExclusiveStartKeyObject: domain.PendingNotificationEventIndexKey{},
	}

	records, _, err := GetPendingNotificationRecords(fetchCtx)
	assert.NoError(t, err)

	// QueryInput Assertion
	assert.Equal(t, "GSI_PEND_NTFY_EVENT", *queryInput[0].IndexName)
	assert.Equal(t, "NTFY_PEND_IND = :ntfyPendInd AND GSI_PEND_NTFY_EVENT_SORT_KEY_ID BETWEEN :startKey AND :endKey", *queryInput[0].KeyConditionExpression)
	assert.Equal(t, "TRUE", queryInput[0].ExpressionAttributeValues[":ntfyPendInd"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, startKey, queryInput[0].ExpressionAttributeValues[":startKey"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, endKey, queryInput[0].ExpressionAttributeValues[":endKey"].(*types.AttributeValueMemberS).Value)

	assert.Equal(t, "(attribute_not_exists(NTFY_ATMPT_CNT) OR NTFY_ATMPT_CNT < :maxAttempts)", *queryInput[0].FilterExpression)

	assert.Equal(t, map[string]types.AttributeValue(nil), queryInput[0].ExclusiveStartKey)

	expectedExclusiveStartKey := map[string]types.AttributeValue{
		"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e450"},
		"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e498"},
		"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "0x400089e480"},
		"NTFY_PEND_IND":                     &types.AttributeValueMemberS{Value: "0x400089e468"},
	}
	assert.Equal(t, expectedExclusiveStartKey, queryInput[1].ExclusiveStartKey)
	assert.Equal(t, expectedExclusiveStartKey, queryInput[2].ExclusiveStartKey)

	// QueryOutput Assertion
	assert.Equal(t, 3, dbCallCount)
	assert.Len(t, records, 3)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", records[0].PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749149719646", records[0].SK)
	assert.Equal(t, "1749149719646", records[0].LoanApplicationID)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", records[0].NotificationCategory)

	assert.Equal(t, "1749149719646", records[0].LoanApplicationID)
	assert.Equal(t, "1749149719646", records[1].LoanApplicationID)
	assert.Equal(t, "1749643592", records[2].LoanApplicationID)

	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", records[0].MemberGUID)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", records[1].MemberGUID)
	assert.Equal(t, "94875ac6-dab4-4220-b8d8-6f1cc85ab654", records[2].MemberGUID)
}

func TestGetPendingNotificationRecords_WithRecursiveAndStartKey_InputValidation(t *testing.T) {
	var queryInput []*dynamodb.QueryInput
	dbCallCount := 0
	stub := gostub.Stub(&Query, func(ctx context.Context, input *dynamodb.QueryInput, optFns ...func(*dynamodb.Options)) (*dynamodb.QueryOutput, error) {
		queryInput = append(queryInput, input)
		dbCallCount++
		if input.Limit != nil && *input.Limit == 1 {
			return &dynamodb.QueryOutput{
				Items: []map[string]types.AttributeValue{
					{
						"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "94875ac6-dab4-4220-b8d8-6f1cc85ab654"},
						"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749643592"},
						"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-05T18:55:19.646Z"},
						"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "1749643592"},
						"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED"},
						"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "94875ac6-dab4-4220-b8d8-6f1cc85ab654"},
					},
					// Below item is returned only when the limit is set to 1 and to test this record is not processed in logic
					{
						"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "R"},
						"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "R"},
						"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "R"},
						"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "R"},
						"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "R"},
						"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "R"},
						"EVENT_NM":                          &types.AttributeValueMemberS{Value: "R"},
						"EVENT_CREA_TS":                     &types.AttributeValueMemberS{Value: "R"},
					},
				},
			}, nil
		}
		return &dynamodb.QueryOutput{
			// it simulates that everytime only one record is returned by the db irresepective of limit count
			Items: []map[string]types.AttributeValue{
				{
					"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "87629cca-7ff4-4d96-bafd-295ceea0f889"},
					"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749149719646"},
					"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-06-05T18:55:19.646Z"},
					"LOAN_APPL_ID":                      &types.AttributeValueMemberS{Value: "1749149719646"},
					"NTFY_CTGY_NM":                      &types.AttributeValueMemberS{Value: "LOAN_APPROVED_FUNDING_NOT_COMPLETED"},
					"MBR_GUID_ID":                       &types.AttributeValueMemberS{Value: "87629cca-7ff4-4d96-bafd-295ceea0f889"},
					"EVENT_NM":                          &types.AttributeValueMemberS{Value: "RISK_ASSESSMENT_APPROVED"},
					"EVENT_CREA_TS":                     &types.AttributeValueMemberS{Value: "2025-06-05T18:55:19.646Z"},
				},
			},
			LastEvaluatedKey: map[string]types.AttributeValue{
				"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e450"},
				"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e498"},
				"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "0x400089e480"},
				"NTFY_PEND_IND":                     &types.AttributeValueMemberS{Value: "0x400089e468"},
			},
		}, nil
	})
	defer stub.Reset()

	cutOff := time.Now().Add(-24 * time.Hour).Unix()
	cutOffStr := time.Unix(cutOff, 0).UTC().Format("2006-01-02T15:04:00Z")

	startKey := "LOAN_APPROVED_FUNDING_NOT_COMPLETED" + "#0000-01-01T00:00:00.000Z"
    endKey := "LOAN_APPROVED_FUNDING_NOT_COMPLETED" + "#" + cutOffStr

	fetchCtx := domain.FetchPendingNotificationRecordContext{
		Context:                context.Background(),
		NotificationCategory:   "LOAN_APPROVED_FUNDING_NOT_COMPLETED",
		PageSize:               2,
		CutoffDate:             cutOffStr,
		ExclusiveStartKeyObject: domain.PendingNotificationEventIndexKey{
			PartitionKey:                 "dummy-member-guid",
			SortKey:                      "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#98765421",
			GsiPendNtfyEventSortKey:      "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-01-01T13:59:19.999Z",
			NotificationPendingIndicator: "TRUE",
		},
	}

	records, _, err := GetPendingNotificationRecords(fetchCtx)
	assert.NoError(t, err)

	// QueryInput Assertion
	assert.Equal(t, "GSI_PEND_NTFY_EVENT", *queryInput[0].IndexName)
	assert.Equal(t, "NTFY_PEND_IND = :ntfyPendInd AND GSI_PEND_NTFY_EVENT_SORT_KEY_ID BETWEEN :startKey AND :endKey", *queryInput[0].KeyConditionExpression)
	assert.Equal(t, "TRUE", queryInput[0].ExpressionAttributeValues[":ntfyPendInd"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, startKey, queryInput[0].ExpressionAttributeValues[":startKey"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, endKey, queryInput[0].ExpressionAttributeValues[":endKey"].(*types.AttributeValueMemberS).Value)

	assert.Equal(t, "(attribute_not_exists(NTFY_ATMPT_CNT) OR NTFY_ATMPT_CNT < :maxAttempts)", *queryInput[0].FilterExpression)

	// First startkey assertion
	assert.Equal(t, "dummy-member-guid", getValueFromLastEvaluatedKeyMap(queryInput[0].ExclusiveStartKey, "BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"))
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#98765421", getValueFromLastEvaluatedKeyMap(queryInput[0].ExclusiveStartKey, "BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"))
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#2025-01-01T13:59:19.999Z", getValueFromLastEvaluatedKeyMap(queryInput[0].ExclusiveStartKey, "GSI_PEND_NTFY_EVENT_SORT_KEY_ID"))
	assert.Equal(t, "TRUE", getValueFromLastEvaluatedKeyMap(queryInput[0].ExclusiveStartKey, "NTFY_PEND_IND"))

	// Lastevaluvated key must be set as startkey for second recursive call
	expectedExclusiveStartKey := map[string]types.AttributeValue{
		"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e450"},
		"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: "0x400089e498"},
		"GSI_PEND_NTFY_EVENT_SORT_KEY_ID":   &types.AttributeValueMemberS{Value: "0x400089e480"},
		"NTFY_PEND_IND":                     &types.AttributeValueMemberS{Value: "0x400089e468"},
	}
	assert.Equal(t, expectedExclusiveStartKey, queryInput[1].ExclusiveStartKey)

	// QueryOutput Assertion
	assert.Equal(t, 2, dbCallCount)
	assert.Len(t, records, 2)
	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", records[0].PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#LOAN#1749149719646", records[0].SK)
	assert.Equal(t, "1749149719646", records[0].LoanApplicationID)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED", records[0].NotificationCategory)

	assert.Equal(t, "1749149719646", records[0].LoanApplicationID)
	assert.Equal(t, "1749643592", records[1].LoanApplicationID)

	assert.Equal(t, "87629cca-7ff4-4d96-bafd-295ceea0f889", records[0].MemberGUID)
	assert.Equal(t, "94875ac6-dab4-4220-b8d8-6f1cc85ab654", records[1].MemberGUID)
}

func TestGetPendingNotificationRecords_NoRecords(t *testing.T) {
	stub := gostub.Stub(&Query, func(ctx context.Context, input *dynamodb.QueryInput, optFns ...func(*dynamodb.Options)) (*dynamodb.QueryOutput, error) {
		return &dynamodb.QueryOutput{
			Items:            []map[string]types.AttributeValue{},
			LastEvaluatedKey: map[string]types.AttributeValue{},
		}, nil
	})
	defer stub.Reset()

	fetchCtx := domain.FetchPendingNotificationRecordContext{
		Context:                 context.Background(),
		PageSize:                1000,
		CutoffDate:              time.Now().GoString(),
		ExclusiveStartKeyObject: domain.PendingNotificationEventIndexKey{},
	}
	records, _, err := GetPendingNotificationRecords(fetchCtx)
	assert.NoError(t, err)

	assert.Len(t, records, 0)
}

func TestGetPendingNotificationRecords_QueryError(t *testing.T) {
	stub := gostub.StubFunc(&Query, nil, errors.New("query error"))
	defer stub.Reset()

	cutOff := time.Now().Add(-24 * time.Hour).Unix()
	cutOffStr := time.Unix(cutOff, 0).UTC().Format("2006-01-02T15:04:00Z")

	fetchCtx := domain.FetchPendingNotificationRecordContext{
		Context:                 context.Background(),
		PageSize:                1,
		CutoffDate:              cutOffStr,
		ExclusiveStartKeyObject: domain.PendingNotificationEventIndexKey{},
	}

	records, _, err := GetPendingNotificationRecords(fetchCtx)
	assert.Error(t, err)
	assert.Nil(t, records)
}

func TestUpdateNotificationWithStatus_Success(t *testing.T) {
	var updateItem *dynamodb.UpdateItemInput
	stub := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		updateItem = input
		// return a object based on the input data
		attributes := map[string]types.AttributeValue{
			"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": input.Key["BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"],
			"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": input.Key["BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"],
			"NTFY_STAT_CD":                      &types.AttributeValueMemberS{Value: "SUCCESS"},
			"NTFY_ATMPT_CNT":                    &types.AttributeValueMemberN{Value: "1"},
			"NTFY_TS":                           input.ExpressionAttributeValues[":ntfyTs"],
			"UPDT_TS":                           input.ExpressionAttributeValues[":updateTimestamp"],
			"UPDT_ID":                           input.ExpressionAttributeValues[":updateId"],
		}
		return &dynamodb.UpdateItemOutput{Attributes: attributes}, nil
	})
	defer stub.Reset()

	event := UpdateApplicationEvent{
		PK:                    "05281217",
		SK:                    "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888",
		LoanApplicationID:     "05281217",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		UpdatedTimestamp:      "2023-10-01T12:34:56.789Z",
		NotificationTimestamp: "2023-10-01T12:34:56.789Z",
		UpdatedBy:             "SystemUpdate",
		NotificationStatus:    "SUCCESS",
	}
	result, err := UpdateNotificationWithStatus(context.Background(), event)
	assert.NoError(t, err)
	assert.NotNil(t, updateItem)
	assert.NotNil(t, result)

	// Validar las claves de DynamoDB
	assert.Equal(t, "05281217", updateItem.Key["BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888", updateItem.Key["BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"].(*types.AttributeValueMemberS).Value)

	// Validar el objeto devuelto
	assert.Equal(t, "05281217", result.PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888", result.SK)
	assert.Equal(t, constant.NtfyStatusSuccess, result.NotificationStatusCode)
	assert.Equal(t, 1, result.NotificationAttemptCount)

	expectedUpdateExpression := `REMOVE NTFY_PEND_IND SET
									NTFY_STAT_CD = :ntfyStatCd,
									NTFY_ATMPT_CNT =  if_not_exists(NTFY_ATMPT_CNT, :zero) + :incr,
									UPDT_TS = :updateTimestamp,
									UPDT_ID = :updateId,
									NTFY_TS = :ntfyTs`

	assert.Equal(t, removeFormattingAndExtraSpaces(expectedUpdateExpression), removeFormattingAndExtraSpaces(*updateItem.UpdateExpression))
}

func TestUpdateNotificationWithStatus_isSuccess_false(t *testing.T) {
	var updateItem *dynamodb.UpdateItemInput
	stub := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		updateItem = input
		// return a object based on the input data
		attributes := map[string]types.AttributeValue{
			"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": input.Key["BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"],
			"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": input.Key["BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"],
			"NTFY_STAT_CD":                      &types.AttributeValueMemberS{Value: "FAILURE"},
			"NTFY_ATMPT_CNT":                    &types.AttributeValueMemberN{Value: "1"},
			"NTFY_TS":                           input.ExpressionAttributeValues[":ntfyTs"],
			"UPDT_TS":                           input.ExpressionAttributeValues[":updateTimestamp"],
			"UPDT_ID":                           input.ExpressionAttributeValues[":updateId"],
		}
		return &dynamodb.UpdateItemOutput{Attributes: attributes}, nil
	})
	defer stub.Reset()

	event := UpdateApplicationEvent{
		PK:                    "05281217",
		SK:                    "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888",
		LoanApplicationID:     "05281217",
		MemberGUID:            "87629cca-7ff4-4d96-bafd-295ceea0f888",
		UpdatedTimestamp:      "2023-10-01T12:34:56.789Z",
		NotificationTimestamp: "",
		UpdatedBy:             "SystemUpdate",
		NotificationStatus:    "FAILURE",
	}
	result, err := UpdateNotificationWithStatus(context.Background(), event)
	assert.NoError(t, err)
	assert.NotNil(t, updateItem)
	assert.NotNil(t, result)

	// Validar las claves de DynamoDB
	assert.Equal(t, "05281217", updateItem.Key["BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"].(*types.AttributeValueMemberS).Value)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888", updateItem.Key["BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"].(*types.AttributeValueMemberS).Value)

	// Validar el objeto devuelto
	assert.Equal(t, "05281217", result.PK)
	assert.Equal(t, "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888", result.SK)
	assert.Equal(t, constant.NtfyStatusFailure, result.NotificationStatusCode)
	assert.Equal(t, 1, result.NotificationAttemptCount)

	expectedUpdateExpression := `SET NTFY_STAT_CD = :ntfyStatCd,
									NTFY_ATMPT_CNT =  if_not_exists(NTFY_ATMPT_CNT, :zero) + :incr,
									UPDT_TS = :updateTimestamp,
									UPDT_ID = :updateId`

	assert.Equal(t, removeFormattingAndExtraSpaces(expectedUpdateExpression), removeFormattingAndExtraSpaces(*updateItem.UpdateExpression))
}

func TestUpdateNotificationWithStatus_InternalServerError(t *testing.T) {
	stub := gostub.StubFunc(&UpdateItem, nil, errors.New("some other DB error"))
	defer stub.Reset()

	event := UpdateApplicationEvent{
		PK:                 "05281217",
		SK:                 "LOAN_APPROVED_FUNDING_NOT_COMPLETED#MEMBER#87629cca-7ff4-4d96-bafd-295ceea0f888",
		LoanApplicationID:  "05281217",
		MemberGUID:         "87629cca-7ff4-4d96-bafd-295ceea0f888",
		UpdatedTimestamp:   "2023-10-01T12:34:56.789Z",
		UpdatedBy:          "SystemUpdate",
		NotificationStatus: "SUCCESS",
	}
	_, err := UpdateNotificationWithStatus(context.Background(), event)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "some other DB error")
}

func TestCheckAndHandleMaxAttempts_BelowLimit(t *testing.T) {
	updatedRecord := &LoanApplicationEventRecord{
		PK:                       "testApp123",
		SK:                       "LOAN_APPROVED#MEMBER#testGuid",
		NotificationAttemptCount: 2, // Below limit of 3
	}

	err := CheckAndHandleMaxAttempts(context.Background(), updatedRecord)
	assert.NoError(t, err)
}

func TestCheckAndHandleMaxAttempts_ExceededLimit(t *testing.T) {
	var updateItemCalled bool
	stubs := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		updateItemCalled = true
		// Verify the update expression removes NTFY_PEND_IND
		assert.Contains(t, *input.UpdateExpression, "REMOVE NTFY_PEND_IND")
		return &dynamodb.UpdateItemOutput{}, nil
	})
	defer stubs.Reset()

	updatedRecord := &LoanApplicationEventRecord{
		PK:                       "testApp123",
		SK:                       "LOAN_APPROVED#MEMBER#testGuid",
		NotificationAttemptCount: 4, // Exceeds limit of 3

	}

	err := CheckAndHandleMaxAttempts(context.Background(), updatedRecord)
	assert.NoError(t, err)
	assert.True(t, updateItemCalled, "UpdateItem should have been called to remove NTFY_PEND_IND")
}

func TestCheckAndHandleMaxAttempts_NilRecord(t *testing.T) {
	err := CheckAndHandleMaxAttempts(context.Background(), nil)
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "cannot check max attempts: updatedRecord is nil")
}

func TestCheckAndHandleMaxAttempts_UpdateFailure(t *testing.T) {
	stubs := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		return nil, errors.New("DynamoDB error")
	})
	defer stubs.Reset()

	updatedRecord := &LoanApplicationEventRecord{
		PK:                           "testApp123",
		SK:                           "LOAN_APPROVED#MEMBER#testGuid",
		NotificationAttemptCount:     3, // Exceeds limit
		NotificationPendingIndicator: "TRUE",
	}

	// Should not return error even if NTFY_PEND_IND removal fails
	err := CheckAndHandleMaxAttempts(context.Background(), updatedRecord)
	assert.NoError(t, err, "CheckAndHandleMaxAttempts should not fail even if NTFY_PEND_IND removal fails")
}

func TestUpdateNotificationWithStatus_ReturnsUpdatedRecord(t *testing.T) {
	expectedRecord := LoanApplicationEventRecord{
		PK:                       "testApp123",
		SK:                       "LOAN_APPROVED#MEMBER#testGuid",
		NotificationAttemptCount: 2,
		NotificationStatusCode:   "SUCCESS",
	}

	// Mock the UpdateItem to return the expected record
	stubs := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		// Simulate DynamoDB returning the updated record
		attributes := map[string]types.AttributeValue{
			"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID": &types.AttributeValueMemberS{Value: expectedRecord.PK},
			"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID": &types.AttributeValueMemberS{Value: expectedRecord.SK},
			"NTFY_ATMPT_CNT":                    &types.AttributeValueMemberN{Value: "2"},
			"NTFY_STAT_CD":                      &types.AttributeValueMemberS{Value: "SUCCESS"},
		}
		return &dynamodb.UpdateItemOutput{Attributes: attributes}, nil
	})
	defer stubs.Reset()

	updateEvent := UpdateApplicationEvent{
		PK:                    "testApp123",
		SK:                    "LOAN_APPROVED#MEMBER#testGuid",
		MemberGUID:            "testGuid",
		NotificationStatus:    "SUCCESS",
		NotificationTimestamp: "2024-01-15T10:30:45.123Z",
		UpdatedTimestamp:      "2024-01-15T10:30:45.123Z",
		UpdatedBy:             "test",
	}

	result, err := UpdateNotificationWithStatus(context.Background(), updateEvent)
	assert.NoError(t, err)
	assert.NotNil(t, result)
	assert.Equal(t, expectedRecord.PK, result.PK)
	assert.Equal(t, expectedRecord.SK, result.SK)
	assert.Equal(t, expectedRecord.NotificationAttemptCount, result.NotificationAttemptCount)
}

// TestUpdateNotificationWithStatus_ConditionalCheckFailed tests ConditionalCheckFailedException when record doesn't exist
func TestUpdateNotificationWithStatus_ConditionalCheckFailed(t *testing.T) {
	stubs := gostub.Stub(&UpdateItem, func(ctx context.Context, input *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error) {
		return nil, &types.ConditionalCheckFailedException{}
	})
	defer stubs.Reset()

	updateEvent := UpdateApplicationEvent{
		PK:                    "nonexistent",
		SK:                    "LOAN_APPROVED#MEMBER#testGuid",
		MemberGUID:            "testGuid",
		NotificationStatus:    "SUCCESS",
		NotificationTimestamp: "2024-01-15T10:30:45.123Z",
		UpdatedTimestamp:      "2024-01-15T10:30:45.123Z",
		UpdatedBy:             "test",
	}

	result, err := UpdateNotificationWithStatus(context.Background(), updateEvent)
	assert.Error(t, err)
	assert.Nil(t, result)
	// The function returns the original AWS SDK error, which is ConditionalCheckFailedException
	// We check for the error type name since the exact message format may vary
	assert.Contains(t, err.Error(), "ConditionalCheckFailedException")
}

func removeFormattingAndExtraSpaces(input string) string {
	// Replace all whitespace (including tabs, newlines) with a single space
	re := regexp.MustCompile(`\s+`)
	cleaned := re.ReplaceAllString(input, " ")
	// Trim leading and trailing spaces
	return strings.TrimSpace(cleaned)
}
___________________________________________________________________
repository
--------dynamo_db.go------
package repository

import (
	"context"
	"errors"
	"strconv"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb/types"
	"github.com/aws/aws-xray-sdk-go/xray"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/domain"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/response_util"
)

var (
	log      = logger.GetLogger()
	dbClient *dynamodb.Client

	TransactWriteItems func(ctx context.Context, params *dynamodb.TransactWriteItemsInput, optFns ...func(*dynamodb.Options)) (*dynamodb.TransactWriteItemsOutput, error)
	UpdateItem         func(ctx context.Context, params *dynamodb.UpdateItemInput, optFns ...func(*dynamodb.Options)) (*dynamodb.UpdateItemOutput, error)
	Query              func(ctx context.Context, params *dynamodb.QueryInput, optFns ...func(*dynamodb.Options)) (*dynamodb.QueryOutput, error)
)

func init() {
	sess, err := config.LoadDefaultConfig(context.Background())

	if err != nil {
		panic("Failed to load AWS Configuration")
	}

	dbClient = dynamodb.NewFromConfig(sess)

	_ = xray.Configure(xray.Config{
		DaemonAddr:     "127.0.0.1:2000", // default
		ServiceVersion: "1.2.3",
	})
	// xray.AWS(DynamoClient)

	TransactWriteItems = dbClient.TransactWriteItems
	UpdateItem = dbClient.UpdateItem
	Query = dbClient.Query
}

var dynamoTable = environment_util.GetDynamodbTableName()

func PutLoanApplicationEventRecordsToDynamoDB(ctx context.Context, loanAppEvents []LoanApplicationEventRecord) error {
	transactItems := make([]types.TransactWriteItem, 0, len(loanAppEvents))

	for _, loanAppEvent := range loanAppEvents {
		event, err := attributevalue.MarshalMap(loanAppEvent)
		if err != nil {
			log.Errorf("Error marshalling loan application event: %v", err)
			return err
		}

		// Add the Put operation to the transaction
		transactItems = append(transactItems, types.TransactWriteItem{
			Put: &types.Put{
				TableName:           &dynamoTable,
				Item:                event,
				ConditionExpression: aws.String("attribute_not_exists(" + constant.PartitionKey + ") AND attribute_not_exists(" + constant.SortKey + ")"),
			},
		})
	}

	transactWriteInput := &dynamodb.TransactWriteItemsInput{
		TransactItems: transactItems,
	}

	_, err := TransactWriteItems(ctx, transactWriteInput)
	if err != nil {
		log.Errorf("Error during transaction: %v", err)
		var txCancelErr *types.TransactionCanceledException
		if errors.As(err, &txCancelErr) {
			return errors.New(response_util.BadRequest)
		}
		return errors.New(response_util.InternalServerError)
	}

	return nil
}

func UpdateNotificationWithDetails(ctx context.Context, updateApplicationEvents []UpdateApplicationEvent) error {
	for _, event := range updateApplicationEvents {
		applicationID := event.LoanApplicationID
		memberGUID := event.MemberGUID
		// Define the key for the item to update
		key := map[string]types.AttributeValue{
			constant.PartitionKey: &types.AttributeValueMemberS{Value: event.PK},
			constant.SortKey:      &types.AttributeValueMemberS{Value: event.SK},
		}

		updateExpression := `REMOVE NTFY_PEND_IND SET
        COMPL_EVENT_NM = :complEventName,
        COMPL_EVENT_TS = :complEventTimestamp,
        UPDT_TS = :updateTimestamp,
        UPDT_ID = :updateId`

		// Define the expression attribute values
		expressionAttributeValues := map[string]types.AttributeValue{
			":complEventName":      &types.AttributeValueMemberS{Value: event.CompletedEventName},
			":complEventTimestamp": &types.AttributeValueMemberS{Value: event.CompletedEventTimestamp},
			":updateTimestamp":     &types.AttributeValueMemberS{Value: event.UpdatedTimestamp},
			":updateId":            &types.AttributeValueMemberS{Value: event.UpdatedBy},
		}

		// Create the UpdateItemInput
		updateItemInput := &dynamodb.UpdateItemInput{
			TableName:                 &dynamoTable,
			Key:                       key,
			UpdateExpression:          &updateExpression,
			ExpressionAttributeValues: expressionAttributeValues,
			ConditionExpression:       aws.String("attribute_exists(" + constant.PartitionKey + ") AND attribute_exists(" + constant.SortKey + ")"),
		}

		// Execute the update operation
		_, err := UpdateItem(ctx, updateItemInput)
		if err != nil {
			var conditionalCheckFailedEx *types.ConditionalCheckFailedException
			if errors.As(err, &conditionalCheckFailedEx) {
				log.Errorf("Item not found for PK: %s, SK: %s in DynamoDB. Update aborted.", applicationID, memberGUID)
				return errors.New(response_util.BadRequest)
			}

			log.Errorf("Error updating item for PK: %s, SK: %s in DynamoDB: %v", applicationID, memberGUID, err)
			return errors.New(response_util.InternalServerError)

		}
		log.Debugf("Successfully updated item for PK: %s, SK: %s in DynamoDB", event.PK, event.SK)
	}

	return nil
}

// GetPendingNotificationRecords retrieves loan application event records that are pending notification
func GetPendingNotificationRecords(fetchRecordsContext domain.FetchPendingNotificationRecordContext) ([]LoanApplicationEventRecord, domain.PendingNotificationEventIndexKey, error) {
	requestedPageSize := fetchRecordsContext.PageSize
	ctx := fetchRecordsContext.Context
	exclusiveStartKeyAsStruct := fetchRecordsContext.ExclusiveStartKeyObject
	cutoff := fetchRecordsContext.CutoffDate
	notificationCategory := fetchRecordsContext.NotificationCategory
	log.Infof("Fetching pending notification records with PageSize: %d, Cutoff: %s, NotificationCategory: %v, ExclusiveStartKey: %+v",
		requestedPageSize, cutoff, notificationCategory, exclusiveStartKeyAsStruct)

	var results []LoanApplicationEventRecord
	var lastEvaluatedKey map[string]types.AttributeValue
	var lastEvaluatedKeyAsStruct domain.PendingNotificationEventIndexKey

	if (exclusiveStartKeyAsStruct != domain.PendingNotificationEventIndexKey{}) {
		exclusiveStartKey, err := attributevalue.MarshalMap(exclusiveStartKeyAsStruct)
		if err != nil {
			log.Errorf("Error marshalling startKeyObj to attributevalue Map: %v", err)
			return nil, domain.PendingNotificationEventIndexKey{}, err
		}
		if len(exclusiveStartKey) > 0 {
			lastEvaluatedKey = exclusiveStartKey
			log.Infof("Starting from provided LastEvaluatedKey: %+v", lastEvaluatedKey)
		}
	}

	collected := 0
	for {
		remaining := requestedPageSize - collected
		if remaining <= 0 {
			break
		}
		if collected > 0 {
			log.Infof("Fetching additional records from DynamoDB. Records collected so far: %d out of requested: %d", collected, requestedPageSize)
		}

		output, e := queryPendingNotificationRecords(ctx, notificationCategory, cutoff, remaining, lastEvaluatedKey)
		if e != nil {
			return results, lastEvaluatedKeyAsStruct, e
		}
		lastEvaluatedKey = output.LastEvaluatedKey

		if len(output.Items) < remaining {
			//Output items can be less than requested. This may be Total avaialable records or due to filtering or the 1MB size limit of DynamoDB.
			log.Infof("DynamoDB Query returned %d records, which is less than requested %d records.  ScannedCount: %d", len(output.Items), remaining, output.ScannedCount)
		}

		//Marshall the items into LoanApplicationEventRecord
		for _, item := range output.Items {
			var record LoanApplicationEventRecord
			if e := attributevalue.UnmarshalMap(item, &record); e != nil {
				log.Errorf("Error unmarshalling DynamoDB item: %v", e)
				return nil, lastEvaluatedKeyAsStruct, e
			}
			log.Debugf("Retrieved DynamoDB item: LoanApplicationID:%s Guid:%s TimeStamp:%s ", record.LoanApplicationID, record.MemberGUID, record.EventCreatedTimestamp)
			results = append(results, record)
			collected++

			if collected >= requestedPageSize {
				log.Infof("Collected enough records for pagesize %d, stopping data marshalling of query results", collected)
				//break out of Marshalling for loop to stop collecting more records
				break
			}
		}

		if len(output.Items) == 0 || len(output.LastEvaluatedKey) == 0 || collected >= requestedPageSize {
			// No more items returned or collected enough records
			break
		}
	}

	if len(lastEvaluatedKey) > 0 {
		if e := attributevalue.UnmarshalMap(lastEvaluatedKey, &lastEvaluatedKeyAsStruct); e != nil {
			log.Errorf("Error serializing LastEvaluatedKey: %v", e)
			return nil, domain.PendingNotificationEventIndexKey{}, e
		}
	}

	return results, lastEvaluatedKeyAsStruct, nil
}

func queryPendingNotificationRecords(ctx context.Context, notificationCategory string, cutoff string, remaining int, exclusiveStartKey map[string]types.AttributeValue) (*dynamodb.QueryOutput, error) {
	input := &dynamodb.QueryInput{
		TableName:              &dynamoTable,
		IndexName:              aws.String("GSI_PEND_NTFY_EVENT"),
		KeyConditionExpression: aws.String(constant.NotificationPendingIndicator + " = :ntfyPendInd AND " + constant.GsiPendNtfyEventSortKey + " BETWEEN :startKey AND :endKey"),
		Limit:                  aws.Int32(int32(remaining)),
	}

	startKey := notificationCategory + "#" + constant.DynamoDBMinTimestamp
	endKey := notificationCategory + "#" + cutoff

	// Build ExpressionAttributeValues and FilterExpression for notificationCategory
	exprAttrValues := map[string]types.AttributeValue{
		":ntfyPendInd": &types.AttributeValueMemberS{Value: "TRUE"},
		":startKey":    &types.AttributeValueMemberS{Value: startKey},
		":endKey":      &types.AttributeValueMemberS{Value: endKey},
		":maxAttempts": &types.AttributeValueMemberN{Value: constant.NotificationRetryAttempts},
	}

	filterExpr := "(attribute_not_exists(" + constant.NotificationAttemptCount + ") OR " + constant.NotificationAttemptCount + " < :maxAttempts)"

	input.FilterExpression = aws.String(filterExpr)
	input.ExpressionAttributeValues = exprAttrValues

	// Set ExclusiveStartKey if provided
	if exclusiveStartKey != nil {
		input.ExclusiveStartKey = exclusiveStartKey
	}

	// Query the Index
	output, err := Query(ctx, input)
	if err != nil {
		log.Errorf("Error querying DynamoDB: %v", err)
		return nil, err
	}

	// Log the LastEvaluatedKey for debugging and pagination tracing
	if len(output.LastEvaluatedKey) > 0 {
		//LastEvaluatedKey has object format as: map[BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID:0x400089e450 BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID:0x400089e498 EVENT_CREA_TS:0x400089e480 NTFY_PEND_IND:0x400089e468]"
		printKeyValues(output.LastEvaluatedKey)
	} else {
		log.Debug("DynamoDB Query returned no LastEvaluatedKey (end of results)")
	}

	return output, nil
}

func printKeyValues(keys map[string]types.AttributeValue) {
	log.Debugf("LastEvaluatedKeyValues: LoanApplicationID:%s Guid:%s TimeStamp:%s ", getValueFromLastEvaluatedKeyMap(keys, constant.PartitionKey), getValueFromLastEvaluatedKeyMap(keys, constant.SortKey), getValueFromLastEvaluatedKeyMap(keys, constant.EventCreatedTimestamp))
}

func getValueFromLastEvaluatedKeyMap(lastEvaluatedKey map[string]types.AttributeValue, key string) string {
	if _, exists := lastEvaluatedKey[key]; exists {
		return lastEvaluatedKey[key].(*types.AttributeValueMemberS).Value
	}
	return ""
}

// removeNotificationPendingIndicator removes the NTFY_PEND_IND attribute when max retry attempts are exceeded
func removeNotificationPendingIndicator(ctx context.Context, pk, sk string) error {

	key := map[string]types.AttributeValue{
		constant.PartitionKey: &types.AttributeValueMemberS{Value: pk},
		constant.SortKey:      &types.AttributeValueMemberS{Value: sk},
	}

	updateItemInput := &dynamodb.UpdateItemInput{
		TableName:           &dynamoTable,
		Key:                 key,
		UpdateExpression:    aws.String("REMOVE " + constant.NotificationPendingIndicator),
		ConditionExpression: aws.String("attribute_exists(" + constant.PartitionKey + ") AND attribute_exists(" + constant.SortKey + ")"),
	}

	_, err := UpdateItem(ctx, updateItemInput)
	if err != nil {
		log.Errorf("Error removing NTFY_PEND_IND for PK: %s, SK: %s: %v", pk, sk, err)
		return err
	}

	return nil
}

// checkAndHandleMaxAttempts checks if max retry attempts are exceeded and removes NTFY_PEND_IND if needed
func CheckAndHandleMaxAttempts(ctx context.Context, updatedRecord *LoanApplicationEventRecord) error {
	if updatedRecord == nil {
		log.Warn("Cannot check max attempts: updatedRecord is nil")
		return errors.New("cannot check max attempts: updatedRecord is nil")
	}

	maxAttempts, err := strconv.Atoi(constant.NotificationRetryAttempts)
	if err != nil {
		log.Errorf("Failed to convert NotificationRetryAttempts to int: %v", err)
		return err
	}

	if updatedRecord.NotificationAttemptCount >= maxAttempts {
		log.Infof("Max notification attempts (%d) exceeded for PK: %s, SK: %s. Current attempts: %d",
			maxAttempts, updatedRecord.PK, updatedRecord.SK, updatedRecord.NotificationAttemptCount)

		err := removeNotificationPendingIndicator(ctx, updatedRecord.PK, updatedRecord.SK)
		if err != nil {
			// Log warning but don't fail the main operation since the first update was successful
			log.Warnf("Failed to remove NTFY_PEND_IND after max attempts reached for PK: %s, SK: %s. Error: %v",
				updatedRecord.PK, updatedRecord.SK, err)
		}
	}
	return nil
}

// processUpdateResponse processes the DynamoDB update response and unmarshals it to LoanApplicationEventRecord
func processUpdateResponse(output *dynamodb.UpdateItemOutput, pk, sk string) (*LoanApplicationEventRecord, error) {
	if output.Attributes == nil {
		log.Errorf("No attributes returned from DynamoDB update operation for PK: %s, SK: %s", pk, sk)
		return nil, errors.New("no attributes returned from DynamoDB update operation")
	}

	var updatedRecord LoanApplicationEventRecord
	err := attributevalue.UnmarshalMap(output.Attributes, &updatedRecord)
	if err != nil {
		log.Errorf("Error unmarshalling updated record from DynamoDB for PK: %s, SK: %s: %v", pk, sk, err)
		return nil, err
	}
	return &updatedRecord, nil
}

func UpdateNotificationWithStatus(ctx context.Context, updateApplicationEvent UpdateApplicationEvent) (*LoanApplicationEventRecord, error) {
	applicationID := updateApplicationEvent.PK
	memberGUID := updateApplicationEvent.MemberGUID

	// Define the key for the item to update
	key := map[string]types.AttributeValue{
		constant.PartitionKey: &types.AttributeValueMemberS{Value: updateApplicationEvent.PK},
		constant.SortKey:      &types.AttributeValueMemberS{Value: updateApplicationEvent.SK},
	}

	updateExpression := `SET
        		NTFY_STAT_CD = :ntfyStatCd,
        		NTFY_ATMPT_CNT =  if_not_exists(NTFY_ATMPT_CNT, :zero) + :incr,
        		UPDT_TS = :updateTimestamp,
        		UPDT_ID = :updateId`
	// Define the expression attribute values
	expressionAttributeValues := map[string]types.AttributeValue{
		":ntfyStatCd":      &types.AttributeValueMemberS{Value: updateApplicationEvent.NotificationStatus},
		":incr":            &types.AttributeValueMemberN{Value: "1"},
		":zero":            &types.AttributeValueMemberN{Value: "0"},
		":updateTimestamp": &types.AttributeValueMemberS{Value: updateApplicationEvent.UpdatedTimestamp},
		":updateId":        &types.AttributeValueMemberS{Value: updateApplicationEvent.UpdatedBy},
	}
	if updateApplicationEvent.NotificationStatus == constant.NtfyStatusSuccess {
		updateExpression = `REMOVE NTFY_PEND_IND ` + updateExpression
		updateExpression += `, NTFY_TS = :ntfyTs`
		expressionAttributeValues[":ntfyTs"] = &types.AttributeValueMemberS{Value: updateApplicationEvent.NotificationTimestamp}
	}
	log.Debugf("updateExpression for updating notification status: %s", updateExpression)

	// Create the UpdateItemInput
	updateItemInput := &dynamodb.UpdateItemInput{
		TableName:                 &dynamoTable,
		Key:                       key,
		UpdateExpression:          &updateExpression,
		ExpressionAttributeValues: expressionAttributeValues,
		ConditionExpression:       aws.String("attribute_exists(" + constant.PartitionKey + ") AND attribute_exists(" + constant.SortKey + ")"),
		ReturnValues:              types.ReturnValueAllNew, // Return the updated record
	}

	// Execute the update operation
	output, err := UpdateItem(ctx, updateItemInput)
	if err != nil {
		var conditionalCheckFailedEx *types.ConditionalCheckFailedException
		if errors.As(err, &conditionalCheckFailedEx) {
			log.Errorf("Record not found for PK: %s, SK: %s in DynamoDB. The record may not exist or keys may be incorrect. Error: %v", applicationID, updateApplicationEvent.SK, err)
			return nil, err
		}

		log.Errorf("Error updating notification status for PK: %s, SK: %s in DynamoDB: %v", applicationID, memberGUID, err)
		return nil, err
	}

	// Process the update response and unmarshal to LoanApplicationEventRecord
	updatedRecord, err := processUpdateResponse(output, applicationID, updateApplicationEvent.SK)
	if err != nil {
		return nil, err
	}

	log.Infof("Successfully updated notification status for PK: %s, SK: %s.",
		updateApplicationEvent.PK, updateApplicationEvent.SK)

	return updatedRecord, nil
}
____________________________________________________
repository
-----model.go------
package repository

// Database Design Wiki: https://wiki.usaa.com/display/OMNI/Consumer+Lending+-Member+Notifications+-++DynamoDB+Table+Design

type LoanApplicationEventRecord struct {
	PK                           string `dynamodbav:"BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"`
	SK                           string `dynamodbav:"BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"`
    GsiPendNtfyEventSK           string `dynamodbav:"GSI_PEND_NTFY_EVENT_SORT_KEY_ID"`
	LoanApplicationID            string `dynamodbav:"LOAN_APPL_ID"`
	ApplicationCreatedTimestamp  string `dynamodbav:"APPL_CREA_TS"`
	NotificationCategory         string `dynamodbav:"NTFY_CTGY_NM"`
	EventName                    string `dynamodbav:"EVENT_NM"`
	EventCreatedTimestamp        string `dynamodbav:"EVENT_CREA_TS"`
	EventPayload                 string `dynamodbav:"EVENT_PYLD_TXT"`
	MemberGUID                   string `dynamodbav:"MBR_GUID_ID"`
	NotificationPendingIndicator string `dynamodbav:"NTFY_PEND_IND"`
	CompletedEventName           string `dynamodbav:"COMPL_EVENT_NM,omitempty"` // Ignore when saving to DynamoDb
	CompletedEventTimestamp      string `dynamodbav:"COMPL_EVENT_TS,omitempty"`
	NotificationStatusCode       string `dynamodbav:"NTFY_STAT_CD,omitempty"`
	NotificationTimestamp        string `dynamodbav:"NTFY_TS,omitempty"`
	NotificationAttemptCount     int    `dynamodbav:"NTFY_ATMPT_CNT,omitempty"`
	CreatedTimestamp             string `dynamodbav:"CREA_TS"`
	UpdatedTimestamp             string `dynamodbav:"UPDT_TS,omitempty"`
	CreatedBy                    string `dynamodbav:"CREA_ID"`
	UpdatedBy                    string `dynamodbav:"UPDT_ID,omitempty"`
	TTL                          int64  `dynamodbav:"TIME_TO_LIVE_EPOCH_TS,unixtime"`
}

type EventPayload struct {
	LoanPurpose   string `json:"loanPurpose"`
	LoanType      string `json:"loanType"`
	MemberGUID    string `json:"memberGuid"`
	ApplicantType string `json:"applicantType"`
}

type UpdateApplicationEvent struct {
	PK                      string
	SK                      string
	LoanApplicationID       string
	MemberGUID              string
	CompletedEventName      string
	CompletedEventTimestamp string
	UpdatedTimestamp        string
	UpdatedBy               string
	NotificationStatus      string
	NotificationTimestamp   string
}
_____________________________________________________


