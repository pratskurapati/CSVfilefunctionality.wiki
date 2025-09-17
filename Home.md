-------core_customer_api_test.go------

package core_customer

import (
	"net/http"
	"testing"

	"github.com/jarcoal/httpmock"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"

	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
)

func TestGetMemberNumber(t *testing.T) {

	stubs := gostub.Stub(&GetAPIKey, func() string {
		return "mockAPIKey"
	})
	defer stubs.Reset()

	stubs.Stub(&GetDataAPIHost, func() string {
		return "https://rintapi-data.usaa.com"
	})
	defer stubs.Reset()

	httpmock.ActivateNonDefault(restyClient.Client.GetClient())
	defer httpmock.DeactivateAndReset()

	// Test case: core-customer returns a successful response
	httpmock.RegisterResponder("GET", "https://rintapi-data.usaa.com/v2/enterprise/core-customer-guid/party/id/59811634-92da-47ab-835b-9d2985a5491d",
		httpmock.NewStringResponder(http.StatusOK, `{
												"id": "59811634-92da-47ab-835b-9d2985a5491d",
												"usaaNumber": "055345484",
												"usaaNumberType": "USAA",
												"partyType": "I"
												}`))

	res, err := GetMemberNumber("59811634-92da-47ab-835b-9d2985a5491d")
	assert.NoError(t, err)
	assert.Equal(t, "055345484", res.UsaaNumber)

	// Test case: Hercules API returns an error response
	httpmock.RegisterResponder("GET", "https://rintapi-data.usaa.com/v2/enterprise/core-customer-guid/party/id/test-guid-59811634-92da-47ab-835b",
		httpmock.NewStringResponder(http.StatusInternalServerError, `Internal Server Error`))

	_, err1 := GetMemberNumber("test-guid-59811634-92da-47ab-835b")
	assert.Error(t, err1)
	assert.Contains(t, err1.Error(), "Internal Server Error")

}
__________________________________________________________________________________
-------core_customer_api.go-----
package core_customer

import (
	"encoding/json"
	"errors"
	"net/http"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
)

var (
	GetAPIKey      = environment_util.GetAPIKey
	GetDataAPIHost = environment_util.GetDataAPIHost
)

func GetMemberNumber(guid string) (Response, error) {

	resp, err := restyClient.Client.R().
		SetHeader(constant.HeaderAccept, constant.ContentTypeJSON).
		SetHeader(constant.HeaderAPIKey, GetAPIKey()).
		Get(GetDataAPIHost() + "/v2/enterprise/core-customer-guid/party/id/" + guid)

	if err != nil {
		return Response{}, err
	}

	if resp.StatusCode() != http.StatusOK {
		return Response{}, errors.New("CoreCustomer API failed with status code: " + resp.Status())
	}

	var result Response
	err = json.Unmarshal(resp.Body(), &result)
	if err != nil {
		return Response{}, err
	}
	return result, nil
}
_____________________________________________________________
-----model.go----
package core_customer

type Response struct {
	ID             string `json:"id"`
	PartyType      string `json:"partyType"`
	UsaaNumber     string `json:"usaaNumber"`
	UsaaNumberType string `json:"usaaNumberType"`
}
_________________________________________________________________________________
-----hercules_api_test.go-----
package hercules

import (
	"errors"
	"net/http"
	"testing"

	"github.com/jarcoal/httpmock"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"

	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
)

func TestSendNotification(t *testing.T) {
	herculesRequestBody := Request{
		ClientSystemType:      "mockClientSystemType",
		ComposerParty:         PartyObj{},
		SubjectParty:          PartyObj{},
		DeliveryRequests:      nil,
		GenerationInformation: GenerationInformation{},
		TrackingInformation:   TrackingInformation{},
	}

	// Stub the GetIDClaim function
	stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
		return "mockIDClaim", nil
	})
	defer stubs.Reset()

	// Stub the GetAPIKey function
	stubs.Stub(&GetAPIKey, func() string {
		return "mockAPIKey"
	})
	defer stubs.Reset()

	// Stub the GetHerculesAPIHost function
	stubs.Stub(&GetBankAPIHost, func() string {
		return "http://mock-hercules-api-host"
	})
	defer stubs.Reset()

	httpmock.ActivateNonDefault(restyClient.Client.GetClient())
	defer httpmock.DeactivateAndReset()

	// Test case: Hercules API returns a successful response
	httpmock.RegisterResponder("POST", "http://mock-hercules-api-host/v1/bank/member-servicing/messaging/notification/delivery-orders",
		httpmock.NewStringResponder(http.StatusCreated, `{"id": "MockId"}`))

	herculesResponse, err := SendNotification(herculesRequestBody)
	assert.NoError(t, err)
	assert.Equal(t, Response{ID: "MockId"}, herculesResponse)

	// Test case: Hercules API returns an error response
	httpmock.RegisterResponder("POST", "http://mock-hercules-api-host/v1/bank/member-servicing/messaging/notification/delivery-orders",
		httpmock.NewStringResponder(http.StatusInternalServerError, `Internal Server Error`))

	_, err = SendNotification(herculesRequestBody)
	assert.Error(t, err)

	// Test case: GetIDClaim returns an error
	stubs.Stub(&GetIDClaim, func() (string, error) {
		return "", errors.New("failed to get ID claim")
	})
	defer stubs.Reset()

	_, err = SendNotification(herculesRequestBody)
	assert.Error(t, err)
}
___________________________________________________
------hercules_api.go----------
package hercules

import (
	"encoding/json"
	"errors"
	"net/http"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/service_account"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
)

var (
	GetIDClaim     = service_account.GetIDClaim
	GetAPIKey      = environment_util.GetAPIKey
	GetBankAPIHost = environment_util.GetBankAPIHost
)

