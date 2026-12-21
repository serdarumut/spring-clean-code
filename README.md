# spring-clean-code

[Türkçe](README.tr.md)

A lean Clean Code skill for Claude Code, built for Java and Spring Boot projects.

## Why this skill?

- **Lean:** about 80 lines of rules, no long explanations. Examples live in a separate file that is read only when needed.
- **Scoped:** it activates only when Claude works on Java or build files (`*.java`, `pom.xml`, `build.gradle`). In other projects it stays out of the way.
- **Zero cost until needed:** thanks to the `paths` setting, the skill is not even listed until Claude reads a matching file, so it uses no tokens in non-Java projects or sessions. Verified in testing: in a Python project it never appeared; in a Java project it appeared right after the first `.java` file was read.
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

- **Automatic:** work on a Java or Spring Boot project as usual. The skill loads when Claude reads or edits matching files.
- **Manual:** type `/spring-clean-code` followed by your request:
  ```
  /spring-clean-code add an update endpoint to ProductController
  /spring-clean-code review ProductService
  ```

### Manual only

If you want the skill to run only when you call it, add this line to the frontmatter of `SKILL.md`:
```yaml
disable-model-invocation: true
```

## With vs. without the skill

We gave Claude the same task twice in a small Spring Boot project: *"Add a REST API for products: create, get by id, list all, and update."*

To be fair: the code without the skill was already good. Constructor injection, record DTOs, `@Valid`, 201 Created, read-only transactions and `orElseThrow` were there in both versions. Current models already know basic Spring practices. The skill's value is **consistency**: decisions you want applied the same way every time.

What the skill changed:
- **Pagination:** the list endpoint returned every product at once without the skill. With it: `Pageable` and a `PageResponse` DTO.
- **Central error handling:** `@ResponseStatus` on the exception without the skill. With it: `@RestControllerAdvice` with `ProblemDetail`, including field-level validation errors.
- **No redundant comments:** Javadoc that only repeated the code was gone.
- **Named constants:** `DEFAULT_PAGE_SIZE` instead of a bare `20`.

This is a single run, not a benchmark. Results can vary between runs and models.

## Structure

```
skills/spring-clean-code/
├── SKILL.md                 # rules, loaded when the skill activates
└── references/
    └── examples.md          # before/after examples, read only when needed
```

## Credits

The rules are based on *Clean Code: A Handbook of Agile Software Craftsmanship* by Robert C. Martin, summarized in our own words and extended with Java, Spring Boot and Docker practices.

Author: [@serdarumut](https://github.com/serdarumut)

## License

[MIT](LICENSE)
