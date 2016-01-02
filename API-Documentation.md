When creating a REST API, good documentation is instrumental.

Moreover, every change in the API should be simultaneously described in the reference documentation. Accomplishing this manually is a tedious exercise, so automation of the process was inevitable.

We have used Swagger 2.0 for REST APIs using Spring MVC 4. We have used the Springfox implementation of the Swagger 2.0 specification.


## Maven Configuration for Swagger 2.0

``` xml
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>2.3.0</version>
</dependency>
<dependency>
    <groupId>com.fasterxml</groupId>
    <artifactId>classmate</artifactId>
    <version>1.3.1</version>
</dependency>
```

## Java Configuration

Configuration of Swagger mainly centers around the Docket bean.

```java
@Configuration
@EnableSwagger2
public class SwaggerConfig {                                    
    @Bean
    public Docket api() { 
        return new Docket(DocumentationType.SWAGGER_2)  
          .select()                                  
          .apis(RequestHandlerSelectors.any())              
          .paths(PathSelectors.any())                          
          .build();                                           
    }
}
```

Swagger 2.0 is enabled through the `@EnableSwagger2` annotation.

After the Docket bean is defined, its `select()` method returns an instance of `ApiSelectorBuilder`, which provides a way to control the endpoints exposed by Swagger.

Predicates for selection of `RequestHandlers` can be configured with the help of` RequestHandlerSelectors` and `PathSelectors`. Using `any()`` for both will make documentation for your entire API available through Swagger.

This configuration is enough to integrate Swagger 2.0 into existing Spring Boot project. For other Spring projects, some additional tuning is required.

### Configuration Without Spring Boot

Without Spring Boot, you don’t have the luxury of auto-configuration of your resource handlers. Swagger UI adds a set of resources which you must configure as part of a class that extends `WebMvcConfigurerAdapter`, and is annotated with `@EnableWebMvc`.

```java
@Override
public void addResourceHandlers(ResourceHandlerRegistry registry) {
    registry.addResourceHandler("swagger-ui.html")
      .addResourceLocations("classpath:/META-INF/resources/");
 
    registry.addResourceHandler("/webjars/**")
      .addResourceLocations("classpath:/META-INF/resources/webjars/");
}
```

## Verification
To verify that Springfox is working, you can visit the following URL in your browser:

`http://localhost:8080/library/v2/api-docs`

The result is a JSON response with large number of key-value pairs, which is not very human-readable. Fortunately, Swagger provides Swagger UI for this purpose.

## Swagger UI
Swagger UI is a built-in solution which makes user interaction with the Swagger-generated API documentation much easier.

### Maven Configuration for Swagger UI

```xml
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

Now you can test it in your browser by visiting `http://localhost:8080/library/swagger-ui.html`