func SendNotification(herculesRequestBody Request) (Response, error) {

	idClaim, err := GetIDClaim()
	if err != nil {
		return Response{}, err
	}

	resp, err := restyClient.Client.R().
		SetHeader(constant.HeaderAccept, constant.ContentTypeJSON).
		SetHeader(constant.HeaderIDClaim, idClaim).
		SetHeader(constant.HeaderAPIKey, GetAPIKey()).
		SetBody(herculesRequestBody).
		Post(GetBankAPIHost() + "/v1/bank/member-servicing/messaging/notification/delivery-orders")
	if err != nil {
		return Response{}, err
	}

	if resp.StatusCode() != http.StatusCreated {
		return Response{}, errors.New("Hercules API failed with status code: " + resp.Status())
	}

	var result Response
	err = json.Unmarshal(resp.Body(), &result)
	if err != nil {
		return Response{}, err
	}
	return result, nil
}

_________________________________________________________
------model.go-------
package hercules

type Request struct {
	ClientSystemType      string                `json:"clientSystemType" validate:"required"`
	ComposerParty         PartyObj              `json:"composerParty"    validate:"required"`
	SubjectParty          PartyObj              `json:"subjectParty"     validate:"required"`
	DeliveryRequests      []DeliveryRequestObj  `json:"deliveryRequests" validate:"required"`
	GenerationInformation GenerationInformation `json:"generationInformation" validate:"required"`
	TrackingInformation   TrackingInformation   `json:"trackingInformation" validate:"required"`
}

type DeliveryRequestObj struct {
	RecipientParty PartyObj `json:"recipientParty"   validate:"required"`
	RecipientType  string   `json:"recipientType"    validate:"required"`
}

type PartyObj struct {
	ID   string `json:"id"   validate:"required"`
	Type string `json:"type" validate:"required"`
}

type GenerationInformation struct {
	AssemblyVariables []SimpleVariable   `json:"assemblyVariables" validate:"required"`
	Communications    []CommunicationObj `json:"communications" validate:"required"`
}

type CommunicationObj struct {
	GenerationType string          `json:"generationType"   validate:"required"`
	Name           string          `json:"name" validate:"required"`
	Variables      []VariableGroup `json:"variables"`
}

type SimpleVariable struct {
	Name               string `json:"name"   validate:"required"`
	TokenizationStatus string `json:"tokenizationStatus" validate:"required"`
	TokenizationType   string `json:"tokenizationType" validate:"required"`
	Value              string `json:"value" validate:"required"`
}
type VariableGroup struct {
	Name      string           `json:"name"`
	Variables []SimpleVariable `json:"variables" validate:"required"`
}

type TrackingInformation struct {
	RequestID           string `json:"requestId"   validate:"required"`
	SubsystemIdentifier string `json:"subsystemIdentifier" validate:"required"`
}

type Response struct {
	ID string `json:"id"`
}
_______________________________________________________
--------model.go-------
package pushdevice

import "time"

// PushResponse represents a device eligible for push notifications.
type PushResponse struct {
	DeviceID             string    `json:"deviceId"`
	PartyID              string    `json:"partyId"`
	PartyType            string    `json:"partyType"`
	ApplicationNameCd    string    `json:"applicationNameCd"`
	InternalDeviceID     string    `json:"internalDeviceId"`
	ContactPointTypeCode string    `json:"contactPointTypeCode"`
	RegistrationTS       time.Time `json:"registrationTS"`
	LastTokenUpdateTS    time.Time `json:"lastTokenUpdateTS"`
	VendorNameCd         string    `json:"vendorNameCd"`
	ApplicationVersion   string    `json:"applicationVersion"`
	DeviceOSVersion      string    `json:"deviceOSVersion"`
	StatusCode           string    `json:"statusCode"`
	PushAllowed          bool      `json:"pushAllowed"`
	Nickname             string    `json:"nickname"`
	PushServiceToken     string    `json:"pushServiceToken"`
	DeviceNumber         int       `json:"deviceNumber"`
}
_____________________________________
------push-api_test.go------
package pushdevice

import (
	"net/http"
	"testing"

	"github.com/jarcoal/httpmock"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"

	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
)

