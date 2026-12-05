<p align="center">
  <img src="assets/banner.svg" alt="Omni banner" width="100%" />
</p>

<p align="center">
  <b>Omni</b> — See the math. Understand the idea.
</p>

<p align="center">
  <a href="https://github.com/abhanukaushik-ctrlq/omni-visualizer"><img alt="Repo" src="https://img.shields.io/badge/GitHub-omni--visualizer-111111?logo=github"></a>
  <img alt="License" src="https://img.shields.io/badge/License-MIT-76B900">
  <img alt="Stack" src="https://img.shields.io/badge/Stack-HTML%20%7C%20JS%20%7C%20Plotly%20%7C%20Math.js-1f1f1f">
  <img alt="Status" src="https://img.shields.io/badge/Status-MVP-d8c9a7">
</p>

---

## Overview

**Omni** is an interactive math visualizer that turns equations into living 2D and 3D visuals. Built for students, builders, and researchers, it helps you explore surfaces, curves, polar forms, and parametric motion in real time—with live parameters, cinematic 3D orbit, shareable links, and export-ready outputs.

> Math powers everything. Omni makes it visible.

## Live Demo
- **Landing page:** https://abhanukaushik-ctrlq.github.io/visualise_your_way_out/
- **Visualizer:** https://abhanukaushik-ctrlq.github.io/visualise_your_way_out/app.html
- **Product repo:** https://github.com/abhanukaushik-ctrlq/omni-visualizer

## Features

- **Multi-mode visualization**
  - 2D: `y = f(x)`
  - 3D Surface: `z = f(x,y)`
  - Contour maps
  - Polar: `r = f(theta)`
  - Parametric: `x = f(t); y = g(t)`
- **3D animations**
  - Cinematic camera orbit (3D/contour)
  - Live parameter animation
- **Interactive workspace**
  - Tabbed equations
  - Auto-detected parameter sliders
  - Range + resolution controls
  - 2D overlay comparison
- **Analysis & utility**
  - Point evaluation
  - Sampled range/root insights
  - Shareable URL state
  - PNG export + 1-page print view
  - JSON workspace import/export
  - Local autosave
- **Optional AI insight**
  - Connect your own OpenAI-compatible endpoint/key

## Quick Start

```bash
# clone
git clone https://github.com/abhanukaushik-ctrlq/omni-visualizer.git
cd omni-visualizer

# run locally (static)
python3 -m http.server 8080
```

Open:
- `http://localhost:8080/index.html` (landing)
- `http://localhost:8080/app.html` (visualizer)

## Example Equations

| Mode | Example |
|---|---|
| 2D | `y = a * sin(b * x)` |
| 3D | `z = a * sin(sqrt(x^2 + y^2) * b)` |
| Contour | `z = sin(a*x) * cos(b*y)` |
| Polar | `r = a * sin(b * theta)` |
| Parametric | `x = a * sin(3*t); y = b * sin(2*t)` |

## Project Structure

```text
.
├── index.html                 # Omni landing page
├── app.html                   # Interactive visualizer
├── assets/
│   └── banner.svg             # Animated project banner
├── docs/
│   └── OVERVIEW.md            # Product/technical overview
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/pages.yml
│   └── pull_request_template.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE
└── package.json
```

## Tech Stack

- **Plotly.js** — plotting & 3D rendering
- **Math.js** — expression parsing and evaluation
- **KaTeX** — math rendering
- **Vanilla HTML/CSS/JS** — no build step, GitHub Pages ready

## Roadmap

- [ ] Preset galleries (calculus / physics / ML)
- [ ] Scene recording / GIF export
- [ ] More camera + animation controls
- [ ] Collaborative share sessions
- [ ] Plugin system for custom visual modules

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).
