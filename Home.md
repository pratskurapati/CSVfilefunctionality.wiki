----dev_env.tfvars-----

# For variable declarations & descriptions, see variables.tf
vpc_id    = "vpc-0f17056961b2d650b"
rbac_file = "rbac_dev.yml"

service_account_name = "BKCLMBRNOTIFDA"

bank_api_host       = "https://rintapi-bank.usaa.com"
data_api_host       = "https://rintapi-data.usaa.com"
internal_api_host   = "https://rintapi.usaa.com"
enterprise_api_host = "https://rintapi-ent.usaa.com"
smart_link_host     = "https://rl.usaa.us"
pilot_api_host      = "https://rintapi-inf.usaa.com"

api_key = "1750219a-f40c-436c-928d-acd972a71516"

log_level = "DEBUG"

pilot_name = "CL_MEMBER_NOTIFICATIONS_PILOT"

#### SRE metrics ####
application-activity-events_availability_slo_id = "a4c7082360eb474cbb4d3027f447fc74"
application-activity-events_latency_slo_id      = "3a750d1f86b54841ac0f5ce0eba65c07"

_________________________________________________________
--------local_env.tfvars

# For variable declarations & descriptions, see variables.tf
vpc_id    = "vpc-0f17056961b2d650b"
rbac_file = "rbac_dev.yml"

service_account_name = "BKCLMBRNOTIFDA"

bank_api_host       = "https://rintapi-bank.usaa.com"
data_api_host       = "https://rintapi-data.usaa.com"
internal_api_host   = "https://rintapi.usaa.com"
enterprise_api_host = "https://rintapi-ent.usaa.com"
smart_link_host     = "https://rl.usaa.us"
pilot_api_host      = "https://rintapi-inf.usaa.com"

api_key             = "1750219a-f40c-436c-928d-acd972a71516"

log_level = "DEBUG"

pilot_name = "CL_MEMBER_NOTIFICATIONS_PILOT"

#### SRE metrics ####
application-activity-events_availability_slo_id = "a4c7082360eb474cbb4d3027f447fc74"
application-activity-events_latency_slo_id      = "3a750d1f86b54841ac0f5ce0eba65c07"

######################################################################################################
#                                          LOCAL DEVELOPMENT ONLY
# DO NOT copy these to Test or Prod .tfvars
######################################################################################################

# The lambda zip files from this path will be used to create the lambda resources during local terraform apply
# Use any pre-existing path from the pipeline build under the publish:goreleaser:go job
artifactory_snapshot_path = "usaa/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/1.0.0-deat-2132-17bb2b5b"

# This is the resource postfix for local development, uncomment before terraform apply
# ci_commit_ref_name = <eagle_id>
pipeline_env = "local"
ci_job_id    = "local"

sf_max_iteration_limit = 2

#useful commands
#export ACCOUNT_NAME=AWS_BANK_RETAILBANKING0002_Dev
#terraform login repo.usaa.com
######################################################################################################
#                                          END LOCAL DEVELOPMENT ONLY
######################################################################################################
__________________________________________
-------prod_env.tfvars
________________________
------test_env.tfvars-----
# For variable declarations & descriptions, see variables.tf
vpc_id    = "vpc-0df738a473f153aea"
rbac_file = "rbac_test.yml"

service_account_name = "BKCLMBRNOTIFTA"

bank_api_host       = "https://rintapi-bank.usaa.com"
data_api_host       = "https://rintapi-data.usaa.com"
internal_api_host   = "https://rintapi.usaa.com"
enterprise_api_host = "https://rintapi-ent.usaa.com"
smart_link_host     = "https://rl.usaa.us" 
pilot_api_host      = "https://rintapi-inf.usaa.com"

api_key = "1750219a-f40c-436c-928d-acd972a71516"

log_level = "INFO"

pilot_name = "CL_MEMBER_NOTIFICATIONS_PILOT"

#### SRE metrics ####
application-activity-events_availability_slo_id = "a4c7082360eb474cbb4d3027f447fc74"
application-activity-events_latency_slo_id      = "3a750d1f86b54841ac0f5ce0eba65c07"
_____________________________________________________________
-----sf_notifications_orchestrator.asl.json-----

