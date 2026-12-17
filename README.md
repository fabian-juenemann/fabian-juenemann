# Fabian Juenemann

I build AI tools that keep people in charge, and test that approach on independent open-science projects where every result stays checkable. Based in Berlin.

## Featured: *When Stars Grow Dark*

[![When Stars Grow Dark - interactive 3D ESA Gaia DR4 documentary](https://raw.githubusercontent.com/fabian-juenemann/when-stars-grow-dark/main/assets/og-preview.jpg)](https://fabian-juenemann.github.io/when-stars-grow-dark/)

An independent screening of 7.075 TB of ESA Gaia DR4 bulk epoch photometry turned into a live 3D browser documentary: 46,337 Gaia DR4 run-list stars screened through six fail-closed artefact tests, 1,914 AI-screened stars plus 1 known eclipsing-binary benchmark (1,915 walkable stars), and 50 narrated stories. Screened entries remain candidates, not established discoveries; independent verification is welcome.

[Launch live 3D documentary](https://fabian-juenemann.github.io/when-stars-grow-dark/) · [Watch 7-minute video (YouTube)](https://www.youtube.com/watch?v=ux_3wsRlPhg) · [Source repo](https://github.com/fabian-juenemann/when-stars-grow-dark) · [Dataset release v1.0.0 (11 files, 1.04 GiB)](https://github.com/fabian-juenemann/gaia-dr4-dip-candidates/releases/tag/v1.0.0)

*Code: Apache-2.0. Derived catalogue files and frozen weights: CC BY-NC 4.0. Gaia source data: ESA/Gaia/DPAC (CC BY-NC 3.0 IGO). Zenodo DOI: [`10.5281/zenodo.25324447`](https://doi.org/10.5281/zenodo.25324447).*

### Under the hood

- **[gaia-dr4-dip-candidates](https://github.com/fabian-juenemann/gaia-dr4-dip-candidates)** - Reproducible Python screening pipeline behind the documentary: six fail-closed artefact tests, Detector v2.1 inference, and a one-command verifier (Apache-2.0 code; mirrors the 11 CC BY-NC 4.0 `v1.0.0` dataset and frozen-weight files).
- **[salt-engine](https://github.com/fabian-juenemann/salt-engine)** - Custom lightweight WebGL2 3D toolkit (`saltkit-webgl`, 62.8 KB gzipped core, JavaScript, Apache-2.0) built for integrated GPUs, Code-Mode MCP, and headless AI-agent verification.

## AI tools (all Apache-2.0)

Independent, local-first tools focused on verifiable results and human control (separate from the Gaia DR4 dataset above):

- **[scaled-thinking-plugin](https://github.com/fabian-juenemann/scaled-thinking-plugin)** - Free, local-first AI toolkit (6 bilingual skills, 16 packs, JavaScript) built around verifiable outputs and named methods you can keep using without AI.
- **[open-research-loops](https://github.com/fabian-juenemann/open-research-loops)** - Parallel, vendor-agnostic research loops for open science, autonomous or coached (Python).
- **[present-together](https://github.com/fabian-juenemann/present-together)** - Co-design interactive presentations with AI, from core message to tested live activities (JavaScript).

## How I build with AI

- **You decide, not the model.** Goals, limits, and final verdicts stay with the person.
- **Check, don't trust.** Results ship with evidence, tests, or a second opinion so you can verify them.
- **Nothing hidden.** Unchecked claims stay marked as unchecked, and methods remain reusable without AI.

Full set of principles: [how people stay in charge](https://github.com/fabian-juenemann/fabian-juenemann/blob/main/docs/how-people-stay-in-charge.md).

## Contact

- Web: [fabian-juenemann.com](https://fabian-juenemann.com) · [scaled-thinking.com](https://scaled-thinking.com)
- Email: contact@fabian-juenemann.com
