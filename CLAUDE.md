# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a parent repository that only aggregates microservices as git submodules. There is no root Gradle build.

- `CommentService/`: comment microservice (Gradle project `comment`, base package `br.com.manoel.comment`)
- `ModerationService/`: moderation microservice (Gradle project `moderation`, base package `br.com.manoel.moderation`)

Each submodule is its own GitHub repository with its own history. Commit service code inside the submodule first, then commit the updated submodule pointer in this repository. Push the submodule before the parent, otherwise the pointer references a commit nobody else can fetch.

After cloning: `git submodule update --init`

## Commands

Run these from inside a service directory, using that service's own wrapper:

```bash
./gradlew build                                   # compile, test and package
./gradlew bootRun                                 # run the service
./gradlew test                                    # all tests
./gradlew test --tests 'CommentApplicationTests'  # one test class
./gradlew test --tests 'CommentApplicationTests.contextLoads'  # one test method
```

No linter or formatter is configured.

## Architecture

Both services are currently bare Spring Initializr skeletons (application class plus a `contextLoads` test) with identical dependencies: Spring Boot 4, Java 25 (Gradle toolchain), Spring Web MVC, Spring Data JPA, H2 and Lombok. No communication between them is implemented yet.

- Neither service sets `server.port`, so both default to 8080 and cannot run at the same time without overriding it, e.g. `./gradlew bootRun --args='--server.port=8081'`.
- No datasource is configured, so each service uses its own auto-configured in-memory H2 database and loses its data on restart.
- Spring Boot 4 uses per-technology starters: `spring-boot-starter-webmvc` (not `-web`), with matching test starters such as `spring-boot-starter-webmvc-test` and `spring-boot-starter-data-jpa-test`, instead of a single `spring-boot-starter-test`.
