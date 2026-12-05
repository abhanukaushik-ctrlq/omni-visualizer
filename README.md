# Omni — Interactive Equation Visualizer

**Omni** is a sophisticated, browser-based math visualizer for exploring equations in 2D, 3D, polar, parametric, and contour modes. Built as a static MVP (no build step) and ready for GitHub Pages.

## Live MVP
- **Landing page:** https://abhanukaushik-ctrlq.github.io/visualise_your_way_out/ (original repo)
- **Visualizer app:** https://abhanukaushik-ctrlq.github.io/visualise_your_way_out/app.html
- **New repo (product face):** https://github.com/abhanukaushik-ctrlq/omni-visualizer

## Features
- **Multiple visualization modes:** 2D (`y=f(x)`), 3D surface (`z=f(x,y)`), contour, polar (`r=f(theta)`), parametric (`x=f(t); y=g(t)`).
- **3D animation:** cinematic camera orbit for 3D/contour views + parameter animation.
- **Tabbed workspace:** Create, rename, and manage multiple equation tabs.
- **Live parameter sliders:** Auto-detects free parameters (e.g., `a`, `b`, `k`) and updates plots in real time.
- **Plot controls:** Adjustable range and resolution for speed vs. quality.
- **2D overlay:** Compare a second function on the same 2D plot.
- **Analysis tools:** Local range/root/sign-change sampling and point evaluation.
- **Shareable links:** Copy a URL that encodes the current equation/mode/params.
- **Export options:** Export high-resolution PNG and 1-page print/PDF view.
- **Workspace persistence:** Autosaves tabs and settings to localStorage; import/export workspace JSON.
- **Optional AI insight:** Connect your own OpenAI-compatible endpoint/key in settings for explanations.
- **Responsive UI:** Works on desktop and mobile.

## Quick start
1. Open `index.html` (landing) or `app.html` (visualizer) in a browser.
2. Enter an equation in the omnibox.
3. Pick a mode and adjust parameters/range.

## Example inputs
- 2D: `y = a * sin(b * x)`
- 3D: `z = a * sin(sqrt(x^2 + y^2) * b)`
- Contour: `z = sin(a*x) * cos(b*y)`
- Polar: `r = a * sin(b * theta)` (set range to `0` to `6.28318`)
- Parametric: `x = a * sin(3*t); y = b * sin(2*t)` (set range to `0` to `12.566`)

## Tech
- [Plotly.js](https://plotly.com/javascript/) for plotting
- [Math.js](https://mathjs.org/) for parsing/evaluation
- [KaTeX](https://katex.org/) for math rendering

## Notes
- AI analysis is optional and uses the API endpoint/key you provide (stored locally in your browser).
- This is a static MVP; no server or build step required.
