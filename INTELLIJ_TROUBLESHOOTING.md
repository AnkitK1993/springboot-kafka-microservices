# IntelliJ Troubleshooting Checklist

## ⚡ Quick Fix (Do This First)

### Step 1: Reload Maven
```
1. View → Tool Windows → Maven
2. Right-click root project 'springboot-kafka-microservices'
3. Click 'Reload Projects'
4. Wait for completion
```

### Step 2: Invalidate Caches
```
1. File → Invalidate Caches...
2. Check: Invalidate and Restart
3. Click OK
4. Wait for IntelliJ to restart
```

### Step 3: Rebuild Project
```
1. Build → Clean
2. Build → Rebuild Project
3. Wait for "Build completed successfully"
```

**Result:** If this works, you're done! If not, continue below.

---

## 🔧 Detailed Troubleshooting

### Problem 1: "Cannot resolve symbol" for base-domains classes

**Symptom:** 
- Red squiggly lines under imports from base-domains
- "Cannot resolve symbol 'OrderEvent'"

**Causes & Solutions:**

**Solution A: Module Not Recognized**
```
1. File → Project Structure → Modules
2. Look for 'base-domains' in the list
3. If missing:
   a. Click '+' to add module
   b. Select base-domains directory
   c. Click OK
4. Repeat for stock-service, email-service, order-service
5. Click OK and rebuild
```

**Solution B: Dependency Not Configured**
```
1. File → Project Structure → Modules
2. Select 'stock-service'
3. Click 'Dependencies' tab
4. Look for 'base-domains' in list
5. If missing:
   a. Click '+' → Module Dependency
   b. Select 'base-domains'
   c. Click OK
6. Apply and rebuild
```

---

### Problem 2: "Cannot run Spring Boot application"

**Symptom:**
- Green arrow button is grayed out
- Right-click on main class shows no "Run" option

**Causes & Solutions:**

**Solution A: Spring Boot Plugin Not Recognized**
```
1. Check if pom.xml has spring-boot-maven-plugin
2. View → Tool Windows → Maven
3. Expand project → spring-boot
4. Double-click 'spring-boot:run'
```

**Solution B: Run Configuration Missing**
```
1. Run → Edit Configurations
2. Click '+' and select 'Spring Boot'
3. Fill in:
   - Name: Stock-Service
   - Main class: com.ankit.stockservice.StockServiceApplication
   - Module: stock-service
4. Click Apply and OK
5. Run button should now be active
```

---

### Problem 3: "Kafka connection failed" when running from IDE

**Symptom:**
- Error: "Failed to connect to localhost:9092"
- Error: "Bootstrap servers cannot be null"

**Causes & Solutions:**

**Solution A: Kafka Not Running**
```
1. Verify Kafka is running on localhost:9092
2. Open cmd and test: telnet localhost 9092
3. If connection refused, start Kafka first
```

**Solution B: Application Properties Not Loaded**
```
1. Verify application.yaml exists:
   - stock-service/src/main/resources/application.yaml
2. Run → Edit Configurations
3. Select the run configuration
4. Set VM options: -Dspring.config.location=classpath:application.yaml
5. Apply and run
```

**Solution C: Skip Kafka Startup (For Testing)**
```
Create a test profile in application-test.yaml:
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      auto-startup: false

Then run with: -Dspring.profiles.active=test
```

---

### Problem 4: "Module not specified" or classpath errors

**Symptom:**
- Error during compilation: "Module not specified"
- ClassNotFoundException at runtime from IDE

**Causes & Solutions:**

**Solution A: Working Directory Wrong**
```
1. Run → Edit Configurations
2. Check 'Working directory' field
3. Should be: $PROJECT_DIR$/stock-service
   or: $PROJECT_DIR$ (if running from parent)
4. Apply and run
```

**Solution B: Classpath Corrupted**
```
1. File → Invalidate Caches → Invalidate and Restart
2. Build → Clean
3. Build → Rebuild Project
4. Try running again
```

**Solution C: Parent POM Missing**
```
✅ We've fixed this! Parent pom.xml now exists at project root
1. Verify pom.xml file exists at: 
   C:\ANKIT\Java\IntelliJWorkspace\springboot-kafka-microservices\pom.xml
2. Reload Maven projects
3. Rebuild
```

---

### Problem 5: "Jackson ClassNotFoundException" in IDE but not in terminal

**Symptom:**
```
ERROR: ClassNotFoundException: com.fasterxml.jackson.databind.JavaType
```

**Causes:** Jackson dependency not resolved in IDE context

**Solutions:**

**Solution A: Update Maven Dependencies**
```
1. View → Tool Windows → Maven
2. Right-click root project
3. Select 'Update Project'
4. Check 'Force Update Snapshots/Releases'
5. Click OK
6. Wait for download to complete
```

**Solution B: Manually Add Dependency**
```
Verify pom.xml has:
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.21.1</version>
</dependency>

If not, add it, then reload Maven
```

