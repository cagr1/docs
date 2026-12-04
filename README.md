# OrchestOS documentation

This repository contains the English Mintlify documentation for [OrchestOS](https://github.com/cagr1/orchestos). Pages use MDX with YAML frontmatter. Navigation and site settings live in `docs.json`.

## Run OrchestOS

Clone the product repository and run its installer:

```bash
git clone https://github.com/cagr1/orchestos
cd orchestos
bash install.sh
```

You need Bun, git for worktree isolation, and a signed-in supported CLI or configured API credentials. The installer checks Bun, installs dependencies, builds the dashboard, and starts it. Open the local URL it prints.

On Windows, run `install.ps1` or `install.bat`. Some Windows workflows still have open verification and compatibility work; see [Installation](installation.mdx).

Assign roles in **Settings → Model routing**, add a project, and request a change in **Dev**. Review runs when criteria, an applicable review gate, or your noncoding profile requires it. Inspect task evidence and use **Resume** for paused or interrupted work.

## Preview these docs

From this documentation repository:

```bash
npx --yes mint dev
```

## Check links

```bash
npx --yes mint broken-links
```

Keep product behavior aligned with the OrchestOS source. See [AGENTS.md](AGENTS.md) for writing and verification rules.
