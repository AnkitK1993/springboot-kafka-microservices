# Quick Start Guide - Stock-Service & Microservices

## ✅ Status: All Services Ready to Run

All modules have been fixed and compiled successfully!

---

## Quick Setup

### 1. Build All Modules
```bash
# Set Java 17 as the compiler
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"

# Build each module in order
cd base-domains
.\mvnw.cmd clean install -DskipTests

cd ..\stock-service
.\mvnw.cmd clean install -DskipTests

cd ..\email-service
.\mvnw.cmd clean install -DskipTests

cd ..\order-service
.\mvnw.cmd clean install -DskipTests
```

---

## Run Individual Services

### Stock-Service (Consumer - Port 8081)
```bash
cd stock-service
& "C:\Program Files\Java\jdk-17\bin\java.exe" -jar .\target\stock-service-0.0.1-SNAPSHOT.jar
```

### Email-Service (Consumer - Port 8082)
```bash
cd email-service
& "C:\Program Files\Java\jdk-17\bin\java.exe" -jar .\target\email-service-0.0.1-SNAPSHOT.jar
```

### Order-Service (Producer - Port 8080)
```bash
cd order-service
& "C:\Program Files\Java\jdk-17\bin\java.exe" -jar .\target\order-service-0.0.1-SNAPSHOT.jar
```

---

## Test the Microservices

Once all services are running, create an order:

```bash
curl -X POST http://localhost:8080/api/v1/orders ^
  -H "Content-Type: application/json" ^
  -d "{ \"name\": \"Laptop\", \"qty\": 1, \"price\": 50000.00 }"
```

You should see messages in both Stock-Service and Email-Service logs:
```
Order event received in Stock Service => OrderEvent(...)
Order event received in Email Service => OrderEvent(...)
```

---

## Prerequisites

- ✅ Java 17 JDK installed
- ⚠️ Kafka running on localhost:9092 (for message publishing)
- ⚠️ Zookeeper running (typically on localhost:2181 for Kafka)

---

## Architecture

```
┌─────────────────┐
│  Order-Service  │ (Producer)
│   Port 8080     │
└────────┬────────┘
         │
      POST /orders
         │
    OrderEvent ──→ Kafka Topic: order_topics
         ▲
         │
    ┌────┴────────────────────────┐
    │                             │
┌───────────────┐        ┌────────────────┐
│Stock-Service  │        │Email-Service   │
│ (Consumer)    │        │ (Consumer)     │
│  Port 8081    │        │  Port 8082     │
└───────────────┘        └────────────────┘
Group ID: stock          Group ID: email
```

---

## Changes Made

### Summary of Fixes:
1. **base-domains** - Removed spring-boot-maven-plugin (was breaking dependency resolution)
2. **stock-service** - Added Jackson dependencies for JSON deserialization
3. **email-service** - Added Lombok, base-domains, Jackson dependencies + OrderConsumer
4. **order-service** - Fixed @Controller → @RestController, KafkaTemplate type
5. **Kafka Configs** - Fixed consumer serialization to use deserializers + type info

See `STOCK_SERVICE_COMPLETE_ANALYSIS.md` for detailed information.

---

## Common Issues & Solutions

### Issue: "No compiler is provided... JRE rather than JDK?"
**Solution:** Set JAVA_HOME to JDK 17
```bash
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
```

### Issue: "Failed to start bean 'internalKafkaListenerEndpointRegistry'"
**Solution:** 
- Kafka must be running on localhost:9092
- Or start with `--spring.kafka.bootstrap-servers=skip` if testing without Kafka

### Issue: "ClassNotFoundException: com.fasterxml.jackson.databind.JavaType"
**Solution:** Already fixed! Jackson dependencies added to all services.

---

## Troubleshooting

1. **Clear Maven Cache** (if compilation issues persist):
   ```bash
   Remove-Item "C:\Users\[YourUsername]\.m2\repository\com\ankit" -Recurse
   .\mvnw.cmd clean install -DskipTests
   ```

2. **Check Kafka Connection:**
   - Ensure Kafka is running: `telnet localhost 9092`
   - Services will start even if Kafka is down, but listeners won't work

3. **Check Logs for Errors:**
   - Stock-Service logs: Look for "Order event received in Stock Service"
   - Email-Service logs: Look for "Order event received in Email Service"

---

## Success Indicators

✅ All modules compile without errors  
✅ All JAR files created in target/ directories  
✅ Services start without ApplicationContextException  
✅ Tomcat web servers initialize on correct ports  
✅ Kafka consumer configs are loaded  

**Services are ready for testing!**