func TestGetPushDeviceList(t *testing.T) {
	// Test case: successful response with push devices
	t.Run("successful response with multiple devices", func(t *testing.T) {
		// Setup stubs for dependencies
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "mock-id-claim", nil
		})
		defer stubs.Reset()

		stubs.Stub(&GetAPIKey, func() string {
			return "mockAPIKey"
		})

		stubs.Stub(&GetEnterpriseAPIHost, func() string {
			return "https://enterprise-api.usaa.com"
		})

		// Setup HTTP mock
		httpmock.ActivateNonDefault(restyClient.Client.GetClient())
		defer httpmock.DeactivateAndReset()

		testPartyGUID := "59811634-92da-47ab-835b-9d2985a5491d"
		expectedURL := "https://enterprise-api.usaa.com/v1/enterprise/member-communication/push-device-management/individuals/" + testPartyGUID + "/devices"

		httpmock.RegisterResponder("GET", expectedURL,
			httpmock.NewStringResponder(http.StatusOK, `[
				{
					"deviceId": "55345484~|USAA~|5c7104042d0d8b34~|androidApp_test",
					"partyId": "55345484",
					"partyType": "USAA",
					"applicationNameCd": "androidApp_test",
					"internalDeviceId": "5c7104042d0d8b34",
					"contactPointTypeCode": "M",
					"registrationTS": "2025-09-11T18:24:24.370000Z",
					"lastTokenUpdateTS": "2025-09-11T18:24:24.370000Z",
					"vendorNameCd": "Google",
					"applicationVersion": "10.83.1",
					"deviceOSVersion": "36",
					"statusCode": "Active",
					"pushAllowed": true,
					"nickName": "GOOGLE PIXEL 8 PRO",
					"pushServiceToken": "c9gId_8VRmeFptyAa3Are3:APA91bHWVERXYwh0Aavvbp1-B589tp_uH3_SUnpqAiAqOyeoTHpeT2xSyeFlloLg6B9M0D_JpHVRCO3iHX_F46QVCV0LoVbP0Mw4Ow4X19eKPOCWWrm3ijs",
					"deviceNumber": 1
				}
			]`))

		// Execute test
		result, err := GetPushDeviceList(testPartyGUID)

		// Assertions
		assert.NoError(t, err)
		assert.NotNil(t, result)
		assert.Len(t, result, 1)

	})

	// Test case: successful response with empty array
	t.Run("successful response with no devices", func(t *testing.T) {
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "mock-id-claim", nil
		})
		defer stubs.Reset()

		stubs.Stub(&GetAPIKey, func() string {
			return "mockAPIKey"
		})

		stubs.Stub(&GetEnterpriseAPIHost, func() string {
			return "https://enterprise-api.usaa.com"
		})

		httpmock.ActivateNonDefault(restyClient.Client.GetClient())
		defer httpmock.DeactivateAndReset()

		testPartyGUID := "empty-devices-guid"
		expectedURL := "https://enterprise-api.usaa.com/v1/enterprise/member-communication/push-device-management/individuals/" + testPartyGUID + "/devices"

		httpmock.RegisterResponder("GET", expectedURL,
			httpmock.NewStringResponder(http.StatusOK, `[]`))

		result, err := GetPushDeviceList(testPartyGUID)

		assert.NoError(t, err)
		assert.Len(t, result, 0)
		assert.NotNil(t, result)
	})

	// Test case: GetIDClaim returns error
	t.Run("GetIDClaim returns error", func(t *testing.T) {
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "", assert.AnError
		})
		defer stubs.Reset()

		result, err := GetPushDeviceList("test-guid")

		assert.Error(t, err)
		assert.Equal(t, assert.AnError, err)
		assert.Len(t, result, 0)
	})

	// Test case: HTTP request fails
	t.Run("HTTP request fails", func(t *testing.T) {
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "mock-id-claim", nil
		})
		defer stubs.Reset()

		stubs.Stub(&GetAPIKey, func() string {
			return "mockAPIKey"
		})

		stubs.Stub(&GetEnterpriseAPIHost, func() string {
			return "https://enterprise-api.usaa.com"
		})

		httpmock.ActivateNonDefault(restyClient.Client.GetClient())
		defer httpmock.DeactivateAndReset()

		testPartyGUID := "network-error-guid"
		expectedURL := "https://enterprise-api.usaa.com/v1/enterprise/member-communication/push-device-management/individuals/" + testPartyGUID + "/devices"

		httpmock.RegisterResponder("GET", expectedURL,
			httpmock.NewErrorResponder(assert.AnError))

		result, err := GetPushDeviceList(testPartyGUID)

		assert.Error(t, err)
		assert.Nil(t, result)
	})

	// Test case: API returns error status
	t.Run("API returns error status", func(t *testing.T) {
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "mock-id-claim", nil
		})
		defer stubs.Reset()

		stubs.Stub(&GetAPIKey, func() string {
			return "mockAPIKey"
		})

		stubs.Stub(&GetEnterpriseAPIHost, func() string {
			return "https://enterprise-api.usaa.com"
		})

		httpmock.ActivateNonDefault(restyClient.Client.GetClient())
		defer httpmock.DeactivateAndReset()

		testPartyGUID := "error-status-guid"
		expectedURL := "https://enterprise-api.usaa.com/v1/enterprise/member-communication/push-device-management/individuals/" + testPartyGUID + "/devices"

		httpmock.RegisterResponder("GET", expectedURL,
			httpmock.NewStringResponder(http.StatusInternalServerError, `{"error": "Internal Server Error"}`))

		result, err := GetPushDeviceList(testPartyGUID)

		assert.Error(t, err)                   // Expecting an error due to non-200 status
		assert.Contains(t, err.Error(), "500") // Valida que el mensaje de error contenga el status code 500
		assert.Len(t, result, 0)
	})

	// Test case: invalid JSON response
	t.Run("invalid JSON response", func(t *testing.T) {
		stubs := gostub.Stub(&GetIDClaim, func() (string, error) {
			return "mock-id-claim", nil
		})
		defer stubs.Reset()

		stubs.Stub(&GetAPIKey, func() string {
			return "mockAPIKey"
		})

		stubs.Stub(&GetEnterpriseAPIHost, func() string {
			return "https://enterprise-api.usaa.com"
		})

		httpmock.ActivateNonDefault(restyClient.Client.GetClient())
		defer httpmock.DeactivateAndReset()

		testPartyGUID := "invalid-json-guid"
		expectedURL := "https://enterprise-api.usaa.com/v1/enterprise/member-communication/push-device-management/individuals/" + testPartyGUID + "/devices"

		httpmock.RegisterResponder("GET", expectedURL,
			httpmock.NewStringResponder(http.StatusOK, `invalid json`))

		result, err := GetPushDeviceList(testPartyGUID)

		assert.Error(t, err) // Expecting an error due to JSON unmarshal failure
		assert.Len(t, result, 0)
	})

}
_______________________________________________________
-----push-api.go-----
// Package pushdevice provides functions for retrieving push device lists for parties.
package pushdevice

import (
	"encoding/json"
	"fmt"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/service_account"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
)

