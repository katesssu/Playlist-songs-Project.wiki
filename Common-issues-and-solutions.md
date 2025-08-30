# Troubleshooting Guide

## Common Issues and Solutions

### Application Won't Start

**Problem**: Error running application
```bash
# Possible error messages
"Command not found: ./gradlew"
"Java not found"
"Permission denied"
```

### Solutions:

* Make gradlew executable:
```bash
chmod +x gradlew
```
* Install Java JDK 17:
```bash
# Ubuntu/Debian
sudo apt install openjdk-17-jdk

# macOS with Homebrew
brew install openjdk@17

# Windows: Download from adoptium.net
```
* Verify Java installation:

```bash
java -version
# Should show Java 17 or later
```

## Build Failures
### Problem: ./gradlew build fails

```bash
# Common build errors
"Could not resolve dependencies"
"Gradle version issues"
"Compilation errors"
```

### Solutions:
* Refresh dependencies:

```bash
./gradlew build --refresh-dependencies
```

* Clean and rebuild:
```bash
./gradlew clean build
```

* Check internet connection for dependency download

### Menu Options Not Working
Problem: Menu selection doesn't respond correctly
Solutions:

* Ensure you're entering numbers (1, 2, 3, etc.)
* Check for typo in input
* Restart application if menu becomes unresponsive

### Data Loss Between Sessions
Problem: Songs/playlists disappear after closing app

Explanation: This is expected behavior - data is stored in memory only

Solutions:

* Export data before closing (see [[Import-Export]])
* Use the application for single sessions
* Wait for persistent storage implementation

## Performance Issues
### Slow Response Times
Problem: Application feels slow or unresponsive

Solutions:
* Check system resources (memory, CPU)
* Limit collection size (current version optimized for <1000 items)
* Close other memory-intensive applications

## High Memory Usage
Problem: Application using too much memory

Solutions:

* Increase JVM memory limit:
```bash
./gradlew run -Dorg.gradle.jvmargs="-Xmx2g"
```
* Reduce collection size
* Restart application periodically

## Input/Output Issues
### Input Not Accepted
Problem: Application doesn't accept keyboard input

Solutions:

* Ensure terminal supports standard input
* Try different terminal emulator
* Check for stuck processes

### Garbled Output
Problem: Text display is corrupted or misformatted

Solutions:

* Check terminal encoding (use UTF-8)
* Resize terminal window
* Use standard terminal emulators

## Testing Issues
### Tests Failing
Problem: ./gradlew test shows failures

Solutions:

* Run tests with more detail:
```bash
./gradlew test --info
```

* Check test reports:
```bash
open build/reports/tests/test/index.html
```

* Ensure all dependencies are available

### Coverage Reports Missing
Problem: JaCoCo reports not generating

Solutions:

* Run with coverage specifically:
```bash
./gradlew jacocoTestReport
```

* Check report location:
```text
build/reports/jacoco/test/html/index.html
```

## Platform-Specific Issues
### Windows Issues

* Gradle permissions: Run in PowerShell as Administrator
* Line endings: Use WSL for better compatibility
* Path issues: Use absolute paths if needed

### macOS Issues

* Java installation: Use Homebrew for easiest management
* Permission issues: Check Gatekeeper settings

### Linux Issues

* Dependency missing: Install required system libraries
* Memory limits: Adjust system limits if needed

## Getting Help
### Before Asking for Help

* Check this troubleshooting guide
* Search existing GitHub issues
* Verify Java version and environment

### When Creating Issue Reports
Include:

* Operating system and version
* Java version (java -version)
* Exact error messages
* Steps to reproduce the issue
* What you've already tried

## Emergency Recovery
If all else fails:

* Delete build directory and rebuild
* Clone fresh repository copy
* Check system requirements again