# tenebra-release

System identity package for **TenebraOS** — ships `os-release` /
`lsb-release` branding (NAME, VERSION, ANSI color, URLs) plus the pacman hook
that re-applies it after `filesystem` package updates.

## What's in here

- `os-release` / `lsb-release` — the identity files (currently v1.0)
- `tenebra-apply-release` — applies them to `/etc`
- `95-tenebra-os-release.hook` — libalpm hook so updates can't revert identity
- `PKGBUILD` — builds the `tenebra-release` package for the `[tenebra]` repo

## Building

```sh
makepkg -f
```

Then sign and add to the repo with `tenebra-repo-tools`.

## License

MIT — © 2026 Ameona. See `LICENSE`.

---

*Transparency: AI (Claude — Opus & Fable) was utilized as a tool in the
development of this distribution and its website.*