var (
	GetIDClaim           = service_account.GetIDClaim
	GetAPIKey            = environment_util.GetAPIKey
	GetEnterpriseAPIHost = environment_util.GetEnterpriseAPIHost
)

// GetPushDeviceList returns a list of push devices for the given partyGUID.
func GetPushDeviceList(partyGUID string) ([]PushResponse, error) {
	log := logger.GetLogger()

	idClaim, err := GetIDClaim()
	if err != nil {
		return []PushResponse{}, err
	}

	log.Debugf("Getting push device list for partyGUID: %s", partyGUID)

	resp, err := restyClient.Client.R().
		SetHeader(constant.HeaderAccept, constant.ContentTypeJSON).
		SetHeader(constant.HeaderIDClaim, idClaim).
		SetHeader(constant.HeaderAPIKey, GetAPIKey()).
		Get(GetEnterpriseAPIHost() + "/v1/enterprise/member-communication/push-device-management/individuals/" + partyGUID + "/devices")
	if err != nil || resp.StatusCode() != 200 {
		return nil, fmt.Errorf("failed to get push device list with status code: %d, error: %v", resp.StatusCode(), err)
	}

	var result []PushResponse
	err = json.Unmarshal(resp.Body(), &result)
	if err != nil {
		return []PushResponse{}, err
	}
	return result, nil
}
_____________________________________________________________________
-------resty.go------
package resty

import (
	"errors"
	"net"
	"net/http"
	"time"

	"github.com/go-resty/resty/v2"
)

var (
	Client *resty.Client
)

func init() {
	Client = resty.New().
		SetRootCertificate("certs/usaa_cert_chain.cert").
		SetRetryCount(1).
		SetRetryWaitTime(250 * time.Millisecond).
		SetTimeout(4 * time.Second).
		AddRetryCondition(retryCondition)
}

func retryCondition(response *resty.Response, err error) bool {
	if err != nil {
		// Check if the error is a timeout error
		var netErr net.Error
		if errors.As(err, &netErr) && netErr.Timeout() {
			return true
		}
	}
	statusCode := response.StatusCode()
	return statusCode >= http.StatusInternalServerError && statusCode <= 599
}
_________________________________________________________
------secrets_test.go-----
package secrets

import (
	"errors"
	"testing"

	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"
)

func TestGetSecret(t *testing.T) {
	expected := "{\"mock-secret-name\":\"mock-secret-string\"}"
	defer gostub.StubFunc(&getSecretString, expected, nil).Reset()

	secret, err := GetSecret("usaa-esg-mgd-secret-mock-service-account")
	assert.Nil(t, err)
	assert.Equal(t, expected, secret)
}

func TestGetServiceAccountCredentialsErrorFromSecretManager(t *testing.T) {
	defer gostub.StubFunc(&getSecretString, "", errors.New("operation error Secrets Manager: GetSecretValue, https response error StatusCode: 400, RequestID: a23fe12e-06e8-496a-8f8a-0d187da0549f, api error AccessDeniedException: Access to KMS is not allowed")).Reset()

	secret, err := GetSecret("usaa-esg-mgd-secret-mock-service-account")
	assert.Error(t, err)
	assert.Contains(t, err.Error(), "error retrieving secret: operation error Secrets Manager")
	assert.Equal(t, "", secret)
}
_______________________________________________________
-----secrets.go-----
package secrets

import (
	"fmt"

	"github.com/aws/aws-secretsmanager-caching-go/secretcache"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
)

var (
	secretCache, _  = secretcache.New()
	getSecretString = secretCache.GetSecretString
)

func GetSecret(secretName string) (string, error) {
	log := logger.GetLogger()
	secretString, err := getSecretString(secretName)

	if err != nil {
		log.Errorf("Error retrieving secret: %v", err)
		return "", fmt.Errorf("error retrieving secret: %s", err.Error())
	}

	return secretString, nil
}
________________________________________________
-------constants.go----
package service_account

const (
	IDClaimAPIPath = "/authentication/serviceaccount/id-claim"
)
_____________________________
------model.go------
package service_account

type IDClaimResponse struct {
	IDClaim string `json:"id-claim"`
}

type Credentials struct {
	Username string `json:"username"`
	Password string `json:"password"`
}
________________________________________
------service_accounts_test.go-----
package service_account

import (
	"crypto/rand"
	"crypto/rsa"
	"errors"
	"testing"
	"time"

	"github.com/jarcoal/httpmock"
	"github.com/lestrrat-go/jwx/v2/jwa"
	"github.com/lestrrat-go/jwx/v2/jwk"
	"github.com/lestrrat-go/jwx/v2/jwt"
	"github.com/prashantv/gostub"
	"github.com/stretchr/testify/assert"

	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
)

func TestGetTestServiceAccountIDClaim(t *testing.T) {
	expectedIDClaim := "mockIDClaim"
	serviceAccountName := "mock-service-account"

	httpmock.Activate()
	defer httpmock.DeactivateAndReset()

	httpmock.RegisterResponder("GET", "https://rintapi.usaa.com/v1/test-jwt-generator/id-claim?svcAcct="+serviceAccountName,
		httpmock.NewJsonResponderOrPanic(200, IDClaimResponse{IDClaim: expectedIDClaim}))

	idClaim, err := getTestServiceAccountIDClaim(serviceAccountName)
	assert.NoError(t, err)
	assert.NotEmpty(t, idClaim)
}

