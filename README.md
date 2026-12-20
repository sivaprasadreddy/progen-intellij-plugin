# Progen IntelliJ IDEA Plugin

An IntelliJ IDEA plugin to generate Spring Boot applications using the [progen](https://github.com/sivaprasadreddy/progen) CLI.

## Requirements

- IntelliJ IDEA 2025.1 or later
- Java 21

## Usage

1. Install [Progen](https://github.com/sivaprasadreddy/progen): `go install github.com/sivaprasadreddy/progen/cmd/progen@latest`
   (or download a binary from the [releases](https://github.com/sivaprasadreddy/progen/releases)).
2. **File | New | Project...** (or **File | New | Module...**) and pick **Progen**.
3. On the first page choose the project name and location (an existing, non-empty folder is reported right away),
   the group/artifact IDs, version, package, build tool and task runner (mise or Taskfile).
   The Progen executable is detected from `PATH`, `~/go/bin`, `/opt/homebrew/bin` and `/usr/local/bin`; you can also browse to it.
   Its version is shown once it is recognized.
4. On the next page choose the persistence (Spring Data JPA, JdbcClient, jOOQ), database and migrations,
   the frontend (REST API, Thymeleaf, JTE, Angular, React, Vue) with HTMX/Shadleaf, features (Spring Cloud AWS, Email,
   RabbitMQ, Redis Caching, OpenTelemetry, Axelix, Kubernetes manifests) and Spring AI chat models.

The plugin runs `progen -c <config>`, copies the generated project into the chosen directory and imports it as a Maven or Gradle project.

## Build & Run

```bash
./gradlew build          # Compile and build
./gradlew runIde         # Launch IntelliJ sandbox with plugin loaded
./gradlew buildPlugin    # Build distributable plugin ZIP
./gradlew verifyPlugin   # Verify IDE compatibility
./gradlew test           # Run tests
./gradlew clean          # Clean build outputs
```
