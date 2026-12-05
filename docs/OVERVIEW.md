# Omni Overview

Omni is a static, browser-based mathematical visualizer designed to make equations intuitive and interactive.

## Product goals
- Make math visual and explorable
- Keep the experience fast and lightweight
- Support both learning and technical exploration
- Enable sharing and export of visual outputs

## Core modules
- **Landing page (`index.html`)**: Product-facing introduction
- **Visualizer (`app.html`)**: Interactive equation workspace
- **Math engine**: Math.js parsing/evaluation
- **Renderer**: Plotly 2D/3D plotting
- **Rendering math text**: KaTeX

## Supported modes
- 2D: `y = f(x)`
- 3D: `z = f(x,y)`
- Contour: `z = f(x,y)`
- Polar: `r = f(theta)`
- Parametric: `x = f(t); y = g(t)`

## Roadmap ideas
- Saved cloud workspaces
- More preset galleries (physics, calculus, ML)
- Animation timeline/export
- Collaborative sharing
- GPU-accelerated rendering
