# Drift for Obsidian

Companion plugin for [Drift](https://github.com/sho-ritz/drift) — a tool that
detects and maintains the correspondence between specs and code mechanically.

If your specs live in an Obsidian vault inside a git repository (for example a
`docs/` folder next to the code), this plugin shows, for the note you have
open, **which code implements each section** and whether that link is still
trustworthy:

- **Status panel** — every linked code symbol, grouped by spec section, with
  fresh / stale / broken badges. *Fresh* means neither the code nor the spec
  section changed since the link was last approved; *stale* means one side was
  edited; *broken* means the symbol or the section no longer exists.
- **One-click "Still correct"** — when code changed but the section still
  describes it, re-approve the link without leaving Obsidian.
- **Remove link** — clean up links whose target is gone.
- **Publish** — a single button that runs `git add / commit / push` for your
  doc edits, so publishing is an explicit act instead of a save-time side
  effect.

The plugin contains no judgment logic of its own: it shells out to the
`drift` CLI, which stores links and approvals in `.drift/` at the repository
root. Engineers, CI bots, and this panel all read and write the same state.

## Requirements

- **Desktop only** (the plugin runs the `drift` CLI and `git` as child
  processes).
- Your vault (or a parent folder of it) must be a **git repository** that has
  been initialized with Drift: `npx driftdocs init` — see the
  [Drift README](https://github.com/sho-ritz/drift) for the 3-command setup.
- Node.js available on your PATH (the default command is `npx --yes driftdocs`).

## Settings

| Setting | Default | Purpose |
|---|---|---|
| Drift CLI command | `npx --yes driftdocs` | How to invoke the CLI; set an absolute path if you install drift globally |
| Commit message | `docs: publish from Obsidian` | Used by the Publish button |
| Push on publish | on | Turn off to only commit locally |
| Auto-refresh | on | Refresh the panel when the active note changes |

## Security note

This plugin executes local commands (`git`, and the Drift CLI you configure in
settings) inside your repository, through your login shell so that Node
version managers on macOS/Linux are picked up. It never sends your notes or
code anywhere; the only network activity is `git push` when you press Publish.

## Development

Canonical source lives in the [drift monorepo](https://github.com/sho-ritz/drift)
under `obsidian-plugin/`; this repository mirrors it for community-plugin
distribution. Build with:

```sh
npm install
npm run build   # produces main.js
```

Manual install: copy `main.js`, `manifest.json`, and `styles.css` into
`<vault>/.obsidian/plugins/drift-spec-sync/` and enable the plugin.

## License

MIT
