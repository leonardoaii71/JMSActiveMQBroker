
A Spring Boot application that embeds an Apache ActiveMQ broker, publishes sensor-style JSON messages through a REST endpoint, and forwards them to Pusher and JMS consumers.

## Features

- Embedded ActiveMQ broker on TCP port `61616`
- Spring JMS integration
- JSON message serialization
- REST-based message publishing
- Pusher integration
- Docker and Docker Compose support
- KahaDB message persistence files

## Technology

- Java
- Spring Boot 2.3.1
- Apache ActiveMQ
- Gradle
- Jackson
- Pusher
- Docker

## Requirements

- Java 8 or newer
- Docker and Docker Compose, for containerized deployment
- Internet access for Pusher and Gradle dependencies

## Run Locally

Build and start the application:

```bash
./gradlew bootRun
```

On Windows:

```powershell
gradlew.bat bootRun
```

The application starts at:

```text
http://localhost:8080
```

The embedded ActiveMQ broker listens on:

```text
tcp://localhost:61616
```

## Publish a Message

Send an HTTP request to the publishing endpoint:

```bash
curl http://localhost:8080/rest/publish/test
```

The `message` path variable is currently ignored; the producer sends a `EndPointMessage` containing:

- Timestamp
- Device ID: `1`
- Temperature: `9.3`
- Humidity: `5.5`

The message is published to the `notificacion_sensores` topic. The consumer forwards it to the Pusher channel `my-channel` as `new-message`.

## Run with Docker

Build the application JAR first:

```bash
./gradlew bootJar
```

Build and run the Docker image:

```bash
docker build -t jms-active-mq .
docker run --rm -p 8080:8080 -p 61616:61616 jms-active-mq
```

## Run the Demo Environment

The Compose configuration starts the broker and related demo services:

```bash
docker compose up
```

Available services include:

| Service | Description | Port |
|---|---|---|
| Broker | Embedded Spring Boot/ActiveMQ broker | `8080`, `61616` |
| Producer | Demo message producer | `8001` |
| Producer 2 | Demo sensor producer | `8002` |
| Frontend | Dashboard interface | `8080` |

Stop the environment:

```bash
docker compose down
```

## Notes

- The application uses publish-subscribe messaging configured by `spring.jms.pub-sub-domain=true`.
- Broker persistence data is stored under `activemq-data/localhost/KahaDB`.
- The embedded broker starts after the Spring application context starts.
- Pusher credentials are currently embedded in `JmsActiveMqApplication`. For real deployments, replace them with environment variables or Spring configuration rather than committing credentials to source control.