{
  "Comment": "This step function orchestrates the workflow of sending notifications with pagination.",
  "QueryLanguage": "JSONata",
  "StartAt": "Set iterationCount as zero",
  "States": {
    "Set iterationCount as zero": {
      "Comment": "Initialize the iterationCount variable. This value tracks how many times the step function has looped. The total number of events processed equals \"the maximum iteration count multiplied by the page size set in the Get Eligible Events state.\"",
      "Type": "Pass",
      "Assign": {
        "notificationCategories": "{% $states.context.Execution.Input.categories %}",
        "iterationCount": 0,
        "currentCategoryIndex": 0
      },
      "Next": "Check Max Iteration Limit"
    },
    "Check Max Iteration Limit": {
      "Comment": "Check if the iteration count has reached the maximum limit. This is not a normal scenario, but it is added as a safeguard to prevent infinite loops.",
      "Type": "Choice",
      "Choices": [
        {
          "Condition": "{% $iterationCount >= ${MaxIterationLimit} %}",
          "Next": "Done",
          "Comment": "check max iteration count reached"
        },
        {
          "Comment": "Check for more pages",
          "Next": "Get Eligible Events For Notifications",
          "Condition": "{% $lastEvaluatedKey != null and $boolean($lastEvaluatedKey) %}"
        },
        {
          "Next": "Next Category",
          "Condition": "{% $currentCategoryIndex < $count($notificationCategories) %}",
          "Comment": "check for more categories"
        }
      ],
      "Default": "Done"
    },
    "Get Eligible Events For Notifications": {
      "Type": "Task",
      "Resource": "${FetchEventsLambda}",
      "Arguments": {
        "pageSize": ${DynamoDbQueryPageSize},
        "notificationCategory": "{% $notificationCategories[$currentCategoryIndex - 1] %}",
        "exclusiveStartKey": "{% $boolean($lastEvaluatedKey) ? $lastEvaluatedKey: null %}"
      },
      "Next": "Process Events For Notifications",
      "Output": {
        "events": "{% $states.result.Events %}"
      },
      "Catch": [
        {
          "ErrorEquals": [
            "States.ALL"
          ],
          "Comment": "ErrorHandlerForGetEligibleEvents",
          "Next": "Fail"
        }
      ],
      "Comment": "\"pageSize\" controls the record count FetchEvents lambda will retrieve from DynamoDB.",
      "Assign": {
        "lastEvaluatedKey": "{% $states.result.lastEvaluatedKey %}"
      }
    },
    "Fail": {
      "Type": "Fail"
    },
    "Process Events For Notifications": {
      "Type": "Map",
      "MaxConcurrency": ${ConcurrencyLimitForMap},
      "ToleratedFailureCount": ${ConcurrencyLimitForMap * 2},
      "Items": "{% $states.input.events %}",
      "ItemProcessor": {
        "StartAt": "Send Notification",
        "States": {
          "Send Notification": {
            "Type": "Task",
            "Resource": "${SendNotificationLambda}",
            "Retry": [
              {
                "ErrorEquals": [
                  "Lambda.ServiceException",
                  "Lambda.AWSLambdaException",
                  "Lambda.SdkClientException",
                  "Lambda.TooManyRequestsException"
                ],
                "IntervalSeconds": 1,
                "BackoffRate": 2,
                "MaxAttempts": 3,
                "JitterStrategy": "FULL"
              }
            ],
            "Catch": [
              {
                "ErrorEquals": [
                  "States.ALL"
                ],
                "Next": "Update Notification Status",
                "Output": {
                  "isSuccess": false
                },
                "Assign": {
                  "notificationCategory": "{% $states.input.notificationCategory %}",
                  "applicationId": "{% $states.input.applicationId %}",
                  "memberGuid": "{% $states.input.memberGuid %}"
                },
                "Comment": "ErrorCatcherForSendNotification"
              }
            ],
            "Next": "Update Notification Status",
            "Output": {
              "isSuccess": true,
              "herculesRequestId": "{% $states.result.herculesRequestId %}",
              "herculesResponseId": "{% $states.result.herculesResponseId %}",
              "notificationTimestamp": "{% $states.result.notificationTimestamp %}"
            },
            "Assign": {
              "notificationCategory": "{% $states.input.notificationCategory %}",
              "applicationId": "{% $states.input.applicationId %}",
              "memberGuid": "{% $states.input.memberGuid %}"
            }
          },
          "Update Notification Status": {
            "Type": "Task",
            "Resource": "${UpdateNotificationStatusLambda}",
            "Arguments": {
              "myStates": "{% $states %}",
              "isSuccess": "{% $states.input.isSuccess %}",
              "herculesRequestId": "{%  $states.input.isSuccess ?$states.input.herculesRequestId: '' %}",
              "herculesResponseId": "{%  $states.input.isSuccess ?$states.input.herculesResponseId: ''%}",
              "notificationTimestamp": "{%  $states.input.isSuccess ?$states.input.notificationTimestamp: ''%}",
              "notificationCategory": "{% $notificationCategory %}",
              "applicationId": "{% $applicationId %}",
              "memberGuid": "{% $memberGuid %}"
            },
            "End": true,
            "Retry": [
              {
                "ErrorEquals": [
                  "Lambda.ServiceException",
                  "Lambda.AWSLambdaException",
                  "Lambda.SdkClientException",
                  "Lambda.TooManyRequestsException"
                ],
                "IntervalSeconds": 1,
                "BackoffRate": 2,
                "MaxAttempts": 3,
                "JitterStrategy": "FULL"
              }
            ]
          }
        },
        "ProcessorConfig": {
          "Mode": "DISTRIBUTED",
          "ExecutionType": "STANDARD"
        }
      },
      "Next": "Increment Iteration Count",
      "Label": "ProcessEventsForNotifications",
      "Catch": [
        {
          "ErrorEquals": [
            "States.ALL"
          ],
          "Next": "Fail"
        }
      ]
    },
    "Increment Iteration Count": {
      "Type": "Pass",
      "Assign": {
        "iterationCount": "{% $iterationCount + 1 %}"
      },
      "Next": "Check Max Iteration Limit"
    },
    "Done": {
      "Type": "Succeed"
    },
    "Next Category": {
      "Type": "Pass",
      "Assign": {
        "currentCategoryIndex": "{% $currentCategoryIndex + 1 %}"
      },
      "Next": "Get Eligible Events For Notifications"
    }
  }
}
_________________________________________________
-----api_authorizer.tf-----

# Provision API Authorizer
module "api_authorizer" {
  source         = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-api-authorizer/aws"
  version        = "7.8.0"
  name           = local.authorizer_name
  create_kms_key = true

  vpc_config = {
    subnet_ids         = length(data.aws_subnets.private.ids) == 0 ? data.aws_subnets.primary.ids : data.aws_subnets.private.ids
    security_group_ids = [data.aws_security_group.usaa_equinix_sg.id]
  }

