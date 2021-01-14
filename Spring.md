## Spring Boot
The idea is to generate a JAR file with all involved dependencies, and then execute the JAR file as a regular Java application.
- Servlet container integration
- Autoconfiguration
- Dependency management

Spring Boot includes an embedded servlet container.

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    } }
```
```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class DemoApplicationTests {
    @Test
    public void contextLoads() { }
}
```

### Avoiding redeployment with developer tools
It is similar to JRebel, but this product is absolutely free:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```
Once the dependency has been added, you just have to recompile the classes to trigger an application restart. Depending on your IDE configuration, this process will be done either automatically or manually.

## Monitoring the server
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
| Endpoint      | Description |
| ------------- | ------------ |
| `/health`     | application status |
| `/autoconfig` | information about the auto-configuration |
| `/beans`      | list of Spring beans |
| `/dump`       | performs a thread dump |
| `/env`        | lists all of the variables configured in the server |
| `/metrics`    | metrics around the available endpoints |
| `/trace`      | information about the last 100 (by default) requests |

Complete list: https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html

All of the endpoints are enabled by default, except for `/shutdown`, which is intended to stop the application gracefully.

### How to make Spring faster (2018)
- Classpath exclusions from starter dependencies
- Use `spring-context-indexer`
- Don't use actuators if you can
- Prefer Spring 5.1 and Spring Boot 2.1
- Use explicit `spring.config.location`
- Switch off JMX `spring.jmx.enabled=false`
- Make bean definitions lazy as default
- Unpack the fat jar and run with an explicit classpath (exploded jar)
- Run the JVM with `-noverity`
- Use functional bean definitions

## Spring Data
Additional abstraction layer for accessing data storagestorage; it has a bunch of interfaces that you need to extend, in order to take advantage of the built-in functionalities offered by Spring Data. When you extend these interfaces, all of the standard operations surrounding data storage will be ready to use.

Spring Data supports technologies such as relational and non-relational databases, mapreduce frameworks, and cloud-based data services.

```java
@Component
public interface CountryRepository extends CrudRepository<Country, Integer> {
    List<Country> findByName(String name);
}
```
```java
@SpringBootApplication
public class SpringDataDemoApplication {
    @Bean
    InitializingBean populateDatabase(CountryRepository countryRepository) {
        return () -> {
            countryRepository.save(new Country(1, "USA"));
            countryRepository.save(new Country(2, "Ecuador"));
        };
    }
    @Bean
    CommandLineRunner queryDatabase(CountryRepository countryRepository) {
        return args -> {
            countryRepository.findAll().forEach(System.out::println);
            countryRepository.findByName(args[0]).forEach(System.out::println);
        };
    }
    public static void main(String[] args) {
        SpringApplication.run(SpringDataDemoApplication.class,args);
    }
}
```

## Spring WebFlux
For reactive REST services.
```java
@GetMapping(value = "/{singer}/comments", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<Comment> querySingerComments(@PathVariable String singer) {
    // generate one flux element per second
    Flux<Long> intervalToGenerateComments = Flux.interval(Duration.ofSeconds(1));
    Flux<Comment> comments = Flux.fromStream(Stream.generate(() -> new Comment(composeComment(singer), new Date())));
    return Flux.zip(intervalToGenerateComments, comments).map(fluxTuple -> fluxTuple.getT2());
}
```

## Spring Security
![Spring Security Core Processing Model](https://raw.githubusercontent.com/ttulka/technologies/master/assets/spring-security-core-model.png)

## References
- Enríquez, Salazar: Software Architecture with Spring 5.0
- https://www.javaworld.com/article/3288219/spring-framework/mastering-spring-framework-5-part-2-spring-webflux.amp.html
- [Multiple SpringBoot apps in the same JVM](https://github.com/spring-projects/spring-boot/issues/3300)
- [How fast is Spring](https://www.youtube.com/watch?v=97UTDmonq7w)
- [Modulithic applications with Spring](https://www.youtube.com/watch?v=0Sw4EthrT9E) (https://github.com/odrotbohm/moduliths)
- [Spring repositories made OOP](https://www.vzurauskas.com/2019/04/07/two-layer-repositories-in-spring/)
- [Application properties reference](https://docs.spring.io/spring-boot/docs/current/reference/html/appendix-application-properties.html)
- [Spring Boot Dependencies](https://docs.spring.io/spring-boot/docs/current/reference/html/appendix-dependency-versions.html)