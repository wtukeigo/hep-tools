# hep-tools

[日本語](README.ja.md)

Three small apps for learning particle physics by looking at events and drawing diagrams yourself. They are for students and teachers anywhere: no research account, no network connection and no physics software. Each one works in Japanese and English and opens with a five-minute lesson.

## Which one should I open?

| I want to… | Tool | Start with |
|---|---|---|
| see how a water Cherenkov detector sees particles as rings of light | **[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor)** | Find a ring, color it by time, and compare a sharp ring with a fuzzy one |
| look at real proton collisions and work out the mass of a particle | **[ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor)** | Select two muons and get 92.617 GeV, close to the Z boson |
| read and draw Feynman diagrams, and use them in LaTeX | **[Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board)** | Read e⁺ e⁻ → μ⁺ μ⁻, change the exchanged particle, save `.tex` |

New to particle physics? A good order is HKsim Monitor (what a detector sees), ATLAS Monitor (from measurements to a particle), then Feynman Drawing Board (how a reaction is described).

## What works where

| | Any computer, browser only | macOS 14 or later, app | With extra software |
|---|---|---|---|
| **HKsim Monitor** | Eight demo events, rotation, time and charge, comparison, lesson | The same | Your own WCSim ROOT files (PyROOT and the matching WCSim library) |
| **ATLAS Monitor** | 19 events from ATLAS open data and simulation, mass exercise, particle lab, quizzes | The same | Your own ATLAS 2020 educational ROOT files (Python with uproot and awkward) |
| **Feynman Drawing Board** | Editing, 15 examples, simple calculations, `.tex` and JSON | The same | PDF, PNG and SVG (Node.js and TeX) |

Download the ZIP: [HKsim Monitor](https://github.com/wtukeigo/hksim-monitor/releases/latest) · [ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor/releases/latest) · [Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board/releases/latest)

Each download holds `Open.html` for the browser and an app for Macs with Apple silicon or Intel. The apps are not notarized by Apple; the browser edition does not need them.

## What the pictures are

- **HKsim Monitor** shows demo light patterns made for teaching. They are neither a physics simulation nor observed data.
- **ATLAS Monitor** labels every event DATA (recorded by ATLAS), MC (ATLAS simulation) or TOY (a teaching model). The events come from the CERN Open Data Portal under CC0 1.0. The tool is unofficial and is not endorsed by ATLAS or CERN.
- **Feynman Drawing Board** calculates at lowest order only, and says which effects are missing.

## License

The code is under the MIT License. Data and other material have their own terms, listed in `THIRD_PARTY.md` of each tool.