func TestGetIDClaim(t *testing.T) {
	validIdClaim := createIDClaim(t, 10*time.Minute)

	// Stub the getSecretFunc function
	// stubs := gostub.Stub(&getSecretFunc, func(secretName string) (string, error) {
	// 	return "mockSecretPassword", nil
	// })
	stubs := gostub.StubFunc(&getSecretFunc, "mockSecretPassword", nil)
	defer stubs.Reset()

	httpmock.ActivateNonDefault(restyClient.Client.GetClient())
	defer httpmock.DeactivateAndReset()

	// Test case: Existing valid idClaim
	SetIDClaimVal(validIdClaim)
	idClaim, err := GetIDClaim()
	assert.NoError(t, err)
	assert.Equal(t, string(validIdClaim), idClaim)

	// Test case: API returns an error
	SetIDClaimVal("")
	httpmock.RegisterResponder("GET", IDClaimHost+IDClaimAPIPath,
		httpmock.NewStringResponder(500, `Internal Server Error`))

	idClaim, err = GetIDClaim()
	assert.Error(t, err)
	assert.Equal(t, "", idClaim)

	// Test case: API returns a successful response
	idClaimResponse := IDClaimResponse{
		IDClaim: "mockIDClaim",
	}

	httpmock.RegisterResponder("GET", IDClaimHost+IDClaimAPIPath,
		httpmock.NewJsonResponderOrPanic(200, idClaimResponse))

	idClaim, err = GetIDClaim()
	assert.NoError(t, err)
	assert.Equal(t, "mockIDClaim", idClaim)

	// Test case: Invalid secret
	stubs.StubFunc(&getSecretFunc, "", errors.New("invalid secret"))
	defer stubs.Reset()

	idClaim, err = GetIDClaim()
	assert.Error(t, err)
	assert.Equal(t, "", idClaim)

	// Test case: Invalid API response
	httpmock.RegisterResponder("GET", IDClaimHost+IDClaimAPIPath,
		httpmock.NewStringResponder(200, `invalid response`))

	idClaim, err = GetIDClaim()
	assert.Error(t, err)
	assert.Equal(t, "", idClaim)

	// Test case: local environment
	SetIDClaimVal("")
	idClaimResponse = IDClaimResponse{
		IDClaim: "mockIDClaim",
	}

	httpmock.RegisterResponder("GET", `=~^https://rintapi.usaa.com/v1/test-jwt-generator/id-claim.*`,
		httpmock.NewJsonResponderOrPanic(200, idClaimResponse))

	stubs.Stub(&isLocalDevelopment, func() bool {
		return true
	})
	defer stubs.Reset()

	idClaim, err = GetIDClaim()
	assert.NoError(t, err)
	assert.Equal(t, "mockIDClaim", idClaim)
}

func TestGetIDClaim_SecretError(t *testing.T) {
	stubs := gostub.StubFunc(&getSecretFunc, "", errors.New("mock secret error"))

	defer stubs.Reset()

	idClaim, err := GetIDClaim()
	assert.Error(t, err)
	assert.Equal(t, "", idClaim)
}

func TestGetIDClaim_APIError(t *testing.T) {

	stubs := gostub.StubFunc(&getSecretFunc, "mockSecretPassword", nil)
	defer stubs.Reset()

	httpmock.Activate()
	defer httpmock.DeactivateAndReset()

	httpmock.RegisterResponder("GET", IDClaimHost+IDClaimAPIPath,
		httpmock.NewStringResponder(500, `Internal Server Error`))

	idClaim, err := GetIDClaim()
	assert.Error(t, err)
	assert.Equal(t, "", idClaim)
}

func TestIsValidIDClaim(t *testing.T) {

	validTokenStr := createIDClaim(t, 10*time.Minute)

	expiredTokenStr := createIDClaim(t, -10*time.Minute)

	tests := []struct {
		name     string
		idClaim  string
		expected bool
	}{
		{"Empty ID Claim", "", false},
		{"Invalid JWT Format", "invalidJWT", false},
		{"Expired Token", string(expiredTokenStr), false},
		{"Valid Token", string(validTokenStr), true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			result := isValidIDClaim(tt.idClaim)
			assert.Equal(t, tt.expected, result)
		})
	}
}

func generateRsaKey(t *testing.T, kid string) jwk.Key {
	raw, err := rsa.GenerateKey(rand.Reader, 2048)
	assert.NoError(t, err, "could not generate RSA key")

	key, err := jwk.FromRaw(raw)
	assert.NoError(t, err, "could not generate key interface")

	err = key.Set(jwk.KeyIDKey, kid)
	assert.NoError(t, err, "could not set kid")

	return key
}

func createIDClaim(t *testing.T, expiresIn time.Duration) string {
	token := jwt.New()
	err := token.Set(jwt.ExpirationKey, time.Now().Add(expiresIn).Unix())
	if err != nil {
		t.Errorf("Error while signing the token: %s", err)
	}
	tokenSigned, err := jwt.Sign(token, jwt.WithKey(jwa.RS512, generateRsaKey(t, "kid")))
	if err != nil {
		t.Errorf("Error while signing the token: %s", err)
	}
	return string(tokenSigned)
}
________________________________________________________
------service_accounts.go------
package service_account

import (
	"fmt"
	"sync"
	"time"

	"github.com/go-resty/resty/v2"
	"github.com/lestrrat-go/jwx/v2/jwt"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
	restyClient "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/resty"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/service/secrets"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/logger"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/response_util"
)

var (
	idClaim                  string //idClaim is critical resource and should be accessed through GetIDClaimVal & SetIDClaimVal method only
	mu                       sync.RWMutex
	IDClaimHost              = environment_util.GetInternalAPIHost()
	serviceAccountSecretName = environment_util.GetServiceAccountSecretName()
	serviceAccountName       = environment_util.GetServiceAccountName()
	isLocalDevelopment       = environment_util.IsLocalDevelopment
	getSecretFunc            = secrets.GetSecret
)

