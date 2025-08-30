# Installation Guide

## System Requirements
- **Java JDK**: Version 17 or later
- **Operating System**: Windows, macOS, or Linux
- **Memory**: Minimum 512MB RAM
- **Storage**: 50MB available space

## Installation Methods

### Method 1: Using Gradle Wrapper (Recommended)
```bash
# Clone the repository
git clone https://github.com/katesssu/REPEATSoftwareDevTools.git
cd REPEATSoftwareDevTools

# Build the project
./gradlew build

# Run the application
./gradlew run
```
### Method 2: Using IntelliJ IDEA
* Open IntelliJ IDEA
* Select File → Open
* Navigate to your project folder
* Select the build.gradle.kts file
* Click Open as Project
* Wait for Gradle to import dependencies
* Run Main.kt from src/main/kotlin/utils/

### Method 3: Using Pre-built JAR
```bash
# Download the latest JAR file from Releases
java -jar playlist-manager.jar
```

## Verification
Verify your installation:

```bash
# Check Java version
java -version

# Verify build works
./gradlew build --console=plain

# Run tests to confirm everything works
./gradlew test
```

## Troubleshooting Installation
### Common Issues

* Java Not Found: Install JDK 17 from [Adoptium](https://adoptium.net/)
* Gradle Permission Issues: Run chmod +x gradlew
* Build Failures: Check internet connection for dependencies

## Next Steps
After installation, see:

* [[Adding-Songs]] - How to add songs to your library
* [[Creating-Playlists]] - How to create playlists
* [[User-Guide]] - Complete user manual
