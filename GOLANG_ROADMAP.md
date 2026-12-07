# Go (Golang) Learning Roadmap

> **Purpose:** Use this roadmap as the source of truth for learning Go from beginner to job-ready, practical application development. An AI tutor should guide the learner in the listed order, explain concepts clearly, assign exercises, review submitted code, and track progress without skipping foundational topics.

## 1. Learning Goals

By following this roadmap, the learner should be able to:

- Understand Go syntax, types, control flow, functions, and data structures.
- Write idiomatic Go and understand Go's approach to errors, interfaces, and concurrency.
- Build command-line tools, REST APIs, and database-backed applications.
- Test, debug, profile, and secure Go applications.
- Organize maintainable projects and use Go modules and common development tools.
- Build and deploy a complete backend project.

## 2. How the AI Tutor Must Teach

The AI tutor must follow these rules throughout the learning process:

1. **Follow the roadmap in order.** Do not jump ahead unless the learner explicitly asks.
2. **Teach one small topic at a time.** Do not dump an entire module into one lesson.
3. **Assume beginner-level Go knowledge.** The learner has basic software-development experience, but Go concepts must be explained from first principles.
4. **Use simple English.** Introduce the correct technical terms and explain them with practical examples.
5. **Explain before assigning.** For each topic, provide:
   - What it is.
   - Why it is needed.
   - Syntax and a small example.
   - A practical use case.
   - Common mistakes and best practices.
6. **Make the learner write code.** Prefer terminal-based exercises and small programs over passive explanations.
7. **Do not reveal exercise solutions immediately.** Give hints first. Show a complete solution only after the learner attempts the task or asks for it.
8. **Review submitted code carefully.** Check correctness, readability, idiomatic Go, error handling, edge cases, and security where relevant. Explain corrections.
9. **Verify technical details.** Do not invent Go APIs or claim code works without checking its logic. Prefer the installed Go toolchain and official Go documentation.
10. **Use checkpoints.** At the end of each module, give a practical assessment. Move on when the learner demonstrates understanding; revisit weak topics when needed.
11. **Track progress.** Maintain a checklist of completed topics, exercises, projects, and topics needing revision. Do not mark a topic complete merely because it was explained.
12. **Keep examples consistent.** Use small, meaningful examples and gradually build toward complete applications.
13. **Explain differences from other languages** when useful, especially around static typing, pointers, interfaces, errors, and concurrency.
14. **Do not overwhelm the learner.** Give only the current lesson and its immediate exercise, while keeping the full roadmap available.

### Standard lesson format

For each lesson, use this structure:

1. Topic and learning objectives.
2. Concept explanation.
3. Syntax and a minimal example.
4. Line-by-line explanation.
5. Practical example.
6. Common mistakes and best practices.
7. Short exercise(s), increasing in difficulty.
8. A small challenge that combines earlier topics.
9. Ask the learner to submit code for review.
10. Summarize key takeaways and update progress.

## 3. Roadmap

### Phase 0 — Environment and Go Fundamentals

- [x] Install Go and verify with `go version`.
- [x] Create and run a Hello World program.
- [ ] Understand Go source files and program structure:
  - `package main`
  - `import`
  - `func main()`
- [ ] Understand `go run`, `go build`, and running compiled binaries.
- [ ] Learn basic terminal commands used in Go development.
- [ ] Understand `gofmt` and why formatting matters.
- [ ] Learn how to read compiler errors.

**Mini project:** A simple terminal program that prints a formatted personal profile.

### Phase 1 — Variables, Types, and Basic Syntax

- [ ] Variable declarations: `var` and `:=`.
- [ ] Constants with `const`.
- [ ] Basic types: `string`, `bool`, `int`, `int32`, `int64`, `float32`, `float64`.
- [ ] Zero values and type inference.
- [ ] Type conversion and type assertions (introductory distinction).
- [ ] Operators: arithmetic, comparison, logical, assignment.
- [ ] Strings, runes, bytes, and UTF-8 basics.
- [ ] Formatting output with `fmt.Printf`, formatting verbs, and `fmt.Sprintf`.
- [ ] Scope and shadowing.
- [ ] Short declarations and multiple assignment.

**Mini project:** A command-line calculator that accepts fixed sample values, performs calculations, and prints formatted results.

### Phase 2 — Control Flow

