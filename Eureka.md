### 1. Overview
Eureka is used for dynamic service discovery and acts as a registry for those services. [Zuul](https://github.com/java24july-ank-meh/homes/wiki/Zuul) can then access eureka to create routes for each registered service. This creates dynamic routing through eureka.

### 2. Dependency
```
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-eureka-server</artifactId>
</dependency>
```

### 3. Simple Example
```
@Configuration
@EnableAutoConfiguration
@EnableEurekaClient
@RestController
public class Application {

  @RequestMapping("/")
  public String home() {
    return "Welcome to Homes application";
  }

  public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
  }

}
```
As long as Spring Cloud Netflix and Eureka Core are on the classpath any Spring Boot application with @EnableEurekaClient specifying our Eureka server will try to contact the Eureka server on http://localhost:8086/eureka.