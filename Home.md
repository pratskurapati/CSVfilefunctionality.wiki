appliaction.yml


server:
  servlet:
    context-path: /v1/bank/bk-cl-loan-activity-kafka-consumer

spring:
  profiles:
    active: ${RUNTIME_ENV:dev}
  application:
    name: bk-cl-loan-activ-kfk-consumer
  # All of the core configuration for your Kafka implementation should be defined in this block.
  # The values set in this section of the application configuration (spring.kafka) are bound to the
  # KafkaProperties object which is available for auto-wiring into your application where needed.
  # If you need to provide Consumer or Producer properties that are not available within the KafkaProperties object
  # you can add them in a `properties` section ( e.g. schema.registry.url )
  kafka:
    template:
      default-topic: evt_banking_consumerlending_applicationactivity
    producer:
      client-id: grp-bk-cl-member-notifications-bk-cl-loan-activity-kafka-consumer
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: io.confluent.kafka.serializers.KafkaAvroSerializer
#      transaction-id-prefix: grp-bk-cl-member-notifications-bk-cl-loan-activity-kafka-consumer-${POD:${CI_COMMIT_REF_SLUG:${USER:unknown}}}-
#      acks: all
      properties:
        schema.reflection: true
        value.subject.name.strategy: io.confluent.kafka.serializers.subject.TopicRecordNameStrategy
    consumer:
      client-id: grp-bk-cl-member-notifications-bk-cl-loan-activity-kafka-consumer
      group-id: grp-bk-cl-member-notifications-bk-cl-loan-activity-kafka-consumer
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      enable-auto-commit: true
      isolation-level: read_committed
      properties:
        schema.reflection: true
        value.subject.name.strategy: io.confluent.kafka.serializers.subject.TopicRecordNameStrategy
        spring.deserializer.key.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        spring.deserializer.value.delegate.class: io.confluent.kafka.serializers.KafkaAvroDeserializer
        avro.use.logical.type.converters: true
      prometheus:
        application-name: bk-cl-loan-activity-kafka-consumer

# This will enable ALL Spring actuator end-points on your application.  The two that are most critical for debugging
# Kafka applications are /actuator/beans and /actuator/configprops.
management:
  endpoint:
    health:
      probes:
        # Enable Kubernetes probes in all environments
        enabled: true
      group:
        readiness:
          # kafkaTemplateReadinessIndicator verifies whether Kafka producers are ready by checking for the required ACL permissions on topics.
          include: readinessState, kafkaListenerReadinessIndicator
        liveness:
          include: livenessState, kafkaListenerLivenessIndicator
      show-details: always #OPTIONAL
      show-components: always #OPTIONAL
  endpoints:
    web:
      exposure:
        include:
          - prometheus
          - info
          - health
  metrics:
    enable:
      #turn off metrics for a produce
      kafka.producer: false
    distribution:
      percentiles-histogram:
        usaa.kafka.record.processing.time: true
      slo:
        usaa.kafka.record.processing.time: 250ms,500ms,1s,2500ms,5s,10s,15s,30s,1m,5m,10m,15m
      expiry:
        usaa.kafka.record.processing.time: 24h

logging:
  level:
    root: WARN
    com.usaa: INFO

usaa:
  # This block contains ALL the configuration required for the USAA Kafka Spring Boot Starter.  The only thing you must
  # provide is a description of the cluster that your application needs to connect to.  For most applications this is
  # the only place you will need to provide any configuration, and this example is exactly what most applications will
  # use to configure their application to use Kafka across all deployments (e.g., review, test, stage, prod).
  kafka:
  # If you DO NOT want any configuration of your meter registry by our autoconfiguration package, this can easily be
  # configuring the following property: as false 
    metrics:
      enabled: true
    partition-tag-enabled: false
    health:
      # Master switch for enabling/disabling all Kafka Health Indicators
      enabled: true
      consumer:
        #Toggles consumer health checks (readiness & liveness).
        enabled: true
    cluster:
      type: ENT
      environment: ${RUNTIME_ENV:DEV}
      datacenter: ${PHYSICAL_DATACENTER:SAT}
  # The USAA Kafka Spring Boot Starter expects that you will have an entry in `credential-accounts` with a `name`
  # value of `kafka` and a `conjur-path` for the service account that your application will use to connect to Kafka.
  credentials:
    credential-accounts:
       kafka:
         remote-resource-path: ProdVault/Conjur_Sync/AD_AWS_CL_CnsmLndn-MmbNtfctn/BKCLMBRNOTIFP
       consumer-api-client:
         remote-resource-path: ProdVault/Conjur_Sync/AD_AWS_CL_CnsmLndn-MmbNtfctn/BKCLMBRNOTIFP
  # Shared API key configuration - PROD api-key
  api-key: d354af3a-a2fd-4981-be94-b19a952cedf0
  # Base URL configurations
  consumer-lending-member-notifications-api:
    base-url: https://intapi-bank-a.usaa.com/v1/bank/member-communications/consumer-lending-notifications
  pilot-api:
    base-url: https://intapi-inf.usaa.com/v4/pilot-api/members
    pilot-name: CL_MEMBER_NOTIFICATIONS_PILOT
------------------------------------------------
application-dev.yml
-------
logging:
  level:
    com.usaa.bk.cl.member.notifications: DEBUG
    org.springframework: INFO
    org.apache.kafka: INFO

management:
  endpoints:
    web:
      exposure:
        include: '*'
spring:
  kafka:
    consumer:
      group-id: grp-bk-cl-member-notifications-bk-cl-loan-activity-kafka-consumer-${BRANCH_NAME:${CI_COMMIT_REF_SLUG:${USER:unknown}}}

usaa:
  credentials:
    credential-accounts:
      kafka:
        user-name: BKCLMBRNOTIFDA
        password: IGNORED
      consumer-api-client:
        user-name: BKCLMBRNOTIFDA
        password: IGNORED
  # Shared API key configuration - DEV api-key
  api-key: f58ae760-7c55-4130-b299-0568c0ccd2c1
  # Base URL configurations
  consumer-lending-member-notifications-api:
    base-url: https://rintapi-bank-a.usaa.com/v1/bank/member-communications/consumer-lending-notifications
  pilot-api:
    base-url: https://rintapi-inf.usaa.com/v4/pilot-api/members



