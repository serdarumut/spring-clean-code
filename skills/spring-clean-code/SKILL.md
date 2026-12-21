---
name: spring-clean-code
description: Clean Code rules (Robert C. Martin) for Java and Spring Boot. Use when writing, refactoring or reviewing Java code, Spring Boot projects or their Dockerfiles.
paths:
  - "**/*.java"
  - "**/pom.xml"
  - "**/build.gradle"
  - "**/build.gradle.kts"
---

# Spring Clean Code

## How to apply
- Before writing: read neighboring code and match its style. Project conventions win over these rules.
- After writing: check the code once against these rules.
- On conflict: correctness first, then readability. Don't refactor unrelated code unless asked.
- Unsure how to apply a rule? See `references/examples.md`.

## Don't overdo it
- No interface for a class with a single implementation, unless the project requires it.
- No design pattern or extra layer without a real need.
- Don't split simple code into tiny methods just to make it shorter.

## Names
- Reveal intent. No abbreviations, single letters (except loop counters) or prefixes (m_, str, IService).
- Classes are nouns, methods are verbs. One word per concept (not get/fetch/retrieve mixed).
- Replace magic numbers and strings with named constants or enums.

## Functions
- Small (aim for 20 lines or less), one job, one level of abstraction.
- Parameters: 0–2 ideal, 3 max. Group related ones into an object or DTO.
- No boolean flag parameters: split into two methods.
- No hidden side effects: the name says everything the method does.
- Command-query separation: queries never change state. A command may return the result of its change (e.g. the created DTO).
- Throw exceptions, don't return error codes. No duplicated logic.
- Replace long switch/if-else chains on type with polymorphism.

## Comments
- Make the code explain itself. Comment only the *why*, warnings, legal text and public API Javadoc.
- No commented-out code, no comments that repeat the code, no changelog comments.

## Classes and objects
- One responsibility (describable without "and"), high cohesion.
- Objects hide data and expose behavior. DTOs are plain data. Don't mix the two.
- Law of Demeter: avoid chains like a.getB().getC().doX().

## Java
- Records for DTOs. `final` for fields that don't change.
- Optional only as a return type, never as a field or parameter.
- Never return or pass null: use empty collections, Optional or a special-case object.
- Unchecked exceptions with context: what failed and why. No empty catch blocks. Catch `Exception` only in a top-level fallback handler.
- SLF4J logger, never System.out or printStackTrace.
- Prefer a plain loop when a stream chain stops being readable.

## Spring Boot
- Constructor injection with final fields, no field @Autowired. Lombok @RequiredArgsConstructor is fine if the project uses Lombok.
- Thin controller, logic in service, data access in repository.
- Never expose entities in the API: use request and response DTOs.
- Services return DTOs. Entities stay inside the service layer.
- Validate input with @Valid and Bean Validation. Central error handling with @RestControllerAdvice.
- Correct HTTP status codes (201 on create, 404 when not found).
- Paginate list endpoints that can grow without bound. Return a page DTO, not Spring's Page itself.
- @Transactional on service methods, readOnly = true for queries. Never on controllers.
- @ConfigurationProperties instead of scattered @Value.
- Wrap third-party clients and their exceptions behind your own class.

## Tests
- JUnit 5, AssertJ, Mockito. Slice tests (@WebMvcTest, @DataJpaTest) over @SpringBootTest where possible.
- One concept per test, given/when/then, descriptive names (shouldX_whenY).
- Fast, independent, repeatable, self-validating.

## Docker (only if the project uses it)
- Copy pom.xml / build files first and download dependencies, then copy the source, so the dependency layer stays cached.
- Multi-stage build: build with JDK, run on a JRE-only image.
- Check that the build produces an executable jar: pom.xml needs spring-boot-maven-plugin in <build>. If it is missing, add it or call its repackage goal.
- Add .dockerignore (target/, build/, .git, .idea).
- Pin base image versions, never `latest`.
- Run as a non-root user.
- No secrets in the image: read config from environment variables.

## Review mode
When asked to review: list only real issues, most important first, one line each as `[high|medium|low] file:line — rule — fix`.
- high: likely bug or security risk. medium: hurts readability or maintenance. low: minor style.
No praise, don't rewrite whole files. If the code is clean, say so in one line.
