-------KafkaConfiguration--------
@Configuration
@AllArgsConstructor
@Slf4j
public class KafkaConfiguration {

    /**
     * Listener Container Customization
     *
     * <p>
     * References:
     *      <ul>
     *      <li><a href="https://docs.spring.io/spring-kafka/docs/current/reference/html/#container-factory">https://docs.spring.io/spring-kafka/docs/current/reference/html/#container-factory</a></li>
     *      <li><a href="https://docs.spring.io/spring-kafka/docs/current/reference/html/#concurrency">https://docs.spring.io/spring-kafka/docs/current/reference/html/#concurrency</a></li>
     *      </ul>
     * </p>
     *
     * @param kafkaProperties      This bean is provided by Spring Kafka and will be autowired
     * @param configurer           Also provided
     * @param kafkaConsumerFactory Also provided
     * @return Customized Container Factory
     */
    @Autowired
    CustomRecordFilterStrategy customRecordFilterStrategy;

    @Bean
    ConcurrentKafkaListenerContainerFactory<?, ?> kafkaListenerContainerFactory(KafkaProperties kafkaProperties, ConcurrentKafkaListenerContainerFactoryConfigurer configurer,
                                                                                ObjectProvider<ConsumerFactory<Object, Object>> kafkaConsumerFactory,
                                                                                SslBundles sslBundles) {
        ConcurrentKafkaListenerContainerFactory<Object, Object> factory = new ConcurrentKafkaListenerContainerFactory<>();

        configurer.configure(factory, kafkaConsumerFactory.getIfAvailable(() -> new DefaultKafkaConsumerFactory<>(kafkaProperties.buildConsumerProperties(sslBundles))));

        // Set the custom record filter strategy
        factory.setRecordFilterStrategy(customRecordFilterStrategy);

        return factory;
    }
}