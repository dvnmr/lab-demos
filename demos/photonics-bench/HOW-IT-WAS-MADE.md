# How "Photonics Bench" was made

## Rebuild prompt (paste into another AI)

> Build a single self-contained `index.html` (plain HTML/CSS/JS, no build step) called **Photonics Bench**: a 2D top-down optical-table puzzle drawn on one `<canvas>`.
>
> **Look:** dark theme (`--bg #0d1117`, cards `#161b22`, lines `#30363d`, text `#e6edf3`, muted `#9da7b3`, accent `#58a6ff`, ok `#3fb950`). Header with a "← Back to all demos" link to `../../`, the title, and a segmented level picker (1 · Periscope, 2 · Maze, 3 · Prism, Sandbox). Main area: canvas stage on the left, 360 px control panel on the right; under 880 px width the panel stacks below and the canvas uses `aspect-ratio:5/3` with the goal card placed above it. Add `<link rel="icon" href="data:,">`.
>
> **World:** 1000 × 600 mm table, letterboxed into the canvas (devicePixelRatio aware, ResizeObserver), with breadboard hole dots every 25 mm. Objects: laser (64 × 18 body with a yellow warning label, beam starts 30 mm in front), flat mirrors (74 mm long, drawn with a mount), an equilateral 60° prism (side 130 mm, translucent blue gradient), absorbing walls (14 px thick), and a detector whose front face is a segment of width w (aperture); it only registers light travelling into its front. Table edges absorb.
>
> **Interaction:** pointer events (mouse and touch, `touch-action:none`). Drag an optic body to move it; drag the round handle on a dashed stalk (beyond a mirror's end, past the prism apex, behind the laser/detector) to rotate it; Shift snaps to 1°. Mouse wheel rotates 1° (Shift 0.1°). Arrow keys: left/right rotate, up/down move. Panel: selected-optic name, angle slider (−180…180, step 0.1) and −1°, −0.1°, +0.1°, +1° buttons, plus "angle of incidence on this optic". Locked objects (laser and detector in levels 1–3) say "fixed in this level". Each finished drag or nudge counts as one adjustment.
>
> **Ray tracer:** for each wavelength trace a ray up to 60 segments: nearest intersection among mirror segments, the three prism edges, walls, laser body, detector face and table edges. Orient the normal against the ray. Mirrors: \(r=d-2(d\cdot n)n\), multiply power by the coating reflectance (Aluminium 0.91, Silver 0.97, Dielectric 0.995). Glass: track inside/outside; vector Snell with \(\eta=n_1/n_2\), \(k=1-\eta^2(1-\cos^2\theta_i)\); if k<0 total internal reflection, else transmit \(t=\eta d+(\eta\cos\theta_i-\sqrt{k})n\) and multiply power by \(1-R\), with unpolarised Fresnel \(R=(R_s+R_p)/2\). Stop when power < 1e-4.
>
> **Dispersion (Sellmeier, λ in µm):** BK7 B=(1.03961212, 0.231792344, 1.01046945), C=(0.00600069867, 0.0200179144, 103.560653); SF11 B=(1.73759695, 0.313747346, 1.89878101), C=(0.013188707, 0.0623068142, 155.23629); acrylic \(n^2=1+1.1819\lambda^2/(\lambda^2-0.011313)\). Wavelength→RGB via the usual piecewise visible-spectrum approximation.
>
> **Rendering:** beams drawn with `globalCompositeOperation='lighter'`: a 12 px faint glow, a 2.2 px core and a 0.8 px white centre, alpha scaled by remaining power; glowing spot at the end. White light = 13 rays from 400 to 700 nm every 25 nm. Detector face turns green when hit; on success a green ring expands.
>
> **Levels** (laser at left firing +x, 650 nm, 5 mW):
> 1. Periscope: laser (70,320); walls x=300 y150–600 and x=520 y250–600; detector at (780,545) facing up, aperture 34; three misaligned mirrors at (190,430,20°), (430,500,−35°), (640,250,70°). Goal: 650 nm beam in detector (solution: up at x≈200, across at y≈90, down at x≈780).
> 2. Maze: laser (60,500); walls x=300 y0–380, x=550 y220–600, x=800 y0–380, x=430 y560–600; detector (940,500) facing left; four mirrors. Goal: hit.
> 3. Prism: white light, SF11 prism at (300,300), two mirrors, wall x=620 y260–600, detector (900,120) facing left with a 9 mm slit. Goal: 650 nm arrives and no wavelength ≤575 nm does (needs the prism near minimum deviation, about 34–38°, and a mirror steering the red into the slit; TIR paths cancel dispersion and fail).
> 4. Sandbox: everything movable, wavelength slider, white-light toggle, glass selector.
>
> **Readouts:** detector power (5 mW × transmitted fraction; averaged over rays for white light), path length in m, surfaces hit, n(λ), critical angle \(\arcsin(1/n)\), minimum deviation \(2\arcsin(n\sin 30°)-60°\), adjustment counter, Reset level. A small spectrum strip shows which wavelengths reach the detector (dashed red line at 575 nm in level 3). The goal card shows "✓ solved in N adjustments".
>
> **Text:** "The science" `<details open>` covering reflection, Snell and TIR, Sellmeier dispersion, minimum deviation, Fresnel/coating losses, with KaTeX 0.16.9 auto-render from jsdelivr. Laser-safety note: a real 650 nm 5 mW pointer is Class 3R; never look into the beam or reflections, keep beams below eye level, block strays, wear rated goggles for stronger lasers. Expose `window.__bench` for automated tests.

## Steps taken

1. Cloned `dvnmr/lab-demos`, read `README.md` and `demos.json`, and picked the first unbuilt planned topic, `photonics-bench`.
2. Wrote the canvas ray tracer, Sellmeier/Fresnel optics, drag/rotate interaction, four levels and the panel in one HTML file.
3. Tested headless in Chromium (Playwright) at 1366×820 and 390×844: no console errors, the drag and rotate controls respond, and scripted solutions confirm levels 1 and 2 can be solved. A search over prism angles showed the first level-3 layout could not be solved, so I moved its wall; the search then found only-650 nm solutions near 34–38°. I also checked BK7 n(587.6 nm)=1.5168.
4. Moved the goal card above the canvas on mobile after reviewing screenshots, then added the entry to `demos.json` and published.