**Solution C: Clear Local Maven Cache**
```
1. Close IntelliJ
2. Delete: C:\Users\[YourUsername]\.m2\repository\com\ankit
3. Delete: C:\Users\[YourUsername]\.m2\repository\com\fasterxml\jackson
4. Reopen IntelliJ - it will re-download
5. Reload Maven projects
```

---

### Problem 6: "Circular dependency detected" error

**Symptom:**
- Build error: "Circular dependency detected"
- Message mentions modules in cycle

**Causes:** Module A depends on B, which depends on A

**Solutions:**

**Correct Dependency Order:**
```
GOOD:
order-service → base-domains
stock-service → base-domains
email-service → base-domains
base-domains → (nothing)

BAD (Circular):
order-service → base-domains → order-service ❌
```

**Fix Steps:**
```
1. File → Project Structure → Modules
2. Select each module
3. Check 'Dependencies' tab
4. Remove any circular dependencies
5. Rebuild project
```

---

## 🔍 Verification Steps

After making changes, verify with this checklist:

### ✅ Project Structure
```
[ ] File → Project Structure opens without errors
[ ] Project SDK is set to Java 17
[ ] Language Level is 17
[ ] All 4 modules appear in Modules list:
    [ ] base-domains
    [ ] stock-service
    [ ] email-service
    [ ] order-service
```

### ✅ Maven Recognition
```
[ ] View → Tool Windows → Maven shows all modules
[ ] Maven can reload without errors
[ ] Maven can compile without errors
```

### ✅ Dependencies
```
[ ] No red squiggly lines in code
[ ] All imports resolve correctly
[ ] base-domains classes accessible from other modules
```

### ✅ Running
```
[ ] Can run stock-service from IDE
[ ] Can run email-service from IDE
[ ] Can run order-service from IDE
[ ] Services start without ClassNotFoundException
```

---

## 📋 Complete Refresh Procedure

If nothing else works, do a complete refresh:

### Step 1: Close IntelliJ
```bash
Close IntelliJ IDEA completely
```

### Step 2: Clear IntelliJ Cache
```bash
Remove-Item "C:\ANKIT\Java\IntelliJWorkspace\springboot-kafka-microservices\.idea\libraries" -Recurse -ErrorAction SilentlyContinue
Remove-Item "C:\ANKIT\Java\IntelliJWorkspace\springboot-kafka-microservices\.idea\shelf" -Recurse -ErrorAction SilentlyContinue
```

### Step 3: Clear Maven Cache (specific modules only)
```bash
Remove-Item "C:\Users\[YourUsername]\.m2\repository\com\ankit" -Recurse
```

### Step 4: Reopen Project
```bash
1. Open IntelliJ
2. Open project: springboot-kafka-microservices
3. Wait for indexing to complete (watch bottom status bar)
```

### Step 5: Reload Maven
```bash
View → Tool Windows → Maven
Right-click root project → Reload Projects
```

### Step 6: Rebuild
```bash
Build → Rebuild Project
Wait for "Build completed successfully"
```

---

## 🎯 Expected Behavior After Fix

### In Maven Tool Window
```
✅ springboot-kafka-microservices [root]
  ✅ base-domains
  ✅ stock-service
  ✅ email-service
  ✅ order-service
```

### In Project Structure
```
✅ All 4 modules listed
✅ Dependencies properly linked
✅ No circular dependencies
✅ Java 17 SDK configured
```

### In Editor
```
✅ No red error squiggles
✅ All imports resolve
✅ OrderEvent, Order classes accessible
✅ Jackson classes accessible
```

### Running
```
✅ Can right-click main class → Run
✅ Services start without errors
✅ Can post to endpoints
✅ Messages appear in logs
```

---

## 🆘 Still Not Working?

If you've followed all steps and it still doesn't work:

### Check 1: Java Version
```bash
Open terminal:
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
java -version

Should show: "Java 17.x.x"
If not, update JAVA_HOME environment variable
```

### Check 2: Maven Version
```bash
In project:
cd stock-service
.\mvnw.cmd -version

Should show Maven 3.9+
```

### Check 3: Rebuild from Command Line
```bash
If command line build works but IDE doesn't:
This confirms it's an IDE configuration issue, not code issue

Try:
1. File → Invalidate Caches → Invalidate and Restart
2. Or try newer IntelliJ version
3. Or use command line only
```

### Check 4: Project Type
```bash
Verify pom.xml exists at:
C:\ANKIT\Java\IntelliJWorkspace\springboot-kafka-microservices\pom.xml

If not, the parent POM fix wasn't applied
```

---

## ✅ Success Criteria

You've fixed the issue when:

1. ✅ Maven tool window shows all 4 modules
2. ✅ No red error squiggles in any file
3. ✅ Can right-click StockServiceApplication → Run
4. ✅ Service starts from IDE: "Tomcat started on port 8081"
5. ✅ Can post to /api/v1/orders endpoint
6. ✅ Messages appear in console logs

---

**Good luck! Follow the quick fix first, and escalate through detailed troubleshooting if needed.**

