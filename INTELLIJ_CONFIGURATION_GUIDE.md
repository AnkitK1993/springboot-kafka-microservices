# IntelliJ Configuration Guide - Stock-Service

## Problem: Stock-Service Works in Terminal but Not in IntelliJ

When running services from the terminal (using `java -jar`), everything works fine. However, when running from IntelliJ IDE, you may encounter issues. Here's why and how to fix it.

---

## Root Cause: Multi-Module Project Structure

### The Issue
The project was missing a **parent pom.xml** at the root level. IntelliJ didn't recognize this as a proper Maven multi-module project structure, causing:

1. ❌ Module dependencies not resolved correctly
2. ❌ Maven not building modules in correct order
3. ❌ Classpath issues when running from IDE
4. ❌ IntelliJ module recognition problems

### The Solution
**✅ Created a parent pom.xml** at the project root with all 4 modules declared.

---

## What Was Fixed

### Before
```
springboot-kafka-microservices/
├── base-domains/
│   └── pom.xml (no parent reference)
├── stock-service/
│   └── pom.xml (no parent reference)
├── email-service/
│   └── pom.xml (no parent reference)
└── order-service/
    └── pom.xml (no parent reference)
```
❌ IntelliJ couldn't recognize this as a multi-module project

### After
```
springboot-kafka-microservices/
├── pom.xml (NEW - Parent/Aggregator POM)
├── base-domains/
│   └── pom.xml
├── stock-service/
│   └── pom.xml
├── email-service/
│   └── pom.xml
└── order-service/
    └── pom.xml
```
✅ IntelliJ now recognizes all 4 modules and their dependencies

---

## How to Fix in IntelliJ

### Step 1: Reload Maven Projects
1. Open IntelliJ IDEA
2. Go to **View → Tool Windows → Maven**
3. Right-click on the root project: **springboot-kafka-microservices**
4. Select **Reload Projects**

### Step 2: Invalidate Caches
1. Go to **File → Invalidate Caches...**
2. Select **Invalidate and Restart**
3. Wait for IntelliJ to restart and reindex

### Step 3: Re-import Project
1. Go to **File → Project Structure**
2. Click **Modules** on the left
3. Verify all 4 modules are listed:
   - ✅ base-domains
   - ✅ stock-service
   - ✅ email-service
   - ✅ order-service

4. If modules are missing, click **+** and add them manually

### Step 4: Verify Java SDK
1. Go to **File → Project Structure → Project**
2. Verify **SDK** is set to **Java 17** (or higher)
3. Verify **Language Level** is set to **17**

### Step 5: Rebuild Project
1. Go to **Build → Rebuild Project**
2. Wait for the build to complete (should show 0 errors)

---

## Running from IntelliJ

### Method 1: Run Configuration (Recommended)

#### Create Run Configuration for stock-service:
1. Click **Run → Edit Configurations**
2. Click **+** to add new configuration
3. Select **Spring Boot**
4. Fill in:
   - **Name:** Stock-Service
   - **Main class:** `com.ankit.stockservice.StockServiceApplication`
   - **Module:** `stock-service`
   - **VM options:** `-Dspring.profiles.active=default`
   - **Working directory:** `$PROJECT_DIR$/stock-service`
   - **Environment variables:** Optionally set `KAFKA_BOOTSTRAP_SERVERS=localhost:9092`

5. Click **Apply** and **OK**

6. Now click **Run → Run 'Stock-Service'** or press **Shift+F10**

#### Repeat for other services:
- **Email-Service:** `com.ankit.emailservice.EmailServiceApplication`
- **Order-Service:** `com.ankit.orderservice.OrderServiceApplication`

### Method 2: Run from Maven
1. Open **Maven** tool window (View → Tool Windows → Maven)
2. Expand **stock-service**
3. Expand **Plugins → spring-boot**
4. Double-click **spring-boot:run**

### Method 3: Run JAR in IntelliJ
1. First build the project: **Build → Build Project**
2. Go to **Run → Edit Configurations**
3. Create a new **Application** configuration:
   - **Main class:** `java` (or point to Java executable)
   - **Program arguments:** `-jar stock-service/target/stock-service-0.0.1-SNAPSHOT.jar`
   - **Working directory:** `$PROJECT_DIR$`

---

## Common IntelliJ Issues & Solutions

### Issue 1: "Module not found" or "Cannot resolve symbol"
**Cause:** Maven modules not recognized

