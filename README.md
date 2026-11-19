# Agent skills from my own workflow

This repo is a collection of Agent Skills I actually use in my own workflow with tools like **Codex**, **Cursor**, **Claude Code**, **OpenCode**, **Windsurf**, and whatever else I am trying at the moment.

Over time I noticed there are certain things I always do, and I kept doing them manually, step by step, even though the pattern was the same across tools. In a bid to be a bit more agentic about it, I started condensing those multi-step routines into reusable skills instead of prompting around them from scratch every time.

I care a lot about reusability when I am designing and building, so this is basically me treating my own habits as components and packaging them in a way that feels clean enough to reuse. If a skill is here, it probably means it bothered me at some point and I tried to solve for it properly instead of letting it keep annoying me in ten different places.

As with a lot of things I make, this is a constant work in progress, so you can expect the skills to shift and improve over time. Install directly from this GitHub repository with the `skills` CLI; individual skills do not need npm packages to be installable. An npm-based installer is also available for skills published under the **`@its-thepoe`** scope.

Published packages are available on [npm](https://www.npmjs.com/) under the **`@its-thepoe`** scope.

---

## Quick Start

Install every skill in this repository from GitHub:

```bash
npx skills@latest add its-thepoe/skills --all
```

This installs the repository's skills without requiring a separate npm package for each skill. Restart or reload your agent/editor after installing.

Install one skill from GitHub:

```bash
npx skills@latest add its-thepoe/skills --skill <skill-name>
```

The npm-based installer is an alternative for skills included in its published manifest:

```bash
npx @its-thepoe/skills@latest install --all
```

That npm route only includes skills available through the published npm packages. For example, `jony-ive` is available from GitHub but is not currently published as an individual npm package.

## Supported Agents

The npm installer can write skills into the local folders used by:

- Codex
- Cursor
- Claude Code
- OpenCode
- Windsurf

You can limit installs to specific agents:

```bash
npx @its-thepoe/skills@latest install --all --only=codex,cursor,claude
```

## Install One Skill

[jony-ive](design/jony-ive/) provides research-backed product and design
critique, concept comparison, and prototyping guidance. Install it directly from
GitHub with `npx skills@latest add its-thepoe/skills --skill jony-ive`; no
individual npm package is required.

[web-image-performance](agent/web-image-performance/) diagnoses slow, missing,
oversized, and burst-loaded website images. Install it from GitHub with
`npx skills@latest add its-thepoe/skills --skill web-image-performance`.

For skills published through npm, use the package-specific commands below:

| Skill | Command |
| --- | --- |
| alt-text | `npx @its-thepoe/skills@latest install alt-text` |
| agentic-design-engineering | `npx @its-thepoe/skills@latest install agentic-design-engineering` |
| animation-on-scroll | `npx @its-thepoe/skills@latest install animation-on-scroll` |
| canva-app-builder | `npx @its-thepoe/skills@latest install canva-app-builder` |
| cobejs | `npx @its-thepoe/skills@latest install cobejs` |
| css-alpha-masking | `npx @its-thepoe/skills@latest install css-alpha-masking` |
| css-border-gradient | `npx @its-thepoe/skills@latest install css-border-gradient` |
| codebase-content-ideas | `npx @its-thepoe/skills@latest install codebase-content-ideas` |
| design-and-refine | `npx @its-thepoe/skills@latest install design-and-refine` |
| design-engineering | `npx @its-thepoe/skills@latest install design-engineering` |
| design-motion-principles | `npx @its-thepoe/skills@latest install design-motion-principles` |
| family-taste | `npx @its-thepoe/skills@latest install family-taste` |
| figma-plugin-builder | `npx @its-thepoe/skills@latest install figma-plugin-builder` |
| globe-gl | `npx @its-thepoe/skills@latest install globe-gl` |
| framer-code-components-overrides | `npx @its-thepoe/skills@latest install framer-code-components-overrides` |
| framer-plugins | `npx @its-thepoe/skills@latest install framer-plugins` |
| gsap | `npx @its-thepoe/skills@latest install gsap` |
| hugeicons | `npx @its-thepoe/skills@latest install hugeicons` |
| iconsax | `npx @its-thepoe/skills@latest install iconsax` |
| market-command-matrix | `npx @its-thepoe/skills@latest install market-command-matrix` |
| matterjs | `npx @its-thepoe/skills@latest install matterjs` |
| pr-tldr | `npx @its-thepoe/skills@latest install pr-tldr` |
| progressive-blur | `npx @its-thepoe/skills@latest install progressive-blur` |
| prototype | `npx @its-thepoe/skills@latest install prototype` |
| root-cause-analysis | `npx @its-thepoe/skills@latest install root-cause-analysis` |
| tailwindcss | `npx @its-thepoe/skills@latest install tailwindcss` |
| tauri-best-practices | `npx @its-thepoe/skills@latest install tauri-best-practices` |
| threejs | `npx @its-thepoe/skills@latest install threejs` |
| unicorn-studio | `npx @its-thepoe/skills@latest install unicorn-studio` |
| vantajs | `npx @its-thepoe/skills@latest install vantajs` |
| write-a-skill | `npx @its-thepoe/skills@latest install write-a-skill` |
| copywriting | `npx @its-thepoe/skills@latest install copywriting` |

Install several at once:

```bash
npx @its-thepoe/skills@latest install alt-text design-engineering hugeicons
```

## Skills

| Package | What it does |
| --- | --- |
| `@its-thepoe/skills` | CLI for installing, syncing, checking, and removing skills |
| `@its-thepoe/alt-text` | Scans image usage and drafts better alt text for review |
| `@its-thepoe/agentic-design-engineering` | Runs adaptive Specify/Plan/Build/Critique/Fix/Verify workflows |
| `@its-thepoe/canva-app-builder` | Builds Canva Apps against SDK docs, UI kit, and review constraints |
| `@its-thepoe/codebase-content-ideas` | Turns real repo work into blog, social, and writing ideas |
| `@its-thepoe/design-and-refine` | Runs a Design Lab style workflow for UI variations and synthesis |
| `@its-thepoe/design-engineering` | Reviews and improves UI craft, motion, easing, and component feel |
| `@its-thepoe/design-motion-principles` | Audits motion and interaction design through multiple design lenses |
| `@its-thepoe/family-taste` | Applies Family Values UI philosophy: simplicity, fluidity, and delight |
| `@its-thepoe/figma-plugin-builder` | Builds Figma plugins (TypeScript, manifest, UI, Dev Mode/codegen, publish) and uses the Figma Plugin API |
| `@its-thepoe/framer-code-components-overrides` | Builds Framer canvas Code Components and Code Overrides (React on canvas) with property controls |
| `@its-thepoe/framer-plugins` | Builds Framer plugins using the Plugin SDK, covering ManagedCollection, CMS sync, and permissions |
| `@its-thepoe/hugeicons` | Sets up Hugeicons Free correctly and resolves exact icon names |
| `@its-thepoe/iconsax` | Sets up Iconsax correctly and resolves exact icon component names |
| `@its-thepoe/market-command-matrix` | Maps competitors by mindshare/resources and chooses a clear market motion |
| `@its-thepoe/pr-tldr` | Writes concise PR summaries with grouped changes, risks, open items, and test plans |
| `@its-thepoe/progressive-blur` | Adds progressive blur overlays for depth and focus |
| `@its-thepoe/prototype` | Generates five distinct UI design iterations in one self-contained HTML file |
| `@its-thepoe/root-cause-analysis` | Diagnoses engineering problems through mechanism chains and violated invariants |
| `@its-thepoe/tailwindcss` | Implements Tailwind CSS (v3/v4) and debugs setup/version issues |
| `@its-thepoe/tauri-best-practices` | Tauri v2 dev/build optimization, capabilities, IPC, and macOS bundle performance |
| `@its-thepoe/write-a-skill` | Helps author and package new Agent Skills |
| `@its-thepoe/copywriting` | Writes and reviews marketing copy, product UX copy, errors, and voice/tone |

Each skill folder is self-contained and has a `SKILL.md` at the root. Most skills also include their own `README.md` and optional references.

## CLI Options

Install several at once:

```bash
npx @its-thepoe/skills@latest install alt-text design-engineering hugeicons
```

Only target specific agents (comma-separated: `codex`, `cursor`, `claude`, `opencode`, `windsurf`):

```bash
npx @its-thepoe/skills@latest install --all --only=codex,cursor,claude
```

Preview actions without changing files:

```bash
npx @its-thepoe/skills@latest install --all --dry-run
```

If **symlinks fail** (often on Windows without dev mode), use **copy** strategy:

```bash
npx @its-thepoe/skills@latest install --all --strategy copy
```

Remove one skill from agent directories:

```bash
npx @its-thepoe/skills@latest remove alt-text
```

Remove all installed skills:

```bash
npx @its-thepoe/skills@latest remove --all
```

## Run the npm Installer from a Local Clone

To run this repository's npm workspace installer locally instead of downloading
the published CLI:

```bash
git clone https://github.com/its-thepoe/skills.git
cd skills
npm install
npm run skills -- install --all
```

Preview local run:

```bash
npm run skills -- install --all --dry-run
```

Manual symlinks — set `SKILLS_ROOT` to your clone and `SKILL_NAME` to the folder name:

```bash
SKILLS_ROOT="$HOME/src/skills"
SKILL_NAME=alt-text
mkdir -p ~/.agents/skills ~/.cursor/skills ~/.claude/skills ~/.config/opencode/skills ~/.codeium/windsurf/skills
ln -sfn "$SKILLS_ROOT/$SKILL_NAME" ~/.agents/skills/"$SKILL_NAME"
ln -sfn "$SKILLS_ROOT/$SKILL_NAME" ~/.cursor/skills/"$SKILL_NAME"
ln -sfn "$SKILLS_ROOT/$SKILL_NAME" ~/.claude/skills/"$SKILL_NAME"
ln -sfn "$SKILLS_ROOT/$SKILL_NAME" ~/.config/opencode/skills/"$SKILL_NAME"
ln -sfn "$SKILLS_ROOT/$SKILL_NAME" ~/.codeium/windsurf/skills/"$SKILL_NAME"
```

## Other Agents (e.g. Gemini / Antigravity)

Official paths vary. After you have a skill folder, symlink or copy it into the directory your product documents (often under `~/.gemini/skills/` or a project `.agent/skills/` path).

## Troubleshooting

| Problem | What to do |
| --- | --- |
| **`npx @its-thepoe/...` → 404 Not Found** | That npm package may not be published or the name may be wrong. Install the skill from GitHub with `npx skills@latest add its-thepoe/skills --skill <skill-name>`, or use the local-clone installer above. |
| **EOTP** | Publish-time only. Run `./scripts/publish-all.sh` in **Terminal.app** — it opens the auth URL, you approve with your security key, press Enter, it continues. Never use `NPM_OTP`. End users never see this when installing. |
| **`check` reports MISSING** | Run `install` or `sync` again; confirm paths like `~/.cursor/skills/<name>` exist. |
| **Symlink errors (Windows)** | Use `--strategy copy`. |
| **Skills don’t appear** | Fully restart the app or reload the window after `install`. |

## Repository Layout (Contributors)

This repo is an npm **workspace** with bucketed skill folders plus [`skills/`](skills/) for the `@its-thepoe/skills` CLI. The buckets are `agent/`, `design/`, `media/`, `meta/`, `tools/`, `web-design/`, and `writing/`. A skill can be installed from GitHub as long as it has a discoverable `SKILL.md`. To distribute it through npm, also add `package.json` (`name`: `@its-thepoe/<folder>`), a short **`README.md`**, list `README.md` in `package.json` **`files`**, add the folder to root **`package.json`** → **`workspaces`**, register it in [`skills/skills.manifest.json`](skills/skills.manifest.json) and [`skills/package.json`](skills/package.json) `dependencies`, then run `npm run validate`.

**Publishing (LOCKED — the path that works):** Terminal.app only:

```bash
npm login && npm whoami && ./scripts/publish-all.sh
```

Never from Cursor. Never pipe `npm publish`. Law: [docs/publish-step-by-step.md](docs/publish-step-by-step.md) · [AGENTS.md](AGENTS.md) · [`.cursor/rules/npm-publish.mdc`](.cursor/rules/npm-publish.mdc).

## Docs

- [Publishing guide](docs/publish-step-by-step.md)
- [Publishing jargon](docs/publishing-jargon.md)
- [Troubleshooting](docs/troubleshooting.md)

## License

MIT
