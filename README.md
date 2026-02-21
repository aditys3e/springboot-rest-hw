# Demo Spring Boot Application

Minimal Spring Boot application with one REST endpoint.

Run locally with Maven:

```bash
mvn -U clean package
mvn spring-boot:run
```

Or build and run the jar:

```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

Endpoint:

- `GET /hello` returns JSON `{ "message": "Hello, world!" }`
