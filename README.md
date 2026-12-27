# DC Generator Simulator

An interactive single-file electrical machines workbench for exploring DC generator EMF, excitation layouts, circuit currents, voltage drops, and power flow with animated SVG diagrams.

<img width="1895" height="907" alt="img" src="https://github.com/user-attachments/assets/61256d22-fa77-4701-a85d-61676814740e" />

## Features

- **Generated EMF Simulator:** Adjust poles, lap/wave winding paths, flux per pole, speed, and conductors with a spinning rotor and pole-flux brightness cues.
- **Machine Layouts Explorer:** Navigate an interactive classification tree covering separately excited, self-excited, series, shunt, and compound DC generators.
- **Circuit Simulators:** Live sliders, numeric inputs, hover tooltips, and animated current paths for **Shunt**, **Series**, and **Compound (short-shunt and long-shunt)** generators.
- **Power Flow & Efficiency:** Compare generated power against output power, losses, and efficiency, with a stacked breakdown bar and physical-validity checks.
- **Responsive & Accessible UI:** Hash-routed views, keyboard focus indicators, reduced-motion support, and automatic light/dark theming via `prefers-color-scheme`.

## Tech Stack

- **Markup & Styling:** HTML5, CSS3 (CSS Grid, custom properties, responsive breakpoints, SVG animations)
- **Logic:** Vanilla JavaScript (ES6+), hash routing, pointer hover tooltips
- **Typography:** Google Fonts (`Bricolage Grotesque`, `Newsreader`)

## Getting Started

Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No build step or package installation is required.

## Project Structure

```text
dc-generator-analyzer/
├── index.html    # Complete standalone application (markup, styles, SVGs, and calculation logic)
└── README.md     # Project documentation
```

## Notes & Limitations

- Calculations use steady-state algebraic relationships with user-supplied resistances and currents rather than saturation curves or thermal modeling.
- External network access is only needed if you want Google Fonts to load instead of system fallbacks.