  use_external_cache = var.use_elasticache
  tags               = local.tags
  log_level          = local.aws_env == "prod" ? "info" : "debug"
}

_______________________________________________
-----api_gateway.tf----
# Provision API  Gateway

locals {
  # Externally deployed API Gateway name
  lambda_authorizer_name = module.api_authorizer.lambda_name
}


module "api_gateway" {
  source                     = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-api-gateway/aws"
  version                    = "10.1.0"
  name                       = local.api_gateway_name
  rest_api_description       = local.api_gateway_name
  stage_name                 = "v1"
  lambda_authorizer_name     = module.api_authorizer.lambda_name
  enable_access_logs         = true
  access_log_format          = file("${path.module}/default-access-log-format.json")
  exec_log_retention_in_days = 14
  execution_logging_level    = "INFO"

  vpc_endpoint_id      = data.aws_vpc_endpoint.api.id
  xray_tracing_enabled = true
  rbac_file            = "${path.module}/../api/${var.rbac_file}"
  body = templatefile("${path.module}/../api/${var.swagger_file_name}", {
    api_name                          = local.api_gateway_name
    application_activity_lambda_uri   = module.application_activity_lambda.data.invoke_arn
    vpce_id                           = data.aws_vpc_endpoint.api.id
    authorizer_uri                    = module.api_authorizer.invoke_arn
    authorizer_role_arn               = module.api_authorizer.invocation_role_arn
    step-function-action              = "arn:aws:apigateway:${var.aws_region}:states:action/StartExecution"
    step-function-describe            = "arn:aws:apigateway:${var.aws_region}:states:action/DescribeExecution"
    notification_orchestrator_sf      = module.notification_orchestrator_sf.state_machine_arn
    notification_orchestrator_sf_exec = replace(module.notification_orchestrator_sf.state_machine_arn, "stateMachine", "execution")
    step-function-creds               = aws_iam_role.api-gtw.arn
    region                            = var.aws_region
  })
  tags = local.tags
  depends_on = [
    module.api_authorizer,
    module.notification_orchestrator_sf,
  ]
}

# Lookup VPC by VPC id
data "aws_vpc_endpoint" "api" {
  vpc_id       = var.vpc_id
  service_name = "com.amazonaws.us-east-1.execute-api"
}


data "aws_iam_policy_document" "subject-api-gateway-policy-document" {
  statement {
    actions   = ["execute-api:Invoke"]
    resources = ["*"]

    principals {
      identifiers = ["*"]
      type        = "AWS"
    }

    condition {
      test     = "StringLike"
      variable = "aws:sourceVpce"
      values   = [data.aws_vpc_endpoint.api.id]
    }
  }
}
__________________________________________
-------dynamo_db.tf-----
################################################################################
#                       ***** ##### DYNAMO DB ##### *****
################################################################################
#Provision DynamoDB Table
module "loan_appl_event_dynamodb" {
  source  = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-dynamodb/aws"
  version = "9.1.0"

  dynamodb_table_name    = local.dynamodb_table_name
  use_appid_table_prefix = false
  hash_key               = "BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"
  hash_key_type          = "S"
  range_key              = "BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"
  range_key_type         = "S"

  billing_mode      = "PAY_PER_REQUEST"
  enable_autoscaler = false
  kms_key_arn       = module.kms_key_data.key_arn

  ttl_enable    = true
  ttl_attribute = "TIME_TO_LIVE_EPOCH_TS"

  // S = String, N = Number, B = Binary
  attributes = [
    {
      name = "BK_CL_LOAN_APPL_EVENT_PRTN_KEY_ID"
      type = "S"
    },
    {
      name = "BK_CL_LOAN_APPL_EVENT_SORT_KEY_ID"
      type = "S"
    },
    {
      name = "NTFY_PEND_IND"
      type = "S"
    },
    {
      name = "GSI_PEND_NTFY_EVENT_SORT_KEY_ID"
      type = "S"
    }
  ]

  global_secondary_index_map = [
    {
      name            = "GSI_PEND_NTFY_EVENT"
      hash_key        = "NTFY_PEND_IND"
      range_key       = "GSI_PEND_NTFY_EVENT_SORT_KEY_ID"
      projection_type = "ALL"
    },
  ]

  ci_job_id                   = var.ci_job_id
  datasensitivityclasscd      = "Internal"
  deletion_protection_enabled = contains(["dev", "test", "prod"], local.env)
  tags                        = local.tags

}
_________________________________________
----lambda_application_activity.tf----
# Provision a Lambda function
locals {
  application_activity_artifactory_zip = "application_activity.zip"
}

module "application_activity_lambda" {
  source        = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-lambda-function/aws"
  version       = "12.4.0"
  lambda_name   = local.application_activity_lambda_name
  runtime       = var.go_runtime
  architectures = ["arm64"]
  handler       = var.go_handler
  memory_size   = "128"

  artifactory_repo = local.artifactory_repo
  artifactory_path = "${local.artifactory_path}/${local.application_activity_artifactory_zip}"

  cmk_key_arn         = module.kms_key_lambda.key_arn
  region              = var.aws_region
  iam_policy_document = data.aws_iam_policy_document.ApplicationActivityLambdaPolicy.json

  vpc_config = {
    subnet_ids         = length(data.aws_subnets.private.ids) == 0 ? data.aws_subnets.primary.ids : data.aws_subnets.private.ids
    security_group_ids = [data.aws_security_group.usaa_equinix_sg.id]
  }