func GetIDClaim() (string, error) {
	if idClaimVal := GetIDClaimVal(); isValidIDClaim(idClaimVal) {
		return idClaimVal, nil
	}

	if isLocalDevelopment() {
		return getTestServiceAccountIDClaim(serviceAccountName)
	}

	serviceAccountSecretPassword, err := getSecretFunc(serviceAccountSecretName)

	if err != nil {
		return "", fmt.Errorf("error while receiving the credential from secretmanager: %s", err.Error())
	}

	var idClaimResponse IDClaimResponse
	apiResponse, err := callIDClaimAPI(serviceAccountName, serviceAccountSecretPassword, &idClaimResponse)
	if err != nil {
		return "", fmt.Errorf("error while making downstream api call to get id-claim for service account: %s", err.Error())
	}
	if apiResponse.StatusCode() >= 300 || apiResponse.StatusCode() < 200 {
		return "", fmt.Errorf("error from service account id-claim authentication api: Returned: %x , %s", apiResponse.StatusCode(), response_util.ToStr(apiResponse.Body()))
	}

	SetIDClaimVal(idClaimResponse.IDClaim)

	return idClaim, nil
}

func isValidIDClaim(idClaim string) bool {
	log := logger.GetLogger()
	if idClaim == "" {
		return false
	}

	token, err := jwt.ParseInsecure([]byte(idClaim))
	if err != nil || token == nil {
		log.Errorf("The service account id-claim from cache has invalid jwt format: %v", err)
		return false
	}

	// Invalidate the id-claim 5 minutes before it actually expires
	if token.Expiration().Before(time.Now().UTC().Add(5 * time.Minute)) {
		log.Error("The service account id-claim from cache has expired")
		return false
	}

	return true
}

func callIDClaimAPI(userName string, password string, result any) (*resty.Response, error) {
	return restyClient.Client.R().
		SetBasicAuth(userName, password).
		SetHeader(constant.HeaderAccept, constant.ContentTypeJSON).
		SetResult(result).
		Get(IDClaimHost + IDClaimAPIPath)
}

func getTestServiceAccountIDClaim(serviceAccountName string) (string, error) {

	var idClaimResponse IDClaimResponse

	_, _ = restyClient.Client.R().
		SetHeader(constant.HeaderAccept, constant.ContentTypeJSON).
		SetResult(&idClaimResponse).
		Get("https://rintapi.usaa.com/v1/test-jwt-generator/id-claim?svcAcct=" + serviceAccountName)

	SetIDClaimVal(idClaimResponse.IDClaim)
	return idClaim, nil
}

func GetIDClaimVal() string {
	mu.RLock()
	defer mu.RUnlock()
	return idClaim
}

func SetIDClaimVal(idClaimValue string) {
	mu.Lock()
	defer mu.Unlock()
	idClaim = idClaimValue
}
_______________________________________________
------environment_util_test.go----
package environment_util

