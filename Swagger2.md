## 1. Overview
Swagger or OpenAPI Specification allows for helpful documentation of the REST endpoints in each service of homes. Additionally Swagger allows for testing of these calls with swagger-ui. This allows for a visual representation of each REST call as well as the ability to create a call to that service directly from swagger-ui.

## 2. Setup
### 2.1 Dependencies
To integrate swagger into a SpringBoot application first the proper dependencies must be added. For homes we decided to use swagger2 and swagger-ui.
```
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>2.6.1</version>
    <scope>compile</scope>
</dependency>

<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.6.1</version>
    <scope>compile</scope>
</dependency>
```

### 2.2 ApplicationContext
The next step is to enable swagger2 in the ApplicationContext class. After enabling swagger, a docket bean is created to specify the documentation and path of the REST controllers we desire to document.
```
import static springfox.documentation.builders.PathSelectors.regex;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;

import springfox.documentation.builders.RequestHandlerSelectors;
import springfox.documentation.spi.DocumentationType;
import springfox.documentation.spring.web.plugins.Docket;
import springfox.documentation.swagger2.annotations.EnableSwagger2;


@SpringBootApplication
@EnableSwagger2
public class SpringSwaggerApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringSwaggerApplication.class, args);
	}
	
	@Bean
	public Docket productApi() {
        return new Docket(DocumentationType.SWAGGER_2)
                .select().paths(regex("/hello.*"))
                .build();
             
    }
	
}
```
Take note that .paths(regex("/hello.*")) will document all REST controllers mapped to /hello.

### 2.3 Rest Controllers
For the controllers simply ensure they are on the Docket path for swagger to find them. The example below will be found by swagger on /hello path.
```
@RestController
public class HelloController {
	@RequestMapping(value = "/hello", method=RequestMethod.GET,path="/hello")
	public String hello() {
		return "hello";
	}
	
}
```

## 3. Accessing Swagger
There are two simple ways to access swagger from here navigate to http://localhost:8080/swagger-ui.html (change localhost:8080 to your chosen server and port) to view the swagger-ui as seen below.

![](https://github.com/java24july-ank-meh/homes/blob/Slack-Docs/wiki-resources/swagger-ui.png?raw=true)

The alternative view is in JSON format accessed at http://localhost:8080/v2/api-docs, this provides similar information without functionality and must be parsed.

```
{"swagger":"2.0","info":{"description":"Api Documentation","version":"1.0","title":"Api Documentation","termsOfService":"urn:tos","contact":{},"license":{"name":"Apache 2.0","url":"http://www.apache.org/licenses/LICENSE-2.0"}},"host":"localhost:8080","basePath":"/","tags":[{"name":"hello-controller","description":"Hello Controller"}],"paths":{"/hello":{"get":{"tags":["hello-controller"],"summary":"hello","operationId":"helloUsingGET","consumes":["application/json"],"produces":["*/*"],"responses":{"200":{"description":"OK","schema":{"type":"string"}},"401":{"description":"Unauthorized"},"403":{"description":"Forbidden"},"404":{"description":"Not Found"}}}}}}
```

## 4. Microservices with Swagger
Currently in development