  lambda_environment_variables = [{
    variables = {
      AWS_ENV             = local.aws_env
      LOG_LEVEL           = lower(var.log_level)
      DYNAMODB_TABLE_NAME = local.dynamodb_table_name
    }
  }]
  tags = local.tags
}

# Create Lambda Permissions to allow API to call lambda function
resource "aws_lambda_permission" "allow_application_activity_lambda_execution" {
  statement_id  = "AllowExecutionFromAPIGateway"
  action        = "lambda:InvokeFunction"
  function_name = module.application_activity_lambda.data.arn
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${module.api_gateway.execution_arn}/*/*/*"
}

# Generic LambdaPolicy Document
data "aws_iam_policy_document" "ApplicationActivityLambdaPolicy" {
  statement {
    sid = "1"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ]
    resources = [
      "arn:aws:logs:*:*:*"
    ]
  }

  statement {
    sid = "DynamoAccess"
    actions = [
      "dynamodb:PutItem",
      "dynamodb:UpdateItem",
    ]
    resources = [module.loan_appl_event_dynamodb.outputs[0].arn]
  }

}
___________________________________________________
-------lambda_fetch_events.tf----
# Provision a Lambda function
locals {
  fetch_events_artifactory_zip = "fetch_events.zip"
}

module "fetch_events_lambda" {
  source        = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-lambda-function/aws"
  version       = "12.4.0"
  lambda_name   = local.fetch_events_lambda_name
  runtime       = var.go_runtime
  architectures = ["arm64"]
  handler       = var.go_handler
  memory_size   = "128"

  artifactory_repo = local.artifactory_repo
  artifactory_path = "${local.artifactory_path}/${local.fetch_events_artifactory_zip}"

  cmk_key_arn         = module.kms_key_lambda.key_arn
  region              = var.aws_region
  iam_policy_document = data.aws_iam_policy_document.FetchEventsLambdaPolicy.json

  vpc_config = {
    subnet_ids         = length(data.aws_subnets.private.ids) == 0 ? data.aws_subnets.primary.ids : data.aws_subnets.private.ids
    security_group_ids = [data.aws_security_group.usaa_equinix_sg.id]
  }

  lambda_environment_variables = [{
    variables = {
      AWS_ENV             = local.aws_env
      LOG_LEVEL           = lower(var.log_level)
      DYNAMODB_TABLE_NAME = local.dynamodb_table_name
    }
  }]
  tags = local.tags
}

# Generic LambdaPolicy Document
data "aws_iam_policy_document" "FetchEventsLambdaPolicy" {
  statement {
    sid = "1"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ]
    resources = [
      "arn:aws:logs:*:*:*"
    ]
  }

  statement {
    sid = "DynamoAccess"
    actions = [
      "dynamodb:Query"
    ]
    resources = ["${module.loan_appl_event_dynamodb.outputs[0].arn}/index/*"]
  }

}
______________________________________________
-------lambda_send_notifications.tf-----

# Provision a Lambda function
locals {
  send_notification_artifactory_zip = "send_notification.zip"
}

module "send_notification_lambda" {
  source        = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-lambda-function/aws"
  version       = "12.4.0"
  lambda_name   = local.send_notification_lambda_name
  runtime       = var.go_runtime
  architectures = ["arm64"]
  handler       = var.go_handler
  memory_size   = "128"

  artifactory_repo = local.artifactory_repo
  artifactory_path = "${local.artifactory_path}/${local.send_notification_artifactory_zip}"

  cmk_key_arn         = module.kms_key_lambda.key_arn
  region              = var.aws_region
  iam_policy_document = data.aws_iam_policy_document.SendNotificationLambdaPolicy.json

  vpc_config = {
    subnet_ids         = length(data.aws_subnets.private.ids) == 0 ? data.aws_subnets.primary.ids : data.aws_subnets.private.ids
    security_group_ids = [data.aws_security_group.usaa_equinix_sg.id]
  }

  lambda_environment_variables = [{
    variables = {
      PIPELINE_ENV                = local.env
      AWS_ENV                     = local.aws_env
      LOG_LEVEL                   = lower(var.log_level)
      SERVICE_ACCOUNT_SECRET_NAME = local.resource_secret_name
      SERVICE_ACCOUNT_NAME        = var.service_account_name
      BANK_API_HOST               = var.bank_api_host
      DATA_API_HOST               = var.data_api_host
      INTERNAL_API_HOST           = var.internal_api_host
      SMARTLINK_HOST              = var.smart_link_host
      ENTERPRISE_API_HOST         = var.enterprise_api_host
      API_KEY                     = var.api_key

    }
  }]
  tags = local.tags
}


# Generic LambdaPolicy Document
data "aws_iam_policy_document" "SendNotificationLambdaPolicy" {
  statement {
    sid = "1"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ]
    resources = [
      "arn:aws:logs:*:*:*"
    ]
  }

  statement {
    sid = "SecretKMS"
    actions = [
      "kms:Decrypt",
    ]
    resources = [
      local.secret_manager_key_arn
    ]
  }

  statement {
    sid = "GetSecretManagerSecret"
    actions = [
      "secretsmanager:GetSecretValue",
      "secretsmanager:DescribeSecret"
    ]
    resources = [
      local.secret_manager_arn
    ]
  }

}
_______________________________________
-----lambda_update_notification_status.tf-----
# Provision a Lambda function
locals {
  update_notification_status_artifactory_zip = "update_notification_status.zip"
}

module "update_notification_status_lambda" {
  source        = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-lambda-function/aws"
  version       = "12.3.0"
  lambda_name   = local.update_notification_status_lambda_name
  runtime       = var.go_runtime
  architectures = ["arm64"]
  handler       = var.go_handler
  memory_size   = "128"

