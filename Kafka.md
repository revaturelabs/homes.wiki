## 1. Overview
Apache Kafka provides messaging across microservices within the homes application. This allows object sharing across microservices. Using Kafka messaging we are able to share resources among microservices and uphold referential integrity among tables in separate databases.

## 2. Dependency
```
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

## 3. Simple Example
```
@SpringBootApplication
public class KafkaDemoApplication implements CommandLineRunner {

    public static void main(String[] args) {
        SpringApplication.run(KafkaDemoApplication.class, args);
    }

    @Autowired
    private KafkaTemplate<String, String> template;

    private final CountDownLatch latch = new CountDownLatch(3);

    @Override
    public void run(String... args) throws Exception {
        this.template.send("myTopic", "foo1");
        this.template.send("myTopic", "foo2");
        this.template.send("myTopic", "foo3");
        latch.await(60, TimeUnit.SECONDS);
        System.out.println("Messages Sent");
    }

    @KafkaListener(topics = "myTopic")
    public void listen(ConsumerRecord<?, ?> cr) throws Exception {
        System.out.println("################# LISTENING TO MESSAGE ###################");
        System.out.println(cr.toString());
        latch.countDown();
    }

}
```
This example demonstrates how to send strings as messages. The KafkaTemplate defines the key value pairs of messages, in this case, it is <String,String>. This allows for sending of messages using the KafkaTemplate while the KafkaListener is waiting to receive messages with the key myTopic.