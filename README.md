# Power / Playfield

An interactive low-poly simulation for learning why AI data-center buildout is a systems problem rather than a GPU-count problem.

Live demo: <https://samay58.github.io/ai-datacenter-buildout-simulation/>

Status: parked. This is a rejected first prototype. See [POSTMORTEM.md](POSTMORTEM.md) before reopening it.

## Run locally

The site is dependency-free. Serve the folder so the canvas and page behave like a real site:

```bash
python3 -m http.server 4173
```

Then open <http://127.0.0.1:4173>.

## Learning design

The simulation teaches one idea through repeated intervention:

> A solved bottleneck is not a solved buildout. The binding constraint moves.

The learner can:

- pause the flow or advance one day at a time;
- change speed without hiding the state transition;
- inspect the live pressure map;
- spend a limited move on grid access, transformers, cooling, or workload flexibility;
- inject a shock and watch the system re-route its pressure;
- switch to Challenge mode and clear three decision windows.

The values are illustrative. The causal framing is grounded in public energy, reliability, facility-design, and semiconductor sources.

## Research basis

- [IEA: Energy and AI](https://www.iea.org/reports/energy-and-ai/executive-summary) and [Electricity 2026: Grids](https://www.iea.org/reports/electricity-2026/grids) for demand growth and mismatched infrastructure clocks.
- [LBNL: 2025 U.S. data-center energy update](https://eta-publications.lbl.gov/publications/united-states-data-center-energy-2025) and [workload water use](https://seta.lbl.gov/publications/water-use-data-center-workloads) for power and cooling context.
- [DOE: distribution transformers](https://www.energy.gov/oe/distribution-transformer-webinar-text-alternative) for the equipment critical path.
- [NERC: 2025 reliability assessment](https://www.nerc.com/globalassets/our-work/assessments/nerc_ltra_2025.pdf) and [computational-load alert](https://www.nerc.com/globalassets/programs/bpsa/alerts/level-3-computational-load-alert.pdf) for large-load reliability.
- [ASHRAE: AI data-center framework](https://www.ashrae.org/technical-resources/ai-data-center-framework/integrated-design-principles) and [NVIDIA: 800 VDC architecture](https://developer.nvidia.com/blog/?p=100571) for density and liquid-cooling design pressure.
- [Micron: fiscal Q2 2026 remarks](https://investors.micron.com/static-files/e089f8c0-065d-47b8-9d02-bfa863cdb357) and [TSMC: 2025 annual report](https://investor.tsmc.com/static/annualReports/2025/english/index.html) for memory and advanced-packaging constraints.

## Design direction

The visual language is a warm, low-poly planning toy: paper, forest, brass, coral, and small physical objects that make invisible infrastructure legible. The animation is deliberately subordinate to the learning loop. Pause, step, and inspect controls are first-class on small screens as well as large ones.

## GitHub Pages

The root `index.html` is ready to serve directly from the `main` branch root.
