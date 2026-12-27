# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a parent repository that only aggregates microservices as git submodules. There is no root Gradle build.

- `CommentService/`: comment microservice (Gradle project `comment`, base package `br.com.manoel.comment`)
- `ModerationService/`: moderation microservice (Gradle project `moderation`, base package `br.com.manoel.moderation`)

Each submodule is its own GitHub repository with its own history. Commit service code inside the submodule first, then commit the updated submodule pointer in this repository. Push the submodule before the parent, otherwise the pointer references a commit nobody else can fetch.

After cloning: `git submodule update --init`

### Day-to-day submodule precautions

- `git submodule update` leaves submodules in detached HEAD. Run `git switch main` inside the submodule before changing code, otherwise new commits do not belong to any branch.
- Always push the service first, then the parent. To make Git refuse a parent push while submodule commits are unpushed, run this once per clone, from the root: `git config push.recurseSubmodules check`.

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

Both services use Spring Boot 4, Java 25 (Gradle toolchain), Spring Web MVC, Spring Data JPA, H2 and Lombok. The only tests so far are the generated `contextLoads` ones.

| Service | Port | Base path | Database |
|---|---|---|---|
| CommentService | 8081 | `/api/v1/comments` | H2 file at `~/comment-db`, survives restarts |
| ModerationService | 8082 | `/api/v1/moderation` | None configured (auto-configured in-memory H2), stores nothing |

### Comment creation flow

`POST /api/v1/comments` calls ModerationService synchronously, so both services must be running to create a comment. ModerationService checks the text against a hardcoded list of forbidden words and returns `approved` and `reason`. Approved comments are saved; rejected ones are not persisted and surface as `CommentRejectedException`.

### Moderation client (CommentService, `api/client`)

- `ModerationClientImpl` is a hand-written `RestClient` implementation of `ModerationClient`. Do not also register an `HttpServiceProxyFactory` proxy for that interface: a bean named `moderationClient` wins injection by parameter name, and fails because the interface has no `@HttpExchange` annotations.
- `ModerationClientFactory` holds the full base URL, including `/api/v1/moderation`, so the client must not append the path. It also sets 5s connect and read timeouts.
- Error responses (4xx/5xx) from ModerationService become `CommentServiceBadGatwayException`. Timeouts and refused connections never reach that status handler; `RestClient` throws `ResourceAccessException`, and `ApiExceptionHandler` matches on its cause.

### Error responses

`ApiExceptionHandler` maps exceptions to `ProblemDetail`: 422 comment rejected, 404 comment not found, 502 ModerationService returned an error, 504 ModerationService timed out or is unreachable. Throw a dedicated exception from the service layer and map it there instead of choosing the status in the controller.

### Spring Boot 4 starters

Spring Boot 4 uses per-technology starters: `spring-boot-starter-webmvc` (not `-web`) and `spring-boot-starter-restclient` (needed for `RestClient.Builder`), with matching test starters such as `spring-boot-starter-webmvc-test` and `spring-boot-starter-data-jpa-test`, instead of a single `spring-boot-starter-test`.
