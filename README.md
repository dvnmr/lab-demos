# Interactive Lab Demos

Live site: https://dvnmr.github.io/lab-demos/

A growing collection of self-contained, browser-based interactive simulations (physics, electricity, optics, engineering, math). Every demo lives in `demos/<slug>/` as plain HTML/CSS/JS with no build step and no external assets beyond optional CDN libraries, so it runs from GitHub Pages or any static host forever.

## Structure
- `index.html` – hub page; reads `demos.json` and lists every demo.
- `demos.json` – registry: `{slug, title, summary, category, date}` per demo.
- `demos/<slug>/index.html` – the demo itself.
- `demos/<slug>/HOW-IT-WAS-MADE.md` – a prompt you can paste into any AI to rebuild that demo.

## Planned topics (claimed in order; each run builds the first one not yet in demos.json)
1. tesla-workshop – Tesla coil, Wardenclyffe tower, induction motor (3D, three.js)
2. lab-3d – 3D laboratory: printer, microscope, robotic arm, centrifuge, oscilloscope, hologram
3. photonics-bench – steer a 650 nm laser with 3 mirrors into a detector; prism challenge
4. field-and-particle – Navier–Stokes dye fluid + CMS dimuon mass spectrum + quantum wave packet
5. high-voltage-lab – Tesla coil, Jacob's ladder, plasma globe (visual simulation only)
6. ohms-law-circuit – drag-and-drop DC circuit builder with live current/voltage
7. ac-waveforms – phasors, RMS, three-phase power visualizer
8. electric-field-lines – place charges, see field lines and equipotentials
9. double-slit – wave interference and diffraction
10. pendulum-chaos – double pendulum with sensitivity-to-initial-conditions view
11. orbital-mechanics – n-body gravity sandbox with Kepler orbits
12. wave-tank – 2D ripple tank with sources and barriers
13. rc-circuit-scope – RC/RL/RLC charging curves on a virtual oscilloscope
14. magnetic-induction – moving magnet through coil, Faraday's law meter
15. heat-diffusion – paintable 2D heat equation
16. logic-gates – build digital circuits from gates, truth tables
17. fourier-drawing – epicycle Fourier series that draws any shape
18. spring-mass-resonance – driven damped oscillator with resonance curve
19. game-of-life-lab – cellular automata explorer with rule editor
20. electrical-load-calculator – residential panel load calculator (NEC-style, educational)
After the list is exhausted, invent a new, distinct science/engineering demo each time.

## How this repo was made
Built by Perplexity Computer on a recurring schedule. Each run: clone repo, pick next unbuilt topic, write a single-file interactive demo, test it in a headless browser, write HOW-IT-WAS-MADE.md, register it in demos.json, commit, push. GitHub Pages serves the result.