  artifactory_repo = local.artifactory_repo
  artifactory_path = "${local.artifactory_path}/${local.update_notification_status_artifactory_zip}"

  cmk_key_arn         = module.kms_key_lambda.key_arn
  region              = var.aws_region
  iam_policy_document = data.aws_iam_policy_document.UpdateNotificationStatusLambdaPolicy.json

  vpc_config = {
    subnet_ids         = length(data.aws_subnets.private.ids) == 0 ? data.aws_subnets.primary.ids : data.aws_subnets.private.ids
    security_group_ids = [data.aws_security_group.usaa_equinix_sg.id]
  }

  lambda_environment_variables = [{
    variables = {
      AWS_ENV             = local.aws_env
      LOG_LEVEL           = lower(var.log_level)
      DYNAMODB_TABLE_NAME = local.dynamodb_table_name
    }
  }]
  tags = local.tags
}

# Generic LambdaPolicy Document
data "aws_iam_policy_document" "UpdateNotificationStatusLambdaPolicy" {
  statement {
    sid = "1"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ]
    resources = [
      "arn:aws:logs:*:*:*"
    ]
  }

  statement {
    sid = "DynamoAccess"
    actions = [
      "dynamodb:UpdateItem",
    ]
    resources = [module.loan_appl_event_dynamodb.outputs[0].arn]
  }
}
____________________________________________________________
------main.tf----
# https://www.terraform.io/docs/providers/aws/index.html
provider "aws" {
  region = var.aws_region
}

locals {
  # Gitlab Environment Context
  env            = var.pipeline_env
  aws_env        = data.usaatags_resource_tags.tags.env
  account_id     = data.aws_caller_identity.current.account_id
  application_id = data.usaatags_resource_tags.tags.application_id

  resource_postfix_by_env = {
    "local" : var.ci_commit_ref_name
    "review" : var.ci_commit_ref_name
    "dev" : ""
    "test" : ""
    "prod" : ""
  }

  resource_prefix = format("%s-%s", var.ci_project_id, var.resource_default_name)

  # Set the resource postfix string with "-", when resource_postfix_by_env is not empty
  resource_postfix = local.resource_postfix_by_env[local.env] != "" ? "-${local.resource_postfix_by_env[local.env]}" : ""

  resource_unique_name = format("%s%s", local.resource_prefix, local.resource_postfix)

  # Authorizer Name. TF module suffix with 'authz'
  authorizer_name = format("%s%s", local.resource_prefix, local.resource_postfix)

  # API Gateway name
  api_gateway_name = format("%s-%s%s", local.resource_prefix, "api-gateway", local.resource_postfix)

  # KMS key names
  kms-lambda-name = format("%s-%s%s", local.resource_prefix, "kms-lambda", local.resource_postfix)
  kms-data-name   = format("%s-%s%s", local.resource_prefix, "kms-data", local.resource_postfix)
  kms-sf-name     = format("%s-%s%s", local.resource_prefix, "kms-sf", local.resource_postfix)

  # Secrets
  resource_secret_name   = "usaa-esg-mgd-secret-${var.service_account_name}"
  secret_manager_arn     = data.aws_secretsmanager_secret.managed_secret.arn
  secret_manager_key_arn = data.aws_kms_key.managed_key.arn

  # DynamoDB TABLE name
  dynamodb_table_name = format("%s-%s%s", local.resource_prefix, var.dynamodb_name, local.resource_postfix)

  # Step Function Name
  notification_sf_name = format("%s-%s%s", local.resource_prefix, "notification", local.resource_postfix)

  # StepFunction policy
  api_iam_role_name   = format("%s-%s%s", local.resource_prefix, "IAMRole", local.resource_postfix)
  api_iam_policy_name = format("%s-%s%s", local.resource_prefix, "IAMPolicy", local.resource_postfix)
  sf_iam_policy_name  = format("%s-%s%s", local.resource_prefix, "sf-custom-policy", local.resource_postfix)

  artifactory_repo = data.usaatags_resource_tags.tags.env == "prod" ? var.artifactory_repo_tag : var.artifactory_repo_snapshots
  artifactory_path = data.usaatags_resource_tags.tags.env == "prod" ? var.artifactory_tagged_path : var.artifactory_snapshot_path

  # Lambda names
  fetch_events_lambda_name               = format("%s-%s%s", local.resource_prefix, "fetch-events", local.resource_postfix)
  application_activity_lambda_name       = format("%s-%s%s", local.resource_prefix, "application-activity", local.resource_postfix)
  send_notification_lambda_name          = format("%s-%s%s", local.resource_prefix, "send-notification", local.resource_postfix)
  update_notification_status_lambda_name = format("%s-%s%s", local.resource_prefix, "update-status", local.resource_postfix)

  tags = data.usaatags_resource_tags.tags.tags
}

# Retrieve USAA project variables
data "usaatags_resource_tags" "tags" {
  module = var.proj_name
}

# Retrieve the equinix sg ID in the VPC
data "aws_security_group" "usaa_equinix_sg" {
  vpc_id = var.vpc_id
  name   = "usaa_equinix_sg"
}

# Retrieve the primary public subnets
data "aws_subnets" "primary" {
  filter {
    name   = "vpc-id"
    values = [var.vpc_id]
  }
  tags = {
    terraform_module = ".network.subnet"
  }
}

# Retrieve the private subnets if they exist
data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [var.vpc_id]
  }
  tags = {
    terraform_module = ".private_nat_proxy"
  }
}
data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