import (
	"os"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestGetAWSEnvironment(t *testing.T) {

	expected := "test"
	_ = os.Setenv(awsEnv, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetAWSEnv())
}

func TestGePipleLineEnvironment(t *testing.T) {

	_ = os.Setenv("PIPELINE_ENV", "local")
	defer os.Clearenv()
	assert.Equal(t, "local", GetPipelineEnv())
}

func TestIsLocalDevelopment(t *testing.T) {

	tests := []struct {
		name     string
		env      string
		expected bool
	}{
		{
			name:     "Local environment",
			env:      "local",
			expected: true,
		},
		{
			name:     "Dev environment",
			env:      "dev",
			expected: false,
		},
		{
			name:     "Test environment",
			env:      "test",
			expected: false,
		},
		{
			name:     "Prod environment",
			env:      "prod",
			expected: false,
		},
	}

	for _, test := range tests {
		t.Run(test.name, func(t *testing.T) {

			_ = os.Setenv("PIPELINE_ENV", test.env)
			defer os.Clearenv()

			assert.Equal(t, test.expected, IsLocalDevelopment())
		})
	}
}

func TestGetAPIKey(t *testing.T) {

	expected := "121213"
	_ = os.Setenv(apiKey, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetAPIKey())
}

func TestGetServiceAccountSecretName(t *testing.T) {

	expected := "usaa-esg-mgd-secret-mock-service-account"
	_ = os.Setenv(serviceAccountSecretName, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetServiceAccountSecretName())
}

func TestGetServiceAccountName(t *testing.T) {

	expected := "mock-service-account"
	_ = os.Setenv(serviceAccountName, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetServiceAccountName())
}
func TestGetBankAPIHost(t *testing.T) {
	expected := "https://rintapi-bank.usaa.com"
	_ = os.Setenv(bankAPIHost, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetBankAPIHost())
}

func TestGetInternalAPIHost(t *testing.T) {
	expected := "https://rintapi.usaa.com"
	_ = os.Setenv(internalAPIHost, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetInternalAPIHost())
}

func TestGetDataAPIHost(t *testing.T) {
	expected := "https://rintapi-data.usaa.com"
	_ = os.Setenv("DATA_API_HOST", expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetDataAPIHost())
}

func TestGetDynamodbTableName(t *testing.T) {
	expected := "109851-clnotif-BK_CL_LOAN_APPL_EVENT-dynamo"
	_ = os.Setenv(dynamodbTableName, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetDynamodbTableName())
}

func TestGetLogLevel(t *testing.T) {
	expected := "debug"
	_ = os.Setenv(logLevel, expected)
	defer os.Clearenv()

	assert.Equal(t, expected, GetLogLevel())
}
________________________________________________________
-------environment_util.go----------
package environment_util

import (
	"os"
)

const (
	awsEnv                   = "AWS_ENV"
	pipelineEnv              = "PIPELINE_ENV"
	logLevel                 = "LOG_LEVEL"
	serviceAccountSecretName = "SERVICE_ACCOUNT_SECRET_NAME"
	serviceAccountName       = "SERVICE_ACCOUNT_NAME"
	bankAPIHost              = "BANK_API_HOST"
	dataAPIHost              = "DATA_API_HOST"
	internalAPIHost          = "INTERNAL_API_HOST"
	enterpriseAPIHost        = "ENTERPRISE_API_HOST"
	smartLinkHost            = "SMARTLINK_HOST"
	apiKey                   = "API_KEY"
	dynamodbTableName        = "DYNAMODB_TABLE_NAME"
)

func GetAWSEnv() string {
	return getEnvironmentValue(awsEnv)
}

func GetPipelineEnv() string {
	return getEnvironmentValue(pipelineEnv)
}

func IsLocalDevelopment() bool {
	return GetPipelineEnv() == "local"
}

func GetAPIKey() string {
	return getEnvironmentValue(apiKey)
}

func GetServiceAccountSecretName() string {
	return getEnvironmentValue(serviceAccountSecretName)
}

func GetServiceAccountName() string {
	return getEnvironmentValue(serviceAccountName)
}

func GetBankAPIHost() string {
	return getEnvironmentValue(bankAPIHost)
}

func GetInternalAPIHost() string {
	return getEnvironmentValue(internalAPIHost)
}

func GetDataAPIHost() string {
	return getEnvironmentValue(dataAPIHost)
}

func GetSmartLinkHost() string {
	return getEnvironmentValue(smartLinkHost)
}

func GetLogLevel() string {
	return getEnvironmentValue(logLevel)
}

func GetDynamodbTableName() string {
	return getEnvironmentValue(dynamodbTableName)
}

func getEnvironmentValue(environmentName string) string {
	return os.Getenv(environmentName)
}

// GetEnterpriseAPIHost returns the enterprise API host.
func GetEnterpriseAPIHost() string {
	return getEnvironmentValue(enterpriseAPIHost)
}
____________________________________________
------logger_test.go-----
/*
 * Purpose: Unit test for logger.go to validate that SetFormatter is called and sets the correct formatter type and field mapping.
 * Parameters: None (test function uses the testing package and inspects logrus global state).
 * Returns: None (asserts that the formatter is set to logrus.JSONFormatter and field mapping is as expected).
 * Exceptions or errors: Fails the test if the formatter is not set as expected.
 * Generated by Copilot, copilot-instructions.md @ tag version 3.0.1.
 */
package logger

import (
	"testing"

	"github.com/sirupsen/logrus"
	"github.com/stretchr/testify/assert"
)

func TestSetFormatter_ConfiguresJSONFormatter(t *testing.T) {
	formatter := logrus.StandardLogger().Formatter
	jsonFormatter, ok := formatter.(*logrus.JSONFormatter)
	assert.True(t, ok, "Formatter should be of type *logrus.JSONFormatter")

	// Validate custom field mapping
	assert.Equal(t, "@timestamp", jsonFormatter.FieldMap[logrus.FieldKeyTime])
	assert.Equal(t, "message", jsonFormatter.FieldMap[logrus.FieldKeyMsg])
	assert.Equal(t, "file.name", jsonFormatter.FieldMap[logrus.FieldKeyFile])
	assert.Equal(t, "2006-01-02T15:04:05.000Z", jsonFormatter.TimestampFormat)
	assert.NotNil(t, jsonFormatter.CallerPrettyfier, "CallerPrettyfier should not be nil")

}
__________________________________________________
------logger.go-----
package logger

import (
	"path"
	"runtime"
	"strconv"
	"strings"

	"github.com/sirupsen/logrus"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/environment_util"
)

// Exported global variable
var log *logrus.Entry

func init() {
	logLevel := environment_util.GetLogLevel()

	level, err := logrus.ParseLevel(logLevel)
	if err != nil {
		level = logrus.InfoLevel
		logrus.Warnf("Invalid log level '%s', setting log level to INFO", logLevel)
	} else {
		logrus.Infof("Log level set to %s", level)
	}

	logrus.SetFormatter(&logrus.JSONFormatter{
		FieldMap: logrus.FieldMap{
			logrus.FieldKeyTime: "@timestamp", // Custom field name for timestamp
			logrus.FieldKeyMsg:  "message",    // Custom field name for log message
			logrus.FieldKeyFile: "file.name",  // Do not use "file" as it causes issues when forwarding to Elastic. Set to "file.name" to match the existing Kibana field.
		},
		TimestampFormat: "2006-01-02T15:04:05.000Z", // timestamp format
		CallerPrettyfier: func(f *runtime.Frame) (string, string) {
			//e.g "func": "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/validator_util.HasValidDateFormat"
			s := strings.Split(f.Function, ".")
			funcname := s[len(s)-1]

			//e.g "file": "prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/util/validator_util/validataor.go:19"
			filename := path.Base(f.File) + ":" + strconv.Itoa(f.Line)
			return "", filename + "." + funcname
		},
	})
	logrus.SetLevel(level)
	logrus.SetReportCaller(true)

	// Initialize the exported global variable
	log = logrus.WithFields(logrus.Fields{})
}

func GetLogger() *logrus.Entry {
	return log
}

func SetLogger(newlog *logrus.Entry) {
	log = newlog
}
_________________________________________________________
-------http_response_util_test.go--------
package response_util

import (
	"net/http"
	"testing"

	"github.com/stretchr/testify/assert"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
)

func TestBuildError400(t *testing.T) {

	response, err := BuildError400()
	assert.NoError(t, err)
	assert.Equal(t, http.StatusBadRequest, response.StatusCode)
	assert.Equal(t, `{"code":"400","message":"Bad Request"}`, response.Body)
}

func TestBuildError404(t *testing.T) {

	response, err := BuildError404()
	assert.NoError(t, err)
	assert.Equal(t, http.StatusNotFound, response.StatusCode)
	assert.Equal(t, `{"code":"404","message":"Not Found"}`, response.Body)
}

func TestBuildError204(t *testing.T) {

	response, err := BuildResponse204()
	assert.NoError(t, err)
	assert.Equal(t, http.StatusNoContent, response.StatusCode)
	assert.Equal(t, "", response.Body)
}

func TestBuildError500(t *testing.T) {

	response, err := BuildError500()
	assert.NoError(t, err)
	assert.Equal(t, http.StatusInternalServerError, response.StatusCode)
	assert.Equal(t, `{"code":"500","message":"Internal Server Error"}`, response.Body)
}

func TestBuildErrorResponse(t *testing.T) {
	response, err := BuildErrorResponse(http.StatusForbidden, "Custom message")
	assert.NoError(t, err)
	assert.Equal(t, http.StatusForbidden, response.StatusCode)
	assert.Equal(t, `{"code":"403","message":"Custom message"}`, response.Body)
}

func TestBuildResponseWithHeaders(t *testing.T) {

	headers := map[string]string{"Content-Type": "application/json"}
	response, err := BuildResponseWithHeaders(http.StatusOK, []byte(`{"message": "OK"}`), headers)
	assert.NoError(t, err)
	assert.Equal(t, http.StatusOK, response.StatusCode)
	assert.Equal(t, headers, response.Headers)
	assert.Equal(t, `{"message": "OK"}`, response.Body)
}

func TestBuildResponse(t *testing.T) {

	response, err := BuildResponse(http.StatusOK, []byte(`{"message": "OK"}`))
	assert.NoError(t, err)
	assert.Equal(t, http.StatusOK, response.StatusCode)
	assert.Equal(t, constant.ContentTypeJSON, response.Headers[constant.HeaderContentType])
	assert.Equal(t, `{"message": "OK"}`, response.Body)
}

func TestToStr(t *testing.T) {

	str := ToStr([]byte("Hello\nWorld\r\n!!!"))
	assert.Equal(t, "Hello World !!!", str)
}
___________________________________________________________
------http_response_util.go------
package response_util

import (
	"encoding/json"
	"net/http"
	"regexp"
	"strconv"

	"github.com/aws/aws-lambda-go/events"

	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
)

const (
	BadRequest          = "Bad Request"
	Unauthorized        = "Unauthorized"
	NotFound            = "Not Found"
	Forbidden           = "Forbidden"
	InternalServerError = "Internal Server Error"
)

type ErrorResponse struct {
	Code    string `json:"code"`
	Message string `json:"message"`
}

func BuildError400() (events.APIGatewayProxyResponse, error) {
	return BuildErrorResponse(http.StatusBadRequest, BadRequest)
}

func BuildError401() (events.APIGatewayProxyResponse, error) {
	return BuildErrorResponse(http.StatusUnauthorized, Unauthorized)
}

func BuildError403() (events.APIGatewayProxyResponse, error) {
	return BuildErrorResponse(http.StatusForbidden, Forbidden)
}

func BuildError500() (events.APIGatewayProxyResponse, error) {
	return BuildErrorResponse(http.StatusInternalServerError, InternalServerError)
}

func BuildErrorResponse(httpStatus int, messageBody string) (events.APIGatewayProxyResponse, error) {
	errorResponse := ErrorResponse{Code: strconv.Itoa(httpStatus), Message: messageBody}
	errorResponseBytes, _ := json.Marshal(errorResponse)

	return BuildResponse(httpStatus, errorResponseBytes)
}

func BuildResponse(httpStatus int, messageBytes []byte) (events.APIGatewayProxyResponse, error) {

	headers := map[string]string{constant.HeaderContentType: constant.ContentTypeJSON}
	return events.APIGatewayProxyResponse{
		StatusCode: httpStatus,
		Body:       string(messageBytes),
		Headers:    headers,
	}, nil
}

func BuildResponse204() (events.APIGatewayProxyResponse, error) {

	headers := map[string]string{constant.HeaderContentType: constant.ContentTypeJSON}

	return events.APIGatewayProxyResponse{
		StatusCode: http.StatusNoContent,
		Headers:    headers,
	}, nil
}

func BuildError404() (events.APIGatewayProxyResponse, error) {
	return BuildErrorResponse(http.StatusNotFound, NotFound)
}

func BuildResponseWithHeaders(httpStatus int, messageBytes []byte, headers map[string]string) (events.APIGatewayProxyResponse, error) {

	return events.APIGatewayProxyResponse{
		StatusCode: httpStatus,
		Body:       string(messageBytes),
		Headers:    headers,
	}, nil
}

func ToStr(res []byte) string {
	input := string(res)
	re := regexp.MustCompile(`\r?\n`)
	input = re.ReplaceAllString(input, " ")
	return input
}
-__________________________________________________________
-------validator.go-----
package validator_util

import (
	"regexp"
	"time"

	"github.com/go-playground/validator/v10"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/constant"
)

func HasValidDateFormat(fl validator.FieldLevel) bool {
	value := fl.Field().String()
	_, err := time.Parse(constant.RFC3339Milli, value)
	return err == nil
}

func ValidateWithRegex(fl validator.FieldLevel) bool {
	value := fl.Field().String()
	regexPattern := fl.Param()

	regex := regexp.MustCompile(regexPattern)
	return regex.MatchString(value)
}
_______________________________________________


