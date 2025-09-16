Welcome to the CSVfilefunctionality wiki!
------CLMemberNotificationsClient--------

@Slf4j
@Component
public class CLMemberNotificationsClient {
    private final WebClient clMemberNotificationsClient;
    private static final long MAX_RETRIES = 3;
    private static final long RETRY_BACKOFF_IN_MILLIS = 500;
    private static final long TIME_OUT_IN_MILLIS = 10000;

    public CLMemberNotificationsClient(@Qualifier("clMemberNotificationsClient") WebClient clMemberNotificationsClient) {
        this.clMemberNotificationsClient = clMemberNotificationsClient;
    }

    public Mono<ResponseEntity<Void>> postApplicationActivityRequest(final ApplicationActivityRequest applicationActivityRequest) {
        return clMemberNotificationsClient
                .post().uri("/application-activity-events")
                .body(BodyInserters.fromValue(applicationActivityRequest))
                .retrieve()
                .toBodilessEntity()
                .retryWhen(
                        Retry.backoff(MAX_RETRIES, Duration.ofMillis(RETRY_BACKOFF_IN_MILLIS))
                                .filter(throwable -> throwable instanceof WebClientResponseException
                                        && ((WebClientResponseException) throwable).getStatusCode().is5xxServerError()
                                )
                                .onRetryExhaustedThrow((backoff, signal) -> signal.failure())
                )
                .timeout(Duration.ofMillis(TIME_OUT_IN_MILLIS));
    }
}

--------------------------------------------------------------------------------------------------------------------
-----PilotClient-----

@Slf4j
@Component
public class PilotClient {
    private final WebClient pilotClient;
    @Value("${usaa.pilot-api.pilot-name}")
    private String pilotName;
    private static final long MAX_RETRIES = 3;
    private static final long RETRY_BACKOFF_IN_MILLIS = 500;
    private static final long TIME_OUT_IN_MILLIS = 10000;

    public PilotClient(@Qualifier("pilotWebClient") WebClient pilotClient) {
        this.pilotClient = pilotClient;
    }


    public Mono<ResponseEntity<String>> getMemberPilot(final String partyGuid) {
        String uri = String.format("/%s/pilots/%s", partyGuid, pilotName);

        return pilotClient
                .get().uri(uri)
                .retrieve()
                .toEntity(String.class)
                .retryWhen(
                        Retry.backoff(MAX_RETRIES, Duration.ofMillis(RETRY_BACKOFF_IN_MILLIS))
                                .filter(throwable -> {
                                    // Skip retries only for 4xx client errors
                                    if (throwable instanceof WebClientResponseException) {
                                        WebClientResponseException ex = (WebClientResponseException) throwable;
                                        return !ex.getStatusCode().is4xxClientError();
                                    }
                                    // Retry for all other exceptions (timeouts, 5xx, network errors, etc.)
                                    return true;
                                })
                )
                .timeout(Duration.ofMillis(TIME_OUT_IN_MILLIS));
    }

    public ResponseEntity<String> isMemberInPilot(String partyGuid) {
        return Mono.just(partyGuid)
                .flatMap(this::getMemberPilot)
                .doOnSuccess(response -> log.info("Member pilot check successful for partyGuid: {}", partyGuid))
                .doOnError(error -> log.error("Member pilot check failed for partyGuid: {}", partyGuid, error))
                .map(response -> ResponseEntity.status(response.getStatusCode()).body(response.getBody()))
                .block();
    }
}
