# spring-cloud-stream-kafka
 
An event-driven **source → processor → sink** pipeline built with
[Spring Cloud Stream](https://spring.io/projects/spring-cloud-stream), Apache
Kafka, and MongoDB. Each stage is an independent Spring Boot application wired
together purely through Kafka topics using Spring Cloud Function bindings.
 
A `User` record flows through the pipeline and is marked at each stage:
 
```
 source                         processor                        sink
┌────────────┐   sourceTopic   ┌──────────────┐  processedTopic ┌──────────────┐
│ generate   │ ───────────────▶│ set          │ ───────────────▶│ save to      │
│ random     │                 │ isProcessed  │                 │ MongoDB      │
│ User       │                 │ = true       │                 │ (isSaved=true)│
└────────────┘                 └──────────────┘                 └──────────────┘
```
 
## Modules
 
| Module | Spring Cloud Function | Role |
|--------|----------------------|------|
| `source` | `Supplier<User> source()` | Generates a `User` with an auto-incrementing `id` (`isProcessed=false`, `isSaved=false`) and publishes it to **sourceTopic**. |
| `processor` | `Function<User,User> process()` | Consumes from **sourceTopic**, sets `isProcessed=true`, and publishes the result to **processedTopic**. |
| `sink` | `Consumer<String> consumeData()` | Consumes from **processedTopic**, deserializes the JSON into a `User` (Jackson), and persists it to MongoDB via Spring Data; `PersistService` sets `isSaved=true` on save. |
 
### Topic flow
 
```
sourceTopic  ──▶  processedTopic  ──▶  MongoDB (database: regDB)
```
 
The binding names follow Spring Cloud Stream's functional convention:
`source-out-0`, `process-in-0` / `process-out-0`, and `consumeData-in-0`.
 
## Tech stack
 
- Java 11
- Spring Boot 2.6.3
- Spring Cloud 2021.0.1 (Spring Cloud Stream + Kafka binder, Spring Cloud Function)
- Apache Kafka
- MongoDB (Spring Data MongoDB)
- Gradle multi-module (Gradle wrapper included)
- log4j 1.2.17 for logging
## Prerequisites
 
- JDK 11+
- A Kafka broker reachable on `localhost:9092` (the default binder address)
- MongoDB running on `localhost:27017` (used by the `sink`)
Quick local infrastructure with Docker:
 
```bash
# Kafka
docker run -p 9092:9092 apache/kafka:latest
 
# MongoDB
docker run -p 27017:27017 mongo:latest
```
 
## Configuration
 
Defined per module in `src/main/resources/application.yml`:
 
- **source** → `spring.cloud.function.definition: source`, binding `source-out-0` → `sourceTopic`
- **processor** → `spring.cloud.function.definition: process`, `process-in-0` → `sourceTopic`, `process-out-0` → `processedTopic`
- **sink** → `spring.cloud.function.definition: consumeData`, `consumeData-in-0` → `processedTopic`, MongoDB `host: localhost:27017`, `database: regDB`
## Build
 
From the project root:
 
```bash
./gradlew build
```
 
## Run
 
Start Kafka and MongoDB first, then launch each module in its own terminal:
 
```bash
./gradlew :source:bootRun
./gradlew :processor:bootRun
./gradlew :sink:bootRun
```
 
The `source` prints each generated user to the console; the `sink` logs each
user successfully saved to MongoDB. You can verify persistence by querying the
`regDB` database:
 
```bash
mongosh
use regDB
db.user.find()
```
 
## Project layout
 
```
spring-cloud-stream-kafka/
├── source/        # Supplier: produces User -> sourceTopic
├── processor/     # Function: sourceTopic -> processedTopic (marks processed)
├── sink/          # Consumer: processedTopic -> MongoDB (marks saved)
├── build.gradle   # root build
├── settings.gradle
└── gradlew        # Gradle wrapper
```
 
## What this project demonstrates
 
- Composing an event-driven system from small, independently deployable Spring Boot services
- Spring Cloud Stream's functional model (`Supplier` / `Function` / `Consumer`) over Kafka
- Topic-to-topic data flow with a stateful field (`isProcessed`, `isSaved`) tracked across stages
- Persisting streamed messages to MongoDB with Spring Data
## License
 
TODO: add a license (e.g. MIT) if you want others to reuse this.
 
