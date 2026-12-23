# Protein Universe

AI-assisted protein biology posters and a reusable Codex skill, by **Afraim Mario**.

An undergraduate's exploration of molecular biology through scientific illustration: folds, molecular machines, protein chemistry, and ways of seeing the proteome.

## Start here

- **Gallery:** [Protein Universe website](https://posters.afraim.me/)
- **Browse:** [Poster catalog](CATALOG.md)
- **Create:** [Beginner's guide](docs/GETTING_STARTED.md)
- **Understand the limits:** [Scientific review notes](docs/SCIENTIFIC_REVIEW.md)
- **Reuse:** [License and attribution](LICENSE.md)
- **Contribute:** [Corrections and contributions](CONTRIBUTING.md)

## The story

I bought a physical hardcover copy of *Immune* by Philipp Dettmer, which a friend brought from the United States to Egypt. Its illustrations, together with the motion graphics in Kurzgesagt’s videos, stayed with me. Buying a collection of the studio's posters was outside my budget, so I began exploring how to create posters about the proteins and molecular processes that fascinate me.

Working with Codex and image generation, I developed a reusable workflow for choosing a scientific story, designing a consistent composition, consulting structural references, and iteratively reviewing the images. This repository shares the workflow and its outputs.

The visual inspiration is [Kurzgesagt — In a Nutshell](https://kurzgesagt.org/). This independent project is not affiliated with or endorsed by Kurzgesagt. A reusable AI skill does not reproduce the expertise and craft of their designers. Original Kurzgesagt poster images are not distributed here.

## What this contains

`gallery/` builds the independent static gallery. GitHub Actions generates responsive WebP previews, preserves full-resolution PNG downloads, checks links and file integrity, and deploys to GitHub Pages. See [gallery maintenance](gallery/README.md).

The skill is at `.agents/skills/artifact-template-protein-universe-posters/`. It includes instructions, visual references from this generated series, a design specification, and review guidance. It does not include an image model, API credentials, or free access to a generation service.

`posters/` contains selected PNGs and accompanying prompt/source records. `catalog.json` is the index the gallery is built from. The first four entries are the launch selection; the remaining eleven form the wider collection of 15.

## Scientific status

These are AI-assisted schematic illustrations, not coordinate-based molecular renders, experimentally validated figures, or calculated property maps. Generation-time checks caught and corrected some errors; they do not establish independent scientific validation. Consult each poster's notes before using it to teach. Corrections are welcome.

On 2026-10-28, the 11 downloads published at that time and their matching skill references were replaced with the author-selected enhanced PNGs. Download paths remain stable. `catalog.json` records dimensions, byte sizes and SHA-256 checksums. These are raster enhancements, not vector masters or independently validated scientific figures. See each poster’s notes for version history and known issues.

## Reuse

Afraim Mario makes the original material in this repository available under **CC BY 4.0**, to the extent he holds applicable rights. You may share and adapt it, including commercially, with appropriate credit, a license link, and an indication of changes. Third-party linked publications, trademarks, and original studio artwork are not covered by this grant. See [LICENSE.md](LICENSE.md).
