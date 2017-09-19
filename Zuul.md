### 1. Overview
A gateway provider is necessary to access all the services provided by the homes microservice ecosystem. In homes, Zuul is used as the gateway to provide routes to each service. Each route maps to REST endpoints of a microservice and provides the path for a client to access them.

### 2. Dependency
```
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zuul</artifactId>
</dependency>
```

### 3. Simple Example
```
@RestController
@SpringBootApplication
public class SimpleApplication {

  @RequestMapping(value = "/available")
  public String available() {
    return "Available units in this apartment complex.";
  }

  @RequestMapping(value = "/full")
  public String checkedOut() {
    return "No available units in this apartment complex";
  }

  public static void main(String[] args) {
    SpringApplication.run(SimpleApplication.class, args);
  }
}
```
The SimpleApplication class, a REST controller, ensures that return values from @RequestMapping methods will be automatically converted appropriately and written directly to the HTTP response. For the homes project, each service registers with a Eureka server to allow dynamic service discovery for Zuul.