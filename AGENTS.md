# AGENTS.md

## Cursor Cloud specific instructions

This is a static magazine site built with [Zine](https://github.com/zineland/zine) v0.13.0, a Rust-based static site generator. There is no backend, database, or package manager — the only build tool is the `zine` CLI binary.

### Key commands

| Task | Command |
|------|---------|
| Build static site | `zine build` (outputs to `build/`) |
| Dev server (live-reload) | `zine serve` (serves on `http://127.0.0.1:3000`) |

### Caveats

- There are **no lint or test commands** in this project. Correctness is validated by a successful `zine build`.
- Content lives in `content/` as Markdown files organized into seasons (e.g. `content/s1/`, `content/s2/`). Each season and article has a `zine.toml` configuration.
- Templates use Tera syntax and live in `templates/`.
- The `static/footer.css` file is pre-compiled TailwindCSS. Editing template styles may require running the TailwindCSS standalone CLI separately, but the CSS is committed so it is not needed for normal content changes.
- The CI workflow in `.github/workflows/build.yaml` mirrors local build: download `zine` binary, run `zine build`.
