# AsciiBook

A template repository for a lightweight toolchain that authors technical
books from AsciiDoc source, compiled via the official Asciidoctor Docker
image into PDF, EPUB, and HTML. There are PDF variants optimized for light
and dark screens, and print/prepress.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **AsciiDoc**, compiled by `asciidoctor/docker-asciidoctor`, which bundles
  `asciidoctor`, `asciidoctor-pdf`, and `asciidoctor-epub3`. No local
  installation is required beyond Docker.
  See <https://github.com/asciidoctor/docker-asciidoctor>.

- **GitHub Actions** for CI.

- The **pre-commit** framework for commit-message validation.

## Project structure

- **`src/`** — Book source files. `index.adoc` is the root document. `src/_/`
  holds images, fonts, and themes that are imported into the AsciiDoc source
  files.

- **`dist/`** — Build output (PDFs, EPUB, HTML). Generated. Not committed.

- **`run/`** — Build tooling. See the `make` targets, described below.

- **`docs/`** — User-facing docs for consumers of this template.

- **`.github/workflows/`** — GitHub Actions workflows.

## Tools

These commands need Docker. It is RECOMMENDED to run them in a terminal on the
host, rather than in a devcontainer.

- **`make start`** — Boot-up the Asciidoctor container.

- **`make build`** — Generate the output files via the tools in the running
  container.

- **`make stop`** — Stop the container.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST run `make start` before `make build`. The build requires the container
  to be running.

- SHOULD run `make stop` when done building.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
- [**TS-58: Docker**](https://kieranpotts.com/standards/058/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