**Solution:**
```
1. File → Invalidate Caches → Invalidate and Restart
2. Build → Rebuild Project
3. View → Tool Windows → Maven → Reload Projects
```

### Issue 2: Kafka ClassNotFoundException
**Cause:** Jackson dependencies not properly resolved in IDE

**Solution:**
```
1. Right-click project root → Maven → Update Project
2. Select "Update snapshots" if needed
3. Click "OK"
```

### Issue 3: "Project SDK is not defined"
**Cause:** Java 17 SDK not configured in IntelliJ

**Solution:**
```
1. File → Project Structure → Project
2. Under "SDK", select or download Java 17
3. Apply and rebuild project
```

### Issue 4: Cannot run Spring Boot app
**Cause:** Spring Boot run configuration missing

**Solution:**
```
Create Run Configuration as described in Method 1 above
```

### Issue 5: "Dependency cycle detected"
**Cause:** Circular dependencies between modules

**Solution:**
Verify dependency graph:
- base-domains should have NO dependencies on other modules
- stock-service can depend on base-domains
- email-service can depend on base-domains
- order-service can depend on base-domains

---

## Verifying IntelliJ Configuration

### Check 1: Project Structure
```
File → Project Structure
├── Project
│   ├── SDK: Java 17 ✅
│   └── Language Level: 17 ✅
├── Modules (should show 4)
│   ├── base-domains ✅
│   ├── stock-service ✅
│   ├── email-service ✅
│   └── order-service ✅
```

### Check 2: Maven Configuration
```
View → Tool Windows → Maven
Project 'springboot-kafka-microservices'
├── base-domains ✅
├── stock-service ✅
├── email-service ✅
└── order-service ✅
```

### Check 3: Build Output
```
Build → Build Project
Should show: "Build completed successfully"
With 0 errors, 0 warnings
```

---

## Refreshing IntelliJ Maven Cache

If issues persist, clear Maven cache:

```bash
# Close IntelliJ first

# Remove Maven cache
Remove-Item C:\Users\[YourUsername]\.m2\repository\com\ankit -Recurse

# Remove IntelliJ cache
Remove-Item "C:\ANKIT\Java\IntelliJWorkspace\springboot-kafka-microservices\.idea\libraries" -Recurse -ErrorAction SilentlyContinue

# Reopen IntelliJ - it will re-download everything
```

---

## Why Terminal Works but IDE Doesn't

### Terminal (Works)
```
Command: java -jar stock-service/target/stock-service-0.0.1-SNAPSHOT.jar

Process:
1. ✅ Loads pre-built JAR file (with all dependencies bundled)
2. ✅ Uses Java runtime directly
3. ✅ No IDE involved
4. ✅ All dependencies already in JAR
```

### IntelliJ (Had Issues)
```
Process:
1. ❌ Tried to resolve modules dynamically
2. ❌ Looked for parent pom.xml (MISSING!)
3. ❌ Couldn't build correct classpath
4. ❌ Dependencies not found in IDE context
5. ❌ Run configuration confused about module structure
```

---

## Best Practices for IntelliJ with Multi-Module Projects

### Always Have:
- ✅ **Parent pom.xml** at project root with `<modules>` section
- ✅ **Proper Java SDK** configured in Project Structure
- ✅ **Module dependencies** clearly defined in child pom.xml files
- ✅ **Run configurations** for each service

### Always Avoid:
- ❌ Circular dependencies between modules
- ❌ Mixing IDE builds with Maven builds
- ❌ Using different Java versions in IDE vs terminal
- ❌ Uncommitted changes in pom.xml files

---

## Final Verification Checklist

- ✅ Parent pom.xml exists at project root
- ✅ All 4 modules listed in parent pom.xml
- ✅ Java 17 SDK configured in IntelliJ
- ✅ Maven tool window shows all modules
- ✅ Project rebuilds without errors
- ✅ Run configurations created for each service
- ✅ Services start from IntelliJ without errors

---

## Summary

**What was wrong:**
- Missing parent pom.xml broke multi-module project structure

**What was fixed:**
- Created parent pom.xml with all modules declared
- IntelliJ now recognizes project structure correctly

**What you need to do:**
1. Reload Maven projects in IntelliJ
2. Invalidate caches and restart
3. Create run configurations for each service
4. Rebuild project
5. Services should now work from IntelliJ

---

**Status: ✅ READY - Follow the steps above to complete IntelliJ configuration**

