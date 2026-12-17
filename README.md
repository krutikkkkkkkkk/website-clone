# website-clone

[![skills.sh](https://skills.sh/b/krutikkkkkkkkk/website-clone)](https://skills.sh/krutikkkkkkkkk/website-clone)

A Claude skill that rebuilds a live webpage as a clean Next.js + Tailwind project, or tears it down into a design spec.

Most AI clones start from one screenshot. They look roughly right and feel wrong, because the type scale, the spacing and the breakpoints were guessed. This skill reads the real numbers off the live page first, writes them down as a spec, then builds from the spec.

The skill works like a developer would:

1. **Picks a mode.** Client rebuild (their own site, real content kept), reference build (structure kept, brand and content replaced), template (pushed further until it is its own design), or teardown (spec only, no build).
2. **Captures the page in a real browser.** Screenshots at 1440, 768 and 390, hover and open states, motion, and a snippet that pulls colours, fonts, type scale, radii, shadows and section sizes from computed styles.
3. **Writes `CLONE-SPEC.md` before any code.** Tokens named by role, layout, sections, components, motion and assets. A page that reports 23 font sizes gets reduced to the 7 or 8 real ones.
4. **Builds a codebase you can work in.** App Router, TypeScript, tokens in the Tailwind theme, one component per section, content in its own file, fresh semantic HTML instead of pasted builder markup.
5. **Checks its own work.** Screenshots the build at the same three widths, does two passes of fixes, then lists what still differs.

One page per run by default. Ask for the whole site and it reads the sitemap, groups the URLs into page types, confirms the list with you, and builds one type at a time.

## The one rule

Measure, don't guess. Container width, gutters and vertical rhythm cause most of the "something's off" feeling in a clone, and none of them can be read off a screenshot. Everything else in the skill follows from this.

## What it won't do

Layout and structure are fair to study and rebuild. Another company's identity is not.

- Outside a client's own site, the output never carries the source's logo, brand name, copy, photos or illustrations
- No working copies of sign-in, checkout, payment or account pages of a real organisation
- No going around logins, paywalls or bot protection to capture a page
- No hot-linked images, copied font files or copied scripts

## Requirements

- A browser tool: **Claude in Chrome** or the built-in browser in the Claude app, or **Playwright** in Claude Code. Without one the skill falls back to a plain fetch and tells you the spec will be weaker.
- Node.js, to run the Next.js build

## Install

**Any agent (Claude Code, Cursor, Codex and more), recommended**

```bash
npx skills add krutikkkkkkkkk/website-clone
```

**Claude Code, manual**

```bash
git clone https://github.com/krutikkkkkkkkk/website-clone.git ~/.claude/skills/website-clone
```

Or copy the folder into your project's `.claude/skills/` for a project-scoped skill.

**Claude.ai / Cowork**

On this repo page, click **Code → Download ZIP**, then upload that zip where you add skills in Claude. No need to unzip it.

## Use

Just ask, and paste a URL. Some things to try:

- "Clone this page: https://…"
- "Rebuild my client's site on Next.js, keep their content: https://…"
- "How is this site built? Give me a teardown"
- "Use this as the starting point for my studio's homepage, with my brand"
- "Turn this into a template I can sell"
- "Clone the whole site"

## What's inside

```
SKILL.md   the workflow: pick a mode, capture, write the spec, build, compare and fix, whole-site runs, boundaries
```

## Made by

[Krutik Raut](https://infinitylinkage.com), Infinity Linkage. Other skills: [figma-social-post-design](https://github.com/krutikkkkkkkkk/figma-social-post-design), [web-design-deslop](https://github.com/krutikkkkkkkkk/web-design-deslop), [classical-collage-web-design](https://github.com/krutikkkkkkkkk/classical-collage-web-design), [lasting-logo-design](https://github.com/krutikkkkkkkkk/lasting-logo-design).

MIT licensed.
