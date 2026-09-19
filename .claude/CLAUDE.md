# CLAUDE.md

## Commands

- Build: `dotnet build src`
- Test: `dotnet test src`
- Run the unit test project while working, and the whole suite before pushing.

## Writing code

- Prefer simple, readable and maintainable code over clever, concise or fast code.
- Make the smallest reasonable change.
- Ask before you reimplement a feature or a system.
- Never throw away an implementation to fix a bug or an error without permission.
- Follow the style of the file. Where it breaks `.editorconfig`, `.editorconfig` wins.
- Change only what the task needs. Put anything unrelated in a new issue.
- Keep names evergreen, never `improved`, `new` or `enhanced`.
- Leave no errors or warnings in the build output.
- Ask, don't assume. Ask for help when stuck.

## Docs

### General

- Comments: @docs/comments.md
- Breaking changes: @docs/breaking-changes.md
- Linux runtime, the source of truth for builds and tests: @docs/linux-runtime.md

### Testing

- Test-driven development, which is mandatory: @docs/tdd.md
- Unit tests: @docs/unit-tests.md
- Service tests: @docs/service-tests.md
- Snapshots, files, time, waiting and other techniques: @docs/test-techniques.md

### C# and API

- Naming: @docs/csharp-naming.md
- Formatting: @docs/coding-style.md
- Coding standards: @docs/csharp-coding-standards.md
- Patterns: @docs/csharp-patterns.md
- Performance: @docs/csharp-performance.md
- API design: @docs/api-design.md
- Messaging: @docs/distributed-messaging.md
- Entities, EF Core and caching: @docs/data.md

### Web

- HTML: @docs/html.md
- CSS: @docs/css.md
- JavaScript and TypeScript: @docs/javascript.md

## Git

- Never use `--no-verify`, `--no-hooks` or `--no-pre-commit-hook`.
- Before using any other flag, say which one and why.
- Never commit while a hook fails, even when asked to hurry. Say that it fails and fix it first.
- If a command could bypass a check or break a rule here, raise it before running it.
- Never mention yourself in a commit message or as a co-author.

When a hook fails:

1. Read the whole error. Say which tool failed and why.
2. Research the error if you don't know it. Don't guess.
3. Explain the fix and how it solves the root cause.
4. Apply it and run the hooks again.
5. Commit only when all of them pass. If you can't fix it, ask for help.
