# tests: placeholder

This folder holds one file, this note. It is the only file under `tests/`.

Decision record DR-0002
(`docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md`)
says of `src/pcbstudio/` and of this folder:

> `src/pcbstudio/` and `tests/` get one placeholder note each:
> no code, no build file, no test framework, no dependency.
> They are placeholders, not a buildable application.

This folder holds no code, no build file, no test framework, no dependency.
No test exists.

No application language or stack is selected. The first implementation slice
selects the application stack and creates a real package with tests. Until
then this folder stays as it is.
