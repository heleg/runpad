# MEMORY — what's implemented

> For LLMs. Keep it VERY short: one line = one feature/change. No implementation
> details. No dates — order only (append to bottom).

- CLI `rp`/`runpad`: TypeScript, Ink + React TUI, Valibot, Bun for dev/test,
  tsdown build, published as `@heleg/runpad`
- Tooling: oxlint, oxfmt, lefthook, GitHub Actions; docs site in `website/`
  (Astro Starlight)
- Single-package and npm/Yarn/pnpm/Bun workspace script list and run
- Shared config `runpad.config.{yaml,yml,json}`: pinned, hidden, confirm,
  descriptions with details file, viewer width
- `schema.json` is generated from the config schema (`bun run schema`)
- Personal favorites, ★ Favorites row in workspaces
- Last run script preselected on start
- Script view, copy command, `?` help
