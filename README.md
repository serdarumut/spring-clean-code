# spring-clean-code

[Türkçe](README.tr.md)

A lean Clean Code skill for Claude Code, built for Java and Spring Boot projects.

## Why this skill?

- **Lean:** about 80 lines of rules, no long explanations. Examples live in a separate file that is read only when needed.
- **Scoped:** it activates only when Claude works on Java or build files (`*.java`, `pom.xml`, `build.gradle`). In other projects it stays out of the way.
- **Zero cost until needed:** thanks to the `paths` setting, the skill is not even listed until Claude reads a matching file, so it uses no tokens in non-Java projects or sessions. Verified in testing with a project-level install: in a Python project it never appeared; in a Java project it appeared right after the first `.java` file was read.
- **Practical:** classic Clean Code rules plus concrete Java, Spring Boot and Docker practices.

## What it covers

- Names, functions, comments, classes and objects
- Java: records, Optional, null handling, exceptions, logging
- Spring Boot: constructor injection, DTOs, validation, central error handling, transactions, configuration
- Tests: JUnit 5, AssertJ, Mockito, slice tests
- Docker: dependency layer caching, multi-stage builds, non-root user
- "Don't overdo it": no needless interfaces, patterns or layers
- Review mode: issues listed by severity as `[high|medium|low] file:line — rule — fix`

## Installation

**For all your projects (user level, recommended):**
```bash
git clone https://github.com/serdarumut/spring-clean-code.git
mkdir -p ~/.claude/skills
cp -r spring-clean-code/skills/spring-clean-code ~/.claude/skills/
```

**For a single project (project level):**
```bash
git clone https://github.com/serdarumut/spring-clean-code.git
mkdir -p your-project/.claude/skills
cp -r spring-clean-code/skills/spring-clean-code your-project/.claude/skills/
```
Commit `.claude/skills` to share it with your team. Note: inside the project folder, Claude may also come across `SKILL.md` as a regular file while exploring the code. This is harmless, but the user-level install keeps it cleaner.

## Usage

- **Automatic:** work on a Java or Spring Boot project as usual. The skill becomes available as soon as Claude reads or edits a matching file, and Claude loads it when the task fits.
- **Manual:** type `/spring-clean-code` followed by your request:
  ```
  /spring-clean-code add an update endpoint to ProductController
  /spring-clean-code review ProductService
  ```
  Because of `paths`, this command is hidden at the very start of a session, until Claude has read a Java or build file. If it is not there yet, start with a plain request such as "review ProductService".

### Manual only

If you want the skill to run only when you call it, replace the `paths` block in the frontmatter of `SKILL.md` with `disable-model-invocation: true`:
```yaml
---
name: spring-clean-code
description: ...
disable-model-invocation: true
---
```
The command is then always available and Claude never loads the skill on its own. Its description is not loaded into the context either, so it still costs nothing until you call it. Don't keep `paths` together with `disable-model-invocation`: the command would stay hidden until a Java file is read.

## With vs. without the skill

**Method:** four tasks on a small Spring Boot project. Each task ran twice without the skill and twice with it, every time in a fresh copy of the project. The results were scored against checklists written before the runs.

| Task | Check | Without | With |
|---|---|---|---|
| REST API | Pagination on the list endpoint | 0/2 | 2/2 |
| REST API | Central error handling with a controller advice | 0/2 | 2/2 |
| REST API | Field-level validation errors | 0/2 | 2/2 |
| REST API | Comments that only repeat the code | 1/2 | 0/2 |
| Code review | Planted issues found (out of 8) | 7 and 7 | 8 and 8 |
| Code review | Issues labeled by severity | 0/2 | 2/2 |
| Dockerfile | Multi-stage, dependencies first, pinned versions, non-root user, .dockerignore | 2/2 | 2/2 |
| Dockerfile | Executable jar | 2/2 (patched in the Dockerfile) | 2/2 (fixed in pom.xml) |
| Unit tests | JUnit 5, AssertJ, Mockito, no full application context | 2/2 | 2/2 |
| Unit tests | Test names in the shouldX_whenY format | 0/2 | 2/2 |

### Real output: error handling and pagination

Without the skill:
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ProductNotFoundException extends RuntimeException {

    public ProductNotFoundException(Long id) {
        super("Product not found: " + id);
    }
}

@GetMapping
public List<ProductResponse> findAll() {
    return productService.findAll();
}
```

With the skill:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ProblemDetail handleProductNotFound(ProductNotFoundException exception) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, exception.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidationFailure(MethodArgumentNotValidException exception) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Request validation failed");
        problem.setProperty("errors", fieldErrors(exception));
        return problem;
    }
    // ...
}

@GetMapping
public PageResponse<ProductResponse> getAll(@PageableDefault(size = DEFAULT_PAGE_SIZE) Pageable pageable) {
    return PageResponse.from(productService.getAll(pageable));
}
```

### Real output: review mode

Two lines from a review with the skill:
```
[high] ProductController.java:25 — entity used as request body — any client can send id and viewCount. With an existing id, save() overwrites that product instead of creating a new one. Fix: accept a CreateProductRequest record (only name and price) and build the entity in the service.
[medium] ProductService.java:22 — boolean flag parameter — save(product, boolean applyDiscount) hides two behaviours, and the controller always passes true. Fix: create without the flag and move the discount into a named method, e.g. Product.applyBulkDiscount() or a PricingPolicy.
```

### Honest notes

- The code without the skill was good too. Constructor injection, record DTOs, `@Valid`, 201 Created, read-only transactions and `orElseThrow` were there in every API run. Reviews without the skill also found real bugs we had not planted, such as lost view-count updates under concurrent requests and unrounded discounted prices.
- The skill's value is **consistency**: decisions you want applied the same way every time.
- Unit tests: no real difference in quality, only in naming style. Without the skill, Dockerfiles sometimes used extra build-cache techniques that the skill does not ask for.
- Cost: from roughly the same up to about 25% more per task.
- Small sample: two runs per condition, one model. This is not a benchmark, and results can vary.

## Structure

```
skills/spring-clean-code/
├── SKILL.md                 # rules, loaded when the skill activates
└── references/
    └── examples.md          # before/after examples, read only when needed
```

## Credits

The rules are based on *Clean Code: A Handbook of Agile Software Craftsmanship* by Robert C. Martin, summarized in our own words and extended with Java, Spring Boot and Docker practices. This project is not affiliated with or endorsed by the author or the publisher.

Author: [@serdarumut](https://github.com/serdarumut)

## License

[MIT](LICENSE)
