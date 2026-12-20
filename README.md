# BootUp IntelliJ IDEA Plugin

An IntelliJ IDEA plugin to generate Spring Boot applications using sbgen CLI.

## Requirements

- IntelliJ IDEA 2025.1 or later
- Java 21

## Build & Run

```bash
./gradlew build          # Compile and build
./gradlew runIde         # Launch IntelliJ sandbox with plugin loaded
./gradlew buildPlugin    # Build distributable plugin ZIP
./gradlew verifyPlugin   # Verify IDE compatibility
./gradlew test           # Run tests
./gradlew clean          # Clean build outputs
```