data "aws_secretsmanager_secret" "managed_secret" {
  name = "usaa-esg-mgd-secret-${var.service_account_name}"
}

data "aws_kms_key" "managed_key" {
  key_id = "alias/usaa-esg-mgd-secret-key-${var.service_account_name}"
}
_______________________________
------outputs.tf----
/* WARNING: Please make sure outputs ONLY contain letters, digits and '_' */
output "domain" {
  value = format("%s-%s.execute-api.%s.amazonaws.com", module.api_gateway.rest_api_id, data.aws_vpc_endpoint.api.id, var.aws_region)
}

output "fetch_events_lambda_name" {
  value = local.fetch_events_lambda_name
}

output "application_activity_lambda_name" {
  value = local.application_activity_lambda_name
}

output "send_notification_lambda_name" {
  value = local.send_notification_lambda_name
}

output "api_authorizer_name" {
  value = module.api_authorizer.lambda_name
}

output "dynamodb_table_name" {
  value = module.loan_appl_event_dynamodb.outputs[0].name
}

output "aws_region" {
  value = var.aws_region
}
_________________________________________
----sf_notifications_orchestrator.tf------
module "notification_orchestrator_sf" {
  # Reference source code releases -> https://prodgitlab.usaa.com/grp-ops-cloudauto/terraform-aws-step-functions/-/tags
  source              = "repo.usaa.com/usaa-terraform__usaa/terraform-aws-step-functions/aws"
  version             = "3.0.1"
  name                = local.notification_sf_name
  sfn_type            = "STANDARD"
  sfn_log_level       = local.env == "prod" ? "OFF" : "ALL"
  enable_xray_tracing = local.env == "prod" ? false : true
  lambda_arns = [
    module.fetch_events_lambda.data.arn,
    module.send_notification_lambda.data.arn,
    module.update_notification_status_lambda.data.arn
  ]
  cmk_key_arn = module.kms_key_sfn.key_arn

  # Amazon States Language (ASL) definition for the Step Function - https://states-language.net/
  definition = templatefile("./step_function/sf_notification_orchestrator.asl.json", {
    DynamoDbQueryPageSize          = var.sf_dynamo_db_query_page_size
    MaxIterationLimit              = var.sf_max_iteration_limit
    ConcurrencyLimitForMap         = var.sf_max_concurrency
    FetchEventsLambda              = module.fetch_events_lambda.data.arn
    SendNotificationLambda         = module.send_notification_lambda.data.arn
    UpdateNotificationStatusLambda = module.update_notification_status_lambda.data.arn
  })
}

# Provision api gateway to call Step Function. Create IAM Role and Policy and attach it
resource "aws_iam_role" "api-gtw" {
  name        = local.api_iam_role_name
  path        = format("/delegated/%s/", local.application_id)
  description = "Allow gateway to call Step Function"
  assume_role_policy = jsonencode({
    "Version" : "2012-10-17",
    "Statement" : [
      {
        "Sid" : "",
        "Effect" : "Allow",
        "Principal" : {
          "Service" : ["apigateway.amazonaws.com", "states.amazonaws.com"]
        },
        "Action" : "sts:AssumeRole"
      }
    ]
  })
  permissions_boundary = format("arn:aws:iam::%s:policy/security/DeveloperBoundaryPolicy", local.account_id)
  tags                 = local.tags
}

resource "aws_iam_policy" "api-gtw" {
  name        = local.api_iam_policy_name
  path        = format("/delegated/%s/", local.application_id)
  description = "Allow api to call Step function"
  policy = jsonencode({
    "Version" : "2012-10-17",
    "Statement" : [
      {
        "Sid" : "PassRole",
        "Effect" : "Allow",
        "Action" : [
          "iam:PassRole"
        ],
        "Resource" : "*"
      },
      {
        "Effect" : "Allow",
        "Action" : ["states:StartExecution", "states:CreateStateMachine"],
        "Resource" : [
          module.notification_orchestrator_sf.state_machine_arn,
        ]
      }
    ]
  })

  tags = local.tags
}

# Attach IAM Policy to Role
resource "aws_iam_role_policy_attachment" "api_gtw_role_policy_attach" {
  role       = aws_iam_role.api-gtw.name
  policy_arn = aws_iam_policy.api-gtw.arn
}

#   Provision api gateway to call Step Function Ends

# Update StepFunction Policy to support Distributed invocation
data "aws_iam_policy_document" "custom_sfn_policy_document" {
  statement {
    sid    = "EnableDistributedMapInvocation"
    effect = "Allow"
    actions = [
      "states:StartExecution"
    ]
    resources = [module.notification_orchestrator_sf.state_machine_arn]
  }
}

resource "aws_iam_policy" "custom_sfn_policy" {
  name   = local.sf_iam_policy_name
  path   = "/delegated/${local.application_id}/"
  policy = join("", data.aws_iam_policy_document.custom_sfn_policy_document.*.json)
  tags   = local.tags
}

data "aws_iam_role" "notification_orchestrator_sf_role" {
  #e.g Get role from "arn:aws:iam::525106793777:role/delegated/A5YVT000-09VF-1IAG-1IAG-T000009VFS1I/109851-clnotif-notification"
  name = split("/", module.notification_orchestrator_sf.step_function_role_arn)[3]
}

