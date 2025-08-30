# Testing Guide

## Overview
This guide covers how to run tests, interpret results, and understand our testing strategy for the Playlist Manager application.

## Running Tests

### Command Line
```bash
# Run all tests
./gradlew test

# Run tests with coverage report
./gradlew test jacocoTestReport

# Run specific test class
./gradlew test --tests "*SongAPITest*"

# Run specific test method
./gradlew test --tests "*SongAPITest.adding a new song increases song count*"
```

### IDE (IntelliJ)
1. Right-click on the test directory
2. Select "Run tests with coverage"
3. Or use the Gradle tool window to run tasks

# Test Structure

## Test Classes

* SongAPITest: Tests for SongAPI functionality
* PlaylistAPITest: Tests for PlaylistAPI functionality
* PlaylistSongAPITest: Tests for PlaylistSongAPI functionality
* UserInputTest: Tests for utility functions

## Test Organisation

Tests follow the Arrange-Act-Assert pattern:

```kotlin
@Test
fun `test name describes behavior`() {
    // Arrange - set up test data
    val expectedValue = 5
    
    // Act - perform the action being tested
    val actualValue = systemUnderTest.doSomething()
    
    // Assert - verify the result
    assertEquals(expectedValue, actualValue)
}
```

# Understanding Test Results
## Reading Test Reports

After running tests, view the HTML report at:

```bash
build/reports/tests/test/index.html
```

The report shows:
* ✅ Passing tests (green)
* ❌ Failing tests (red)
* ⏩ Skipped tests (yellow)
* Test duration and success percentage

### Code Coverage Reports

JaCoCo generates coverage reports at: 

```bash
build/reports/jacoco/test/html/index.html
```

### Coverage Metrics

* 🟢 Green: Fully covered code
* 🟡 Yellow: Partially covered code
* 🔴 Red: Not covered code

## Writing Tests
### Best Practices

* Test one thing per test method
* Use descriptive test names
* Test both success and failure cases
* Keep tests independent and repeatable
* Use appropriate assertions

### Example Test

```kotlin
@Test
fun `adding a song to empty collection increases count from 0 to 1`() {
    // Arrange
    val emptySongAPI = SongAPI()
    val newSong = Song(0, "Test Song", "Test Artist", "3:30")
    
    // Act
    emptySongAPI.addSong(newSong)
    
    // Assert
    assertEquals(1, emptySongAPI.listSongs().size)
}
```

## Troubleshooting Test Issues

### Common Problems

* Tests pass locally but fail on CI: Check for environment differences
* Intermittent test failures: Look for race conditions or timing issues
* Low coverage: Identify untested code paths

### Getting help

If you encounter test issues:

* Check the test output for specific error messages
* Ensure all dependencies are correctly installed
* Review the [[API Documentation]] for correct usage

















