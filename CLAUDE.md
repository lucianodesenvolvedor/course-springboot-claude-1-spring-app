# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A course application (`com.marketinginapp.course.cloud.springboot`) built on Spring Boot 4.2.0, Java 25 and Maven. It is still a skeleton: the application class, a context-load test and empty layer packages. The user communicates in Portuguese.

## Commands

Use the Maven wrapper (`./mvnw` in Bash, `.\mvnw.cmd` in PowerShell).

```bash
./mvnw spring-boot:run                               # run on port 8080
./mvnw compile                                       # compile; a running app restarts via DevTools
./mvnw test                                          # all tests
./mvnw test -Dtest=ApplicationTests                  # one test class
./mvnw test -Dtest=ApplicationTests#contextLoads     # one test method
./mvnw clean package                                 # build the jar into target/
```

No linter or formatter is configured. Java sources are indented with tabs.

With the app running:

- Swagger UI: http://localhost:8080/swagger-ui.html (OpenAPI JSON at `/v3/api-docs`)
- Actuator: `/actuator/health` and `/actuator/info` (the only exposed endpoints; they also appear in Swagger UI through `springdoc.show-actuator`)

## Architecture

Everything lives under the root package of `Application`, so component scanning picks it up without extra configuration. The code is organized by layer, one package each: `controllers`, `services`, `repositories`, `entities` and `models`. Each currently holds only a `package-info.java`; follow that pattern when adding a new empty package.

There is no persistence dependency yet (no Spring Data, JPA or database driver), so `entities` and `repositories` need those added to `pom.xml` before they can be used.

## Spring Boot 4 differences

Examples written for Spring Boot 3 often do not compile here:

- The web starter is `spring-boot-starter-webmvc`, and each starter has a matching `-test` starter.
- Test annotations moved to per-module packages, for example `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`.
- Use `@MockitoBean` instead of the removed `@MockBean`.
- Jackson 3 is the default, under the `tools.jackson` packages (annotations remain in `com.fasterxml.jackson.annotation`).
