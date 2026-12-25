# hep-tools

[日本語](README.ja.md)

Six small apps for particle physics, in Japanese and English. Four are for learning, by looking at events, decays and diagrams yourself: students and teachers anywhere can use them with no research account, no network connection and no physics software, and each opens with a five-minute lesson. Two are for working with your own data, from a ROOT file to a figure for a paper.

## Which one should I open?

### Learn

| I want to… | Tool | Start with |
|---|---|---|
| see how a water Cherenkov detector sees particles as rings of light | **[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor)** | Find a ring, color it by time, and compare a sharp ring with a fuzzy one |
| look at real proton collisions and work out the mass of a particle | **[ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor)** | Select two muons and get 92.617 GeV, close to the Z boson |
| see how a decay looks at rest and in flight | **[Decay Explorer](https://github.com/wtukeigo/decay-explorer)** | Raise the momentum of a π⁰, watch the angle shrink and the mass stay the same |
| read and draw Feynman diagrams, and use them in LaTeX | **[Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board)** | Read e⁺ e⁻ → μ⁺ μ⁻, change the exchanged particle, save `.tex` |

New to particle physics? A good order is HKsim Monitor (what a detector sees), Decay Explorer (why mass can be rebuilt from the products), ATLAS Monitor (from measurements to a particle), then Feynman Drawing Board (how a reaction is described).

### Work with your own data

| I want to… | Tool | Start with |
|---|---|---|
| look inside a ROOT file, apply cuts and make a histogram | **[ROOT Studio](https://github.com/wtukeigo/root-studio)** | Double-click a variable, add a cut, compare before and after |
| turn histograms or a CSV table into a figure for a paper or slides | **[Plot Studio](https://github.com/wtukeigo/plot-studio)** | Choose a style, add a ratio, save a PDF |

ROOT Studio opens its histograms directly in Plot Studio.

## What works where

| | Any computer, browser only | macOS 14 or later, app | With extra software |
|---|---|---|---|
| **HKsim Monitor** | Eight demo events, rotation, time and charge, comparison, lesson | The same | Your own WCSim ROOT files (PyROOT and the matching WCSim library) |
| **ATLAS Monitor** | 19 events from ATLAS open data and simulation, mass exercise, particle lab, quizzes | The same | Your own ATLAS 2020 educational ROOT files (Python with uproot and awkward) |
| **Decay Explorer** | Three decays, two frames, energies and angles, PNG, lesson | The same | – |
| **Feynman Drawing Board** | Editing, 15 examples, simple calculations, `.tex` and JSON | The same | PDF, PNG and SVG (Node.js and TeX) |
| **ROOT Studio**, **Plot Studio** | – | Made on your Mac from the source with one command | They always need your own Python 3.11 or later and a few packages |

Download the ZIP: [HKsim Monitor](https://github.com/wtukeigo/hksim-monitor/releases/latest) · [ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor/releases/latest) · [Decay Explorer](https://github.com/wtukeigo/decay-explorer/releases/latest) · [Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board/releases/latest)

Source only: [ROOT Studio](https://github.com/wtukeigo/root-studio#install) · [Plot Studio](https://github.com/wtukeigo/plot-studio#install)

Each ZIP of the four learning apps holds `Open.html` for the browser and an app for Macs with Apple silicon or Intel. The apps are not notarized by Apple; the browser edition does not need them.

## What the pictures are

- **HKsim Monitor** shows demo light patterns made for teaching. They are neither a physics simulation nor observed data.
- **ATLAS Monitor** labels every event DATA (recorded by ATLAS), MC (ATLAS simulation) or TOY (a teaching model). The events come from the CERN Open Data Portal under CC0 1.0. The tool is unofficial and is not endorsed by ATLAS or CERN.
- **Decay Explorer** shows the kinematics of free particles with schematic lines. It shows no data and no decay probabilities.
- **Feynman Drawing Board** calculates at lowest order only, and says which effects are missing.
- **ROOT Studio** and **Plot Studio** open with made-up examples. After that they show the numbers in your files.

## License

The code is under the MIT License. Data and other material have their own terms, listed in `THIRD_PARTY.md` of each tool.