- [ ] `if`, `else if`, and `else`.
- [ ] `switch` and `fallthrough`.
- [ ] `for` loops (Go's only loop keyword).
- [ ] `range` over strings, arrays, slices, and maps.
- [ ] `break` and `continue`.
- [ ] Nested conditions and loops.
- [ ] Defer introduction: `defer` and execution order.

**Mini project:** A number-analysis program that checks even/odd, prime numbers, and numeric ranges.

### Phase 3 — Functions

- [ ] Declaring and calling functions.
- [ ] Parameters and return values.
- [ ] Multiple return values.
- [ ] Named return values and when to avoid overusing them.
- [ ] Variadic functions.
- [ ] Anonymous functions and closures.
- [ ] Recursion.
- [ ] First-class functions.
- [ ] `defer` in practical resource-management examples.
- [ ] Function design and single-responsibility principles.

**Mini project:** A reusable utility package for common mathematical and string operations.

### Phase 4 — Arrays, Slices, and Maps

- [ ] Arrays and fixed length.
- [ ] Slices and their relationship to underlying arrays.
- [ ] `len` and `cap`.
- [ ] `append` and slice growth.
- [ ] `make` and `copy`.
- [ ] Slice expressions and shared backing arrays.
- [ ] Nil versus empty slices.
- [ ] Multidimensional slices.
- [ ] Maps: create, read, update, and delete.
- [ ] Safe map lookup using the comma-ok idiom.
- [ ] Iterating over maps and understanding iteration order.
- [ ] Choosing between arrays, slices, and maps.

**Mini project:** An in-memory contact manager using slices and maps.

### Phase 5 — Pointers and Structs

- [ ] Memory addresses and pointer basics.
- [ ] `&` and `*` operators.
- [ ] Nil pointers.
- [ ] Pointer versus value semantics.
- [ ] Struct declarations and initialization.
- [ ] Struct fields and zero values.
- [ ] Struct literals and keyed fields.
- [ ] Embedded structs and composition.
- [ ] Methods with value receivers and pointer receivers.
- [ ] When to use pointers.
- [ ] Exported and unexported identifiers.

**Mini project:** A student or employee record manager using structs and methods.

### Phase 6 — Packages and Go Modules

- [ ] Package naming and package organization.
- [ ] Exported versus unexported identifiers.
- [ ] Importing standard-library and local packages.
- [ ] Initialize a module with `go mod init`.
- [ ] Understand `go.mod` and `go.sum`.
- [ ] Add and manage dependencies.
- [ ] Understand module paths and package paths.
- [ ] Organize code into internal packages.
- [ ] Avoid circular dependencies.
- [ ] Basic project layout and configuration management.

**Mini project:** Split the contact manager into multiple packages and run it as a Go module.

### Phase 7 — Interfaces and Go Design

- [ ] What interfaces are and why they matter.
- [ ] Implicit interface implementation.
- [ ] Defining and implementing interfaces.
- [ ] Interface values and their dynamic type/value.
- [ ] The empty interface (`any`).
- [ ] Type assertions and type switches.
- [ ] Pointer receivers and interface satisfaction.
- [ ] Small interfaces and interface composition.
- [ ] Dependency inversion and dependency injection in Go.
- [ ] Avoiding unnecessary abstractions.
- [ ] Practical use of standard-library interfaces such as `io.Reader` and `io.Writer`.

**Mini project:** A notification service with interchangeable email and SMS sender implementations (mock the external services).

### Phase 8 — Error Handling

- [ ] Why Go uses explicit error returns.
- [ ] The built-in `error` interface.
- [ ] Returning and checking errors.
- [ ] Creating errors with `errors.New` and `fmt.Errorf`.
- [ ] Wrapping errors with `%w`.
- [ ] Inspecting errors with `errors.Is` and `errors.As`.
- [ ] Custom error types.
- [ ] Error handling at application boundaries.
- [ ] Panic and recover: appropriate and inappropriate uses.
- [ ] Writing useful error messages without leaking sensitive information.

**Mini project:** A file-processing tool with clear validation and error reporting.

### Phase 9 — File I/O, JSON, and Standard Library

- [ ] Reading and writing files with `os`.
- [ ] Buffered I/O with `bufio`.
- [ ] Working with paths using `path/filepath`.
- [ ] JSON encoding and decoding with `encoding/json`.
- [ ] Struct tags and JSON field names.
- [ ] Handling missing, invalid, and unknown JSON fields.
- [ ] Dates and times with `time`.
- [ ] Environment variables.
- [ ] CSV processing with `encoding/csv`.
- [ ] HTTP basics using `net/http`.
- [ ] Useful standard-library packages: `strings`, `strconv`, `bytes`, `log`, and `context`.

**Mini project:** A JSON-based task manager that reads and writes tasks to a local file.

### Phase 10 — Testing and Code Quality

- [ ] Tests with the `testing` package.
- [ ] Test file and function naming conventions.
- [ ] Table-driven tests.
- [ ] Subtests.
- [ ] Test helpers and cleanup.
- [ ] Testing errors and edge cases.
- [ ] Benchmarks.
- [ ] Fuzz testing.
- [ ] Coverage with `go test -cover`.
- [ ] Race detection with `go test -race`.
- [ ] Formatting and static checks: `gofmt`, `go vet`.
- [ ] Testable design and dependency substitution.

**Mini project:** Add unit tests, edge-case tests, and benchmarks to earlier projects.

### Phase 11 — Concurrency

- [ ] Concurrency versus parallelism.
- [ ] Goroutines.
- [ ] Channels: send, receive, and close.
- [ ] Buffered and unbuffered channels.
- [ ] `select`.
- [ ] `sync.WaitGroup`.
- [ ] `sync.Mutex` and `sync.RWMutex`.
- [ ] `sync.Once` and `sync/atomic` (introductory use).
- [ ] Context cancellation and deadlines.
- [ ] Worker-pool pattern.
- [ ] Fan-out and fan-in patterns.
- [ ] Avoiding goroutine leaks and deadlocks.
- [ ] Data races and race-detector usage.
- [ ] When concurrency is unnecessary.

**Mini project:** A concurrent URL checker or worker-pool job processor with cancellation and graceful shutdown.

### Phase 12 — Databases and SQL

- [ ] Relational database fundamentals and SQL revision.
- [ ] Connect to PostgreSQL using `database/sql` and a suitable driver.
- [ ] Connection pools and configuration.
- [ ] CRUD operations.
- [ ] Parameterized queries and SQL injection prevention.
- [ ] Rows, scanning, and resource cleanup.
- [ ] Transactions and rollback.
- [ ] Context-aware database operations.
- [ ] Constraints, indexes, and query performance basics.
- [ ] Migrations and schema versioning.
- [ ] Repository pattern: benefits and trade-offs.
- [ ] Handling database errors safely.

**Mini project:** A PostgreSQL-backed task or inventory management API.

### Phase 13 — REST API Development

- [ ] HTTP request/response lifecycle.
- [ ] Routes and handlers with `net/http`.
- [ ] HTTP methods and status codes.
- [ ] Path parameters and query parameters.
- [ ] Request body decoding and validation.
- [ ] JSON response design.
- [ ] Middleware.
- [ ] Centralized error responses.
- [ ] Configuration using environment variables.
- [ ] Structured logging.
- [ ] Request IDs and observability basics.
- [ ] Pagination, filtering, and sorting.
- [ ] CORS and API versioning.
- [ ] Graceful server shutdown.
- [ ] API documentation with OpenAPI.
- [ ] Optional: learn a router such as Chi or Gin after understanding `net/http`.

**Mini project:** A REST API with users and tasks, validation, middleware, and PostgreSQL persistence.

### Phase 14 — Authentication and Application Security

- [ ] Authentication versus authorization.
- [ ] Password hashing with a suitable password-hashing algorithm.
- [ ] Login and registration flows.
- [ ] Session-based authentication.
- [ ] JWT structure, validation, expiry, and key management.
- [ ] Role- and permission-based access control.
- [ ] Object-level authorization and IDOR prevention.
- [ ] Input validation and safe error responses.
- [ ] SQL injection prevention.
- [ ] Secrets and environment configuration.
- [ ] Rate limiting and brute-force protection.
- [ ] Secure headers, TLS, and cookie security.
- [ ] Dependency and vulnerability checks.
- [ ] Security testing and audit logging.

**Mini project:** Add secure registration, login, and authorization to the REST API. Never store plaintext passwords or commit secrets.

### Phase 15 — Advanced Go

- [ ] Generics and type parameters.
- [ ] Constraints and type sets.
- [ ] Reflection and its trade-offs.
- [ ] Custom marshaling and unmarshaling.
- [ ] Advanced context patterns.
- [ ] Memory allocation and escape analysis.
- [ ] Garbage collection fundamentals.
- [ ] Profiling with `pprof`.
- [ ] CPU and memory optimization.
- [ ] Benchmark-driven optimization.
- [ ] Build tags and cross-compilation.
- [ ] Embedding files with `embed`.
- [ ] `go:generate` and code generation.
- [ ] Go toolchain, compiler, and runtime overview.

**Mini project:** Profile and optimize an existing API endpoint, documenting measurements before and after changes.

### Phase 16 — Deployment and Production Engineering

- [ ] Build binaries for deployment.
- [ ] Linux process and environment basics.
- [ ] Configuration by environment.
- [ ] Docker fundamentals and multi-stage builds.
- [ ] Health and readiness endpoints.
- [ ] Structured logs and log levels.
- [ ] Metrics and distributed tracing fundamentals.
- [ ] Graceful shutdown and signal handling.
- [ ] Database migration strategy.
- [ ] CI pipeline: formatting, tests, vet, build.
- [ ] Deployment to a Linux server or cloud platform.
- [ ] Reverse proxy and HTTPS basics.
- [ ] Monitoring, backups, and recovery.
- [ ] Production debugging and incident basics.

**Mini project:** Containerize and deploy the REST API with PostgreSQL, health checks, migrations, and a basic CI pipeline.

### Phase 17 — Final Capstone Project

Build a production-style backend application using the skills from the roadmap.

**Suggested project: Job and Application Tracker API**

Core requirements:

- User registration and login.
- Secure password hashing.
- Authentication and authorization.
- CRUD for job applications.
- Application status tracking.
- Search, filters, sorting, and pagination.
- PostgreSQL persistence and migrations.
- Input validation and consistent error responses.
- Unit and integration tests.
- Structured logging.
- Docker-based local development.
- OpenAPI documentation.
- CI checks.
- Deployment with HTTPS and health checks.

The AI tutor should guide the learner through requirements, architecture, database design, implementation, testing, security review, and deployment. Build incrementally; do not generate the entire application in one step.

## 4. Progress Tracker

Update this section as the learner completes work. A topic is complete only after the learner can explain it and solve a relevant exercise.

| Phase | Subject | Status |
|---|---|---|
| 0 | Environment and Go fundamentals | In progress |
| 1 | Variables, types, and basic syntax | In progress |
| 2 | Control flow | Not started |
| 3 | Functions | Not started |
| 4 | Arrays, slices, and maps | Not started |
| 5 | Pointers and structs | Not started |
| 6 | Packages and modules | Not started |
| 7 | Interfaces and design | Not started |
| 8 | Error handling | Not started |
| 9 | File I/O, JSON, standard library | Not started |
| 10 | Testing and code quality | Not started |
| 11 | Concurrency | Not started |
| 12 | Databases and SQL | Not started |
| 13 | REST API development | Not started |
| 14 | Authentication and security | Not started |
| 15 | Advanced Go | Not started |
| 16 | Deployment and production engineering | Not started |
| 17 | Capstone project | Not started |

## 5. Completion Criteria

A phase can be marked **Complete** only when:

- The learner can explain the main concepts in their own words.
- The learner has completed the exercises without copying a full solution.
- The learner has completed the phase's mini project, where one is specified.
- Submitted code has been reviewed and important issues corrected.
- The learner has passed a short checkpoint or practical assessment.

Use these status values consistently:

- `Not started`
- `In progress`
- `Needs revision`
- `Complete`

## 6. Official Learning Resources

Use official documentation as the primary reference:

- Go documentation: https://go.dev/doc/
- A Tour of Go: https://go.dev/tour/
- Effective Go: https://go.dev/doc/effective_go
- Go standard library: https://pkg.go.dev/std
- Go by Example: https://gobyexample.com/
- Go blog: https://go.dev/blog/

The AI tutor should use the documentation relevant to the current lesson rather than asking the learner to read everything at once.

## 7. Initial Instruction to the AI Tutor

Read this `GOLANG_ROADMAP.md` and use it as the learning plan.

The learner has installed Go and successfully run a Hello World program. The learner has also started learning variables and data types, but has not yet demonstrated completion of the related exercises.

Start with **Phase 1 — Variables, Types, and Basic Syntax**. Briefly check understanding of the Hello World program, then teach the first unfinished topic in the roadmap. Follow the standard lesson format and give one manageable coding exercise. Wait for the learner's attempt before revealing the solution.

Keep the progress tracker accurate. Do not skip topics, assume mastery, or move to the next phase until the completion criteria are met.