resource "aws_iam_role_policy_attachment" "usaa_user_attached_sfn" {
  role       = data.aws_iam_role.notification_orchestrator_sf_role.name
  policy_arn = aws_iam_policy.custom_sfn_policy.arn
}
_____________________________________________________
----versions.tf----
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.61.0"
    }
    external = {
      source  = "hashicorp/external"
      version = "2.3.1"
    }
    null = {
      source  = "hashicorp/null"
      version = "3.2.1"
    }
    local = {
      source  = "hashicorp/local"
      version = "2.4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "3.4.3"
    }
    time = {
      source  = "hashicorp/time"
      version = "0.9.0"
    }
    usaaartifactory = {
      source  = "usaa/usaaartifactory"
      version = "1.1.4"
    }
    usaatags = {
      source  = "usaa/usaatags"
      version = "1.0.0"
    }
  }
}
___________________________________
----lambda-server.sh-----
#!/bin/bash

# Prerequisites:
#   - AWS CLI / AWS STS is installed
#     - go/awsstscli
#   - GoLang is installed
#     - go/gosetup

export AWS_REGION=us-east-1
export AWS_ENV=local
export BANK_API_HOST=https://rintapi-bank.usaa.com
export INTERNAL_API_HOST=https://rintapi.usaa.com
export ENTERPRISE_API_HOST=https://rintapi-ent.usaa.com
export LOG_LEVEL=debug
export DYNAMODB_TABLE_NAME=109851-clnotif-BK_CL_LOAN_APPL_EVENT-dynamo


if aws sts get-caller-identity &> /dev/null; then
  echo "AWS CLI is already logged in."
else
  echo "AWS CLI is not logged in. Logging in with AWS_BANK_RETAILBANKING0002_Dev-DevAdmin now..."
  aws_login --arn arn:aws:iam::525106793777:role/security/AWS_BANK_RETAILBANKING0002_Dev-DevAdmin
fi

go run src/cmd/local/lambda_server.go
__________________________________________
------local-build.sh-----
#!/bin/bash
# This script is used to build, list, and upload AWS Lambda functions.
# It includes functions to set up the AWS CLI, configure colors for output,
# initialize variables, parse command-line flags, run goreleaser,
# and upload a Lambda function to AWS.

# Functions:
# - set_aws_cli: Configures the AWS CLI based on the TEST_MODE environment variable.
# - set_colors: Sets up color variables for output messages.
# - initialize_variables: Initializes essential variables for the build process.
# - parse_flags: Parses command-line flags and arguments.
# - run_goreleaser: Runs goreleaser to build the project.
# - upload_lambda: Uploads a new version of a Lambda function to AWS.
# - list_zip_files: Lists all zip files in the dist directory.
# - list_lambdas: Lists all AWS Lambda functions filtered by a substring.
# - show_menu: Displays a menu to select an item from a list.

# Usage:
# ./local_build.sh [-f function_name] [-s] [-k] [-p package_name] [-y] [-h]
#   -f function_name  Specify the function name
#   -s                Enable silent mode
#   -k                Skip goreleaser
#   -p package_name   Specify the package name
#   -y                Auto-approve the deploy
#   -h                Display usage information

# Example:
# ./local_build.sh -f my_lambda_function -s -k -p my_package -y

# Main function:
# - main: Orchestrates the execution of the script by calling the defined functions in sequence.

set_aws_cli() {
  AWS_CLI="aws"
  $AWS_CLI sts get-caller-identity > /dev/null 2>&1
  if aws sts get-caller-identity &> /dev/null; then
    echo "AWS CLI is already logged in."
  else
    echo "AWS CLI is not logged in. Logging in with AWS_BANK_RETAILBANKING0002_Dev-DevAdmin now..."
    aws_login --arn arn:aws:iam::525106793777:role/security/AWS_BANK_RETAILBANKING0002_Dev-DevAdmin
  fi

}

set_colors() {
  RED='\033[0;31m'
  GREEN='\033[0;32m'
  YELLOW='\033[0;33m'
  NC='\033[0m' # No Color
}

initialize_variables() {
  CI_PROJECT_DIR=$PWD
  BUILD_HOME=$CI_PROJECT_DIR/build
  DIST_HOME=$CI_PROJECT_DIR/dist
  PACKAGE_NAME=$(basename $CI_PROJECT_DIR)
}
parse_flags() {
  while getopts f:skp:hy flag; do
    case "${flag}" in
      f) function_name_arg=${OPTARG};;
      s) silent_mode="true";;
      k) skip_goreleaser="true";;
      p) PACKAGE_NAME=${OPTARG};;
      y) auto_approve="true";;
      h) echo "Usage: $0 [-f function_name] [-s] [-k] [-p package_name] [-y] [-h]"
         echo "  -f function_name  Specify the function name"
         echo "  -s                Enable silent mode"
         echo "  -k                Skip goreleaser"
         echo "  -p package_name   Specify the package name"
         echo "  -y                Auto-approve the deploy"
         exit 0;;
      *) echo "Invalid option: -${OPTARG}" >&2; exit 1;;
    esac
  done
}

run_goreleaser() {
  if [ -z "$skip_goreleaser" ]; then
    if [ "$silent_mode" == "true" ]; then
      go tool goreleaser release --snapshot --skip=publish --clean > /dev/null 2>&1
    else
      go tool goreleaser release --snapshot --skip=publish --clean
    fi
    rc=$?
    if [ $rc -ne 0 ]; then
      printf "${RED}❌ goreleaser Failed.\n${NC}"
      exit $rc
    fi
    printf "${GREEN}✅ Goreleaser Package was generated.\n${NC}"
  fi
}

