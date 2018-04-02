**Spring Boot - Gradle Tutorial**
https://spring.io/guides/gs/spring-boot/#scratch

**Requirements**
1. Gradle 4.6 or later. Need to install instead of using Gradle Wrapper.
2. Install on eclipse -> SpringSource Tool Suite (STS).
3. Tutorial for MondgoDB integration with Spring Boot. See: http://mongodb.github.io/mongo-java-driver/3.4/driver/getting-started/quick-start/

**Other Notes:**
Component Scan in a Spring Boot Project
* If your other package hierarchies are below your main app with the @SpringBootApplication annotation, you’re covered by the implicit Component Scan.
* If there are beans/components in other packages that are not sub-packages of the main package, you should manually add them as @ComponentScan.
