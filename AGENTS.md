# Repository Guidelines

## Project Structure & Module Organization

This is a small static Astro marketing site. The main page lives in `src/pages/index.astro` and the use cases, for readers who do not write code, in `src/pages/use-cases.astro`. The homepage speaks to both readers: plain words and a few of the use cases first (each linked to its longer version), the technical detail and the terminal session further down. Both pages are framed by `src/layouts/Site.astro` (the head, the menu and the footer). Shared styling lives in `src/styles/global.css`. Static assets belong in `public/`. Build output goes to `dist/` and should not be edited by hand.

Release notes live on one permanent `/docs/whats-new/` page, with at most the latest ten releases,
newest first. Update it in place; do not add version-specific content pages or sidebar entries.
Retired URLs redirect to retained sections or GitHub Releases. See `skills/release-notes/SKILL.md`.

Agent skills live in `skills/<skill-name>/SKILL.md`; `skills/index.json` is the searchable catalog. Claude Code discovers them through `.claude/skills/`. Operational guides live in `src/content/docs/docs/`; `scripts/check-docs.mjs` validates the generated documentation.

## Build, Test, and Development Commands

- `pnpm dev`: start the Astro development server.
- `pnpm start`: alias for `pnpm dev`.
- `pnpm build`: create the static production build in `dist/` and validate documentation (also enforced during deployment).
- `pnpm check:docs`: build, then verify internal links, anchors, current release references, navigation, and LLM-readable guides.
- `pnpm preview`: preview the built site locally.

Production deployment is Git-driven: Cloudflare Workers Builds publishes the
assets-only Worker after a push to `main`. There is no local deploy script.

Run `pnpm check:docs` for documentation changes. There is no application test framework. Built-in Node policy tests run before the Astro build;
they cover homepage engine attribution and the installer's closed supported-runtime predicate.
Never execute the public installer to validate it on the operator's machine.

## Coding Style & Naming Conventions

Use two-space indentation for Astro, JSON, CSS, and config files. Keep semantic section classes in the existing BEM-like pattern, such as `hero__wordmark`, `library__item`, and `card-code__head`.

Prefer CSS custom properties from `:root` before adding raw colors, fonts, spacing, or shadows. Keep copy edits in `src/pages/index.astro` and visual changes in `src/styles/global.css`.

**Permanent homepage rule:** never state the Pi version on `/`, including the hero, the install box's release link,
feature cards, metadata, or generated homepage text. Unversioned attribution to Pi is welcome.
Engine versions may appear in the detailed documentation/release pages, not the homepage.
`pnpm check:docs` tests this policy and checks both source and rendered homepage; preserve this guard
for every future release. Update release references from confirmed public releases, not candidates.

## Testing Guidelines

For documentation changes, run `pnpm check:docs` and inspect the affected pages with `pnpm preview` or `pnpm dev`. For visual edits, check desktop and mobile widths. Match command examples and flags to the released CLI's `--help`, and environment variables to the released code. Describe only shipped features, plainly and briefly.

The only public installer is `public/install.sh` (Linux and macOS). Platform lines on the site say only: tested on Linux and macOS; the Docker sandbox on Linux only.

## Commit & Pull Request Guidelines

Recent commits use short, sentence-cased summaries, for example `Update site copy for bazilion 0.1.0 npm release.` Keep commits focused and describe the visible or deployment-relevant change.

Pull requests should include a summary, screenshots for visual changes, relevant issue links, and verification commands. Note deployment/config changes explicitly.

## Security & Configuration Tips

Do not commit `.env`; use `.env.example` for documented variables. Keep public assets free of secrets because everything under `public/` is served directly.

## Agent Skills

Use `skills/` as the source of truth for portable agent skills. Each skill must include `SKILL.md` with YAML frontmatter containing `name` and `description`; add neutral metadata such as `metadata.tags` when useful. Keep tool-specific discovery paths as symlinks or thin adapters.
