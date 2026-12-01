# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an MkDocs-based educational course website on **Ethics in Modern Society**, focusing on data-driven ethical analysis, systems thinking, and advocacy for positive change. The course teaches students to measure harm, gather unbiased data, analyze complex systems, identify leverage points, and design effective advocacy strategies.

**Live Site**: https://dmccreary.github.io/ethics-course/

## Build and Development Commands

### Local Development
```bash
# Serve the site locally with live reload
mkdocs serve
# Site will be available at http://localhost:8000

# Serve with specific address (alternative)
timeout 5s mkdocs serve --dev-addr=127.0.0.1:8000
```

### Production Build
```bash
# Build the static site
mkdocs build
# Output will be in the site/ directory
```

### Deployment
The site is built and deployed via GitHub Actions (`.github/workflows/docs.yml`)
on every push to `main`, using `zensical build --clean`. GitHub Pages source
is set to "GitHub Actions." The `site/` directory is gitignored and never
committed; it's only ever the ephemeral output of a local build or the CI job.

This project also builds with **Zensical**, the Rust-based successor to
MkDocs from the Material team (`zensical build`/`zensical serve`, in the
`zensical` conda env — not the `mkdocs` env, since `mkdocs-material`'s
`pymdown-extensions` pin conflicts with Zensical's). `mkdocs build --strict`
remains the authoritative local check (catches nav/link breaks Zensical
doesn't flag); `zensical build -s` is the faster one to iterate with. Never
start or kill `mkdocs serve`/`zensical serve` — the author runs those in
their own terminal.

## Content Structure

### Chapter Organization
Content is organized into 8 sequential chapters in `docs/chapters/`:
1. **01-introduction** - Data-driven ethics introduction
2. **02-measuring-harm** - Frameworks for quantifying harm (includes sub-pages: ranking.md, scorecard.md)
3. **03-data-gathering** - Ethical data collection methods
4. **04-impact-analysis** - Mapping impact networks
5. **05-systems-thinking** - Root cause analysis and systems archetypes
6. **06-looking-for-leverage** - Donella Meadows' leverage points framework
7. **07-advocating-for-change** - Advocacy strategies and behavioral economics
8. **08-capstone-project** - Data-driven ethical reform project

Each chapter follows the pattern: `docs/chapters/[number]-[name]/index.md`

### Interactive Simulations
Located in `docs/sims/` - interactive MicroSimulations for hands-on learning (e.g., ranking simulation for comparing industry harm).

### Generative AI Prompts
The `docs/prompts/` directory contains prompt templates for generating course content:
- `glossary.md` - Specifications for glossary term format and creation
- `learning-graph/` - Prompts for concept enumeration and dependency mapping

## MkDocs Emoji Extension

The `pymdownx.emoji` extension is configured in `mkdocs.yml` to enable:
- Material Design icons (`:material-brain:`, `:material-chart-bubble:`)
- Octicons (`:octicons-arrow-right-24:`)
- Standard emoji shortcodes

This is required for `docs/sims/index.md` to render the arrow icons in the MicroSim cards.

## Social Preview Images

Per-page Open Graph / Twitter card images are driven by a page's own `image:`
frontmatter, rendered via a theme override at `overrides/main.html`
(`theme.custom_dir: overrides` in `mkdocs.yml`). This replaced a custom
**social_override** MkDocs plugin (`plugins/social_override.py` +
`setup.py`), which worked under MkDocs but had no Zensical equivalent
(`hooks:`/custom plugins aren't supported there) — removed during the
Zensical migration. Any page with `image:` frontmatter also needs
`social: {cards: false}` frontmatter, since the `social` plugin's own
auto-generated card has no per-page way to disable itself otherwise and
would otherwise double-emit `og:image`/`twitter:image` tags alongside the
override's.

## Content Conventions

### Glossary Terms
When adding glossary terms to `docs/glossary.md`, follow this format:
```markdown
#### Term Name

[Single sentence definition.]

[1-3 sentences explaining why the term is important.]

**Example:** Example of usage in the course.
```

Terms should be:
- In alphabetical order
- Defined for high school student comprehension level
- Precise, concise, distinct, non-circular
- Free of business rules

### Navigation Structure
The site navigation is explicitly defined in `mkdocs.yml` under the `nav:` section. When adding new pages:
1. Create the markdown file in the appropriate directory
2. Add the entry to `mkdocs.yml` navigation in the correct position
3. Follow the existing naming pattern (chapters use numbered prefixes)

### Files Not in Navigation
Some files are built to HTML but intentionally excluded from the navigation menu:
- `chapters/08-fairness/claude.md`
- `chapters/08-fairness/deepseek.md`
- `chapters/08-fairness/grok.md`
- `chapters/08-fairness/openai.md`

These files will show as INFO messages during `mkdocs build` - this is expected behavior.

## Key Learning Frameworks Referenced

The course emphasizes:
- **Social cost accounting** and life-cycle analysis
- **DALYs** (Disability-Adjusted Life Years) for harm measurement
- **Causal loop diagrams** and systems archetypes
- **Donella Meadows' leverage points** framework
- **Behavioral economics** for intervention design
- Visual learning through charts, graphs, and graphical storytelling

## File Patterns to Ignore

- `site/` - Built output (tracked in git, but regenerated on each build)
- `.cache/` - MkDocs cache
- `.DS_Store` - macOS metadata
- `~$*` - Temporary Office files
