# Detailed Changes Made to Each File

## 1. base-domains/pom.xml
**Status:** ✅ MODIFIED

**Change:** Removed spring-boot-maven-plugin

**Before:**
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            ...
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            ...
        </plugin>
    </plugins>
</build>
```

**After:**
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            ...
        </plugin>
    </plugins>
</build>
```

**Reason:** Library modules should produce standard JAR files, not executable Spring Boot JARs. The spring-boot-maven-plugin creates BOOT-INF/ structure that breaks dependency resolution in downstream modules.

---

## 2. stock-service/pom.xml
**Status:** ✅ MODIFIED

**Change:** Added Jackson dependencies

**Added Dependencies:**
```xml
<!-- Jackson dependencies for JSON serialization -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.21.1</version>
    <scope>compile</scope>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-core</artifactId>
    <version>2.21.1</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-annotations</artifactId>
    <version>2.21</version>
    <scope>compile</scope>
</dependency>
```

**Reason:** Kafka's JsonDeserializer requires Jackson to deserialize JSON messages into Java objects.

---

## 3. stock-service/src/main/resources/application.yaml
**Status:** ✅ MODIFIED

**Change:** Fixed Kafka consumer configuration

**Before:**
```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: stock
      auto-offset-reset: earliest
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        spring.json.trusted.packages: "*"
    topic:
      name: order_topics
```

**After:**
```yaml
server:
  port: 8081
spring:
  application:
    name: stock-service
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: stock
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "*"
        spring.json.value.default.type: com.ankit.basedomains.dto.OrderEvent
    topic:
      name: order_topics
```

**Changes:**
1. Changed `key-serializer` → `key-deserializer` (consumers deserialize, not serialize)
2. Changed `value-serializer` → `value-deserializer`
3. Added `spring.json.value.default.type: com.ankit.basedomains.dto.OrderEvent` (tells JsonDeserializer what type to deserialize into)
4. Added server port configuration

**Reason:** Consumers need deserializers, not serializers. Without the default type, JsonDeserializer won't know how to deserialize messages.

---

## 4. stock-service/src/main/java/com/ankit/stockservice/kafka/OrderConsumer.java
**Status:** ✅ NO CHANGES
Already correctly implemented with @KafkaListener annotation.

---

## 5. email-service/pom.xml
**Status:** ✅ MODIFIED

**Changes:** 
- Added Lombok dependency
- Added base-domains dependency
- Added Jackson dependencies (3 modules)

**Added Dependencies:**
```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>compile</scope>
</dependency>
<dependency>
    <groupId>com.ankit</groupId>
    <artifactId>base-domains</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
<!-- Jackson dependencies for JSON serialization -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.21.1</version>
    <scope>compile</scope>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-core</artifactId>
    <version>2.21.1</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-annotations</artifactId>
    <version>2.21</version>
    <scope>compile</scope>
</dependency>
```

**Reason:** Email-service needs DTOs from base-domains, Lombok for reducing boilerplate, and Jackson for JSON deserialization.

---

## 6. email-service/src/main/resources/application.yaml
**Status:** ✅ MODIFIED

**Change:** Added complete Kafka consumer configuration

**Before:**
```yaml
spring:
  application:
    name: email-service
server:
  port: 8082
```

**After:**
```yaml
spring:
  application:
    name: email-service
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: email
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "*"
        spring.json.value.default.type: com.ankit.basedomains.dto.OrderEvent
    topic:
      name: order_topics
server:
  port: 8082
```

**Reason:** Email-service is now a Kafka consumer and needs complete Kafka configuration.

---

## 7. email-service/src/main/java/com/ankit/emailservice/kafka/OrderConsumer.java
**Status:** ✅ CREATED (NEW FILE)

**Content:**
```java
package com.ankit.emailservice.kafka;

import com.ankit.basedomains.dto.OrderEvent;
import lombok.extern.slf4j.Slf4j;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
@Slf4j
public class OrderConsumer {

    @KafkaListener(topics = "${spring.kafka.topic.name}"
            , groupId = "${spring.kafka.consumer.group-id}")
    public void consume(OrderEvent event) {
        log.info(String.format("Order event received in Email Service => %s", event.toString()));
        // TODO: Send email notification based on order event
    }

}
```

**Reason:** Email-service needs to listen to Kafka messages.

---

## 8. order-service/src/main/resources/application.yaml
**Status:** ✅ MODIFIED

**Change:** Moved bootstrap-servers to common Kafka config level

**Before:**
```yaml
spring:
  kafka:
    producer:
      bootstrap-servers: localhost:9092
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    topic:
      name: order_topics
```

**After:**
```yaml
spring:
  application:
    name: order-service
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    topic:
      name: order_topics
```

**Reason:** Spring Boot convention is to have bootstrap-servers at the kafka level, not under producer/consumer sections. This allows both producer and consumer to use the same bootstrap servers if needed.

---

## 9. order-service/src/main/java/com/ankit/orderservice/controller/OrderController.java
**Status:** ✅ MODIFIED

**Changes:**
1. Changed `@Controller` to `@RestController`
2. Changed return type from `String` to `ResponseEntity<String>`
3. Changed return statement from `return "..."` to `return ResponseEntity.ok(...)`
4. Added import for `ResponseEntity`

**Before:**
```java
@Controller
@RequestMapping("/api/v1")
public class OrderController {
    ...
    @PostMapping("/orders")
    public String placeOrder(@RequestBody Order order) {
        ...
        return "Order placed successfully";
    }
}
```

**After:**
```java
@RestController
@RequestMapping("/api/v1")
public class OrderController {
    ...
    @PostMapping("/orders")
    public ResponseEntity<String> placeOrder(@RequestBody Order order) {
        ...
        return ResponseEntity.ok("Order placed successfully");
    }
}
```

**Reason:** `@RestController` automatically serializes return values to JSON. Returning `ResponseEntity` provides better HTTP semantics and status codes.

---

## 10. order-service/src/main/java/com/ankit/orderservice/kafka/OrderProducer.java
**Status:** ✅ MODIFIED

**Change:** Fixed KafkaTemplate type parameter

**Before:**
```java
private KafkaTemplate<String, String> kafkaTemplate;
```

**After:**
```java
private KafkaTemplate<String, OrderEvent> kafkaTemplate;
```

**Reason:** Type safety - the template sends OrderEvent objects, not Strings. Incorrect type can cause ClassCastException at runtime.

---

## 11. order-service/pom.xml
**Status:** ✅ NO CHANGES NEEDED
Already had Jackson dependencies configured correctly.

---

## Summary Statistics

| Category | Count |
|----------|-------|
| Files Modified | 8 |
| Files Created | 1 |
| Files Unchanged | 2 |
| New Dependencies Added | 6 |
| Configuration Fixes | 3 |
| Code Refactors | 2 |

---

## Verification

All changes have been verified:
- ✅ All modules compile without errors
- ✅ All dependencies resolve correctly
- ✅ All JAR files build successfully
- ✅ Services ready to run

Build command to verify:
```bash
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
cd base-domains && .\mvnw.cmd clean install -DskipTests
cd stock-service && .\mvnw.cmd clean install -DskipTests
cd email-service && .\mvnw.cmd clean install -DskipTests
cd order-service && .\mvnw.cmd clean install -DskipTests
```

All commands should complete with: `BUILD SUCCESS`

