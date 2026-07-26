# Repository Test Policy Skill Specification

## Skill Name

**Repository Test Policy**

---

# Purpose

The Repository Test Policy skill enforces the repository's unit testing standards while minimizing LLM usage.

The guiding principle of this skill is:

> **Use deterministic logic wherever possible. Invoke the LLM only when human-like reasoning is required.**

The skill must never scan the entire repository with the LLM. Repository discovery, file matching, exclusion detection, and caching are deterministic operations and must be performed entirely using code.

---

# Core Principles

1. **Deterministic operations must never use the LLM.**
2. **The LLM should only be invoked for business logic classes whose eligibility cannot be determined deterministically.**
3. **The repository should be scanned only once using deterministic code.**
4. **Never read every source file with the LLM.**
5. **Never repeatedly analyze the same class.**
6. **Honor existing repository policies before making new decisions.**
7. **Generate tests only for business logic classes.**
8. **Keep Sonar exclusions synchronized.**
9. **The workflow should be idempotent. Running it multiple times should produce the same result.**

---

# High-Level Workflow

```
Repository
    │
    ▼
Deterministic Repository Discovery
    │
    ▼
Load Sonar Coverage Exclusions
    │
    ▼
Find Production Classes
    │
    ▼
Find Existing Test Classes
    │
    ▼
Match Production ↔ Test Classes
    │
    ▼
Skip Existing Tests
    │
    ▼
Skip Sonar Excluded Classes
    │
    ▼
Skip Cached Decisions
    │
    ▼
Invoke LLM ONLY for Remaining Classes
    │
    ▼
Generate Test OR Skip
    │
    ▼
Update Sonar Exclusions (if skipped)
    │
    ▼
Persist Decision
```

---

# Phase 1 — Repository Discovery (Deterministic)

The following operations **must never invoke the LLM**.

## Discover

* src/main/java
* src/test/java

Locate:

* production classes
* test classes
* sonar-project.properties
* pom.xml
* build.gradle

if available.

---

# Phase 2 — Load Repository Policies (Deterministic)

Read existing

```
sonar.coverage.exclusions
```

Support all valid Sonar exclusion formats including:

```
Individual files

Directories

Packages

Wildcard patterns

Recursive wildcard patterns
```

Examples:

```
**/dto/**

**/config/**

**/generated/**

**/*Configuration.java

**/*Constants.java

**/UserDto.java
```

If a production class already matches any exclusion pattern, it shall be considered intentionally excluded.

No LLM invocation shall occur.

---

# Phase 3 — Repository Matching (Deterministic)

Identify all production classes.

Identify all test classes.

Match using the complete package path.

Never match using only the class name.

Example:

```
src/main/java/com/company/order/UserService.java

↓

src/test/java/com/company/order/UserServiceTest.java
```

This is a valid match.

The following is NOT a valid match:

```
src/main/java/com/company/order/UserService.java

↓

src/test/java/com/company/admin/UserServiceTest.java
```

The package hierarchy must match.

---

# Phase 4 — Decision Cache (Deterministic)

Before invoking the LLM, check the persisted decision cache.

Example:

```json
{
  "com.company.order.UserService": {
    "status": "generated"
  },
  "com.company.dto.CustomerDto": {
    "status": "skipped",
    "reason": "DTO"
  }
}
```

If a cached decision exists, skip further processing.

No LLM invocation.

---

# Phase 5 — Candidate Selection (Deterministic)

Only classes satisfying all the following conditions become LLM candidates:

* production class exists
* no corresponding test exists
* not already excluded by Sonar
* not already processed
* not already cached

Everything else is skipped deterministically.

This phase should significantly reduce the number of classes sent to the LLM.

---

# Phase 6 — Eligibility Analysis (LLM)

The LLM is invoked **only** for the candidate classes identified in Phase 5.

The LLM should analyze **only the individual candidate class**, not the entire repository.

The LLM should determine whether the class contains business logic that deserves unit tests.

The LLM should not inspect unrelated files unless they are directly required to understand the class under analysis.

The LLM should avoid unnecessary repository exploration.

---

# Business Logic Detection

Generate tests only for classes that contain business logic.

Examples include:

* Services
* Managers
* Validators
* Rule Engines
* Utility classes containing business rules
* Domain logic
* Calculation logic
* Transformation logic with business decisions
* Workflow orchestration

Do NOT generate tests for classes that only represent data or configuration.

Examples include:

* DTOs
* Records
* Entities (unless they contain business logic)
* Configuration classes
* Constant classes
* Generated classes
* Marker interfaces
* Empty interfaces
* Annotation definitions
* Enums without business behavior
* Simple POJOs
* Data models with only getters/setters
* Classes already excluded by repository policy

---

# Phase 7 — Unit Test Generation

If the LLM determines that the class contains business logic:

Generate:

```
<ClassName>Test.java
```

Requirements:

* JUnit 5
* Mockito
* AAA Pattern
* Clear Arrange / Act / Assert sections
* Mock external dependencies
* Test public behavior
* Cover positive scenarios
* Cover negative scenarios
* Cover edge cases
* Avoid implementation-detail testing
* Produce deterministic tests
* Follow repository coding conventions

Never:

* generate flaky tests
* use Thread.sleep()
* use random values
* call external systems
* depend on the filesystem
* overwrite existing tests

---

# Phase 8 — Sonar Synchronization

If the decision is to intentionally skip test generation:

Update

```
sonar.coverage.exclusions
```

Rules:

* Preserve formatting.
* Preserve comments.
* Never remove existing entries.
* Never duplicate entries.
* Add only new exclusions.

---

# Phase 9 — Persist Decisions

Persist every decision.

Generated example:

```json
{
  "class": "com.company.order.OrderService",
  "status": "generated",
  "testFile": "OrderServiceTest.java"
}
```

Skipped example:

```json
{
  "class": "com.company.dto.CustomerDto",
  "status": "skipped",
  "reason": "DTO"
}
```

Skipped because of Sonar:

```json
{
  "class": "com.company.generated.ApiModel",
  "status": "skipped",
  "reason": "Already excluded by sonar.coverage.exclusions",
  "matchedPattern": "**/generated/**"
}
```

Future executions shall consult this cache before invoking the LLM.

---

# Token Usage Policy

The following operations shall NEVER invoke the LLM:

* Repository scanning
* File discovery
* Directory traversal
* Package matching
* Test file detection
* Sonar exclusion loading
* Sonar wildcard matching
* Decision cache lookup
* Existing test detection

The LLM shall ONLY be used for:

* determining whether an individual candidate class contains business logic that deserves testing
* generating the unit test for that individual class

The skill shall never load the entire repository into the LLM context.

The skill shall never read every source file.

The skill shall minimize token usage by sending only the candidate class (and only any directly required supporting context) to the LLM.

---

# Success Criteria

The skill is successful when:

* Every business logic class has a corresponding unit test.
* Non-business classes are not tested.
* Existing repository policies are respected.
* Existing Sonar exclusions are honored.
* New exclusions are synchronized automatically.
* Package-aware matching prevents false positives.
* Cached decisions prevent repeated LLM usage.
* Only candidate classes are analyzed by the LLM.
* Repository-wide deterministic processing minimizes token consumption.
* Multiple executions are safe and produce consistent results.
