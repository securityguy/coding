# Standards Index

Standing instructions for all development projects. Follow each one where it
applies.

- `b9/` — release management with `b9`.
  - `release.md` — what a project must provide and how to write its `b9.yaml`.
- `go/` — Go standards.
  - `writing.md` — project layout, application identity, logging, errors,
    concurrency, security, and style.
  - `tests.md` — the `make test` contract and how Go test suites are built.
- `m5/` — M5Stack device notes.
  - `paper-color.md` — driving the M5Paper Color e-paper display.
- `makefile/` — standard Makefile targets and their contracts.
  - `makefile.md` — `make`, `test`, `build`, `clean`, and `install`.
- `services/` — `install` and `uninstall` subcommands for services and
  daemons, one file per platform.
  - `linux.md` — systemd units.
  - `macos.md` — launchd plists.
  - `windows.md` — Service Control Manager registration.
- `ux/` — UX standards for any user-facing work.
  - `ux.md` — sourcing rules for UX advice and review.
  - `text.md` — user-facing text: messages, labels, status, and help.
  - `design.md` — clean, attractive, easy-to-use web UIs and GUIs.
  - `mistakes.md` — UI design that helps users avoid configuration mistakes.
  - `accessibility.md` — WCAG 2.2 AA rules for web and native UIs.
  - `cli.md` — command-line conventions: help, flags, streams, and exit codes.