list_zip_files() {
  if [ -d "$DIST_HOME" ]; then
    zip_files=$(ls "$DIST_HOME"/*.zip 2> /dev/null)
    if [ -z "$zip_files" ]; then
      printf "${RED}❌ No zip files found in the dist directory.\n${NC}"
    else
      zip_files_list=()
      for zip_file in $zip_files; do
        zip_files_list+=("$(basename "$zip_file")")
      done
    fi
  else
    printf "${RED}❌ dist directory does not exist.\n${NC}"
  fi
}
show_menu() {
  local items=("$@")
  if [ ${#items[@]} -eq 0 ]; then
    printf "${RED}❌ No items available to select.\n${NC}"
    exit 1
  fi

  local selected=0
  while true; do
    clear
    printf "${YELLOW}🔍 Select an item:\n${NC}\n"
    for i in "${!items[@]}"; do
      if [ $i -eq $selected ]; then
        printf "${GREEN}> ${items[$i]}\n${NC}"
      else
        printf "  ${items[$i]}\n"
      fi
    done

    read -rsn1 input
    if [[ $input == $'\x1b' ]]; then
        read -rsn2 -t 1 input
        if [[ $input == '[A' ]]; then
          ((selected--))
          if [ $selected -lt 0 ]; then
            selected=$((${#items[@]} - 1))
          fi
        elif [[ $input == '[B' ]]; then
          ((selected++))
          if [ $selected -ge ${#items[@]} ]; then
            selected=0
          fi
        fi
    elif [[ $input == "" ]]; then # Enter key
      selected_item=${items[$selected]}
      printf "${GREEN}✅ Selected item: ${selected_item}\n${NC}"
      break
    fi
  done
}

list_lambdas() {
  if [ -z "$substring" ]; then
    read -p "Enter the substring to filter Lambdas by name or ENTER to filter based on git branch: " substring
    substring=$(echo "$substring" | xargs)
  fi

  # check for our branch pipeline only
  current_branch=$(git rev-parse --abbrev-ref HEAD)
  printf "\n${YELLOW}🔍 Listing all Lambdas on your branch: ${current_branch}\n${NC}\n"

  # Fetch all Lambda functions
  function_names=$($AWS_CLI lambda list-functions --query "Functions[].FunctionName" --output text)
  if [ -z "$function_names" ]; then
    printf "${RED}❌ No Lambda functions found.\n${NC}"
    exit 1
  fi


  lambda_list=()
  # Iterate over function_names and filter by current branch or eagle ID
  for function_name in $function_names; do
    lower_function_name=$(echo "$function_name" | tr '[:upper:]' '[:lower:]')
    lower_substring=$(echo "$substring" | tr '[:upper:]' '[:lower:]')
    lower_userid=$(echo "$USERID" | tr '[:upper:]' '[:lower:]')
     if [ "$current_branch" == "dev" ]; then
      if [[ "$function_name" == 109851-clnotif* ]]; then
          lambda_list+=("$function_name")
      fi
     elif [[ "$function_name" == *"$substring"*"$current_branch"* || ( -n "$USERID" && "$lower_function_name" == *"$lower_substring"*"$lower_userid"* ) ]]; then
        lambda_list+=("$function_name")
    fi
  done
}

upload_lambda() {
  printf "\n${GREEN}🚀 Attempting to upload your new Lambda to AWS...\n${NC}"
  if [ "$PACKAGE_NAME" != "" ] && [ "$PACKAGE_NAME" == "$(basename $CI_PROJECT_DIR)" ]; then
    list_zip_files
    show_menu "${zip_files_list[@]}"
    PACKAGE_NAME=${selected_item}
  fi
  if [ -z ${function_name_arg+x} ]; then
    list_lambdas
    show_menu "${lambda_list[@]}"
    function_name_arg=${selected_item}
  fi

  printf "${GREEN}🔄 Overriding AWS Lambda with Name: ${function_name_arg} and Package: ${PACKAGE_NAME}\n${NC}"

  if [ -z "$auto_approve" ]; then
    printf "${YELLOW}⚠️ You are about to update the Lambda function ${function_name_arg} with the package ${PACKAGE_NAME}\n${NC}"
    read -p "Do you want to proceed? (y/n): " confirm
    if [ "$confirm" != "y" ]; then
      printf "${RED}❌ Update aborted by the user.\n${NC}"
      exit 1
    fi
  fi


  $AWS_CLI lambda update-function-code --function-name $function_name_arg --zip-file fileb://./dist/$PACKAGE_NAME > /dev/null 2>&1
  if [ $? -eq 0 ]; then
    printf "${GREEN}✅ Lambda function ${function_name_arg} updated successfully.\n${NC}"
  else
    printf "${RED}❌ Failed to update Lambda function ${function_name_arg}.\n${NC}"
    if [ "$PACKAGE_NAME" != "" ]; then
      printf "${YELLOW}⚠️ Please double-check the /dist directory and ensure the package ${PACKAGE_NAME}.zip exists and that the Lambda function ${function_name_arg} exists or you have sufficient permissions.\n${NC}"
    fi
    exit 1
  fi
}

main() {
  set_aws_cli
  set_colors
  initialize_variables
  parse_flags "$@"
  run_goreleaser
  upload_lambda
}

main "$@"
__________________________________________
------cmd----
----main.go----
package main

import (
	"github.com/aws/aws-lambda-go/lambda"
	"prodgitlab.usaa.com/grp-bk-cl-member-notifications/bk-cl-member-notifications-api/src/internal/handler/update_notification_status"
)

// Entry point of the Lambda application
func main() {
	lambda.Start(update_status.Handler)
}



