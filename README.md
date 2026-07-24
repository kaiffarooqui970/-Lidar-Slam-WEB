<h1 align="center">Real-Time SLAM Visualization</h1>

<p align="center">
  <b>A browser-based, real-time visualization of 2D Simultaneous Localization and Mapping (SLAM).</b><br/>
  A simulated robot drives through an unknown environment, builds an occupancy-grid map of it live, and estimates its own position — the two coupled halves of SLAM running together, in the browser, with zero dependencies.
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="Real-Time SLAM occupancy-grid map being built live" width="900"/>
</p>

<p align="center">
  <em>Live occupancy map: gray = mapped free space · blue = detected walls · black = unexplored · green = the robot and its LiDAR field of view. The panel streams sensor settings, a first-person camera feed, and live localization telemetry.</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Sensors](#sensors)
- [How the SLAM Loop Works](#how-the-slam-loop-works)
- [Features](#features)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [Controls](#controls)
- [Architecture](#architecture)
- [Design Notes & Limitations](#design-notes--limitations)
- [Tech Stack](#tech-stack)

---

## Overview

**SLAM** is the problem a mobile robot faces when it is dropped into an unknown space: it must build a map of the environment *and* keep track of where it is inside that map — at the same time, with each depending on the other. This project makes that process **visible and interactive**.

Everything runs client-side in a single `index.html` — no build step, no server, no libraries. All simulation, ray-casting, occupancy mapping, and pose correction are implemented from scratch. Open the file and watch the map assemble itself in real time.

---

## Sensors

The visualization fuses two simulated sensors, mirroring a typical mobile-robot payload:

| Sensor | Role | Implementation |
|--------|------|----------------|
| **2D LiDAR** *(primary)* | 360° range scanning for mapping & localization | Ray-cast against ground-truth wall segments; each of up to 720 beams returns a distance with tunable Gaussian range noise. Beams that exceed max range report "no return." |
| **Camera** | Forward-facing depth perception | A per-column depth raycast rendered as a first-person "camera feed" strip (à la a depth camera), shown live in the side panel. |

Beam count, maximum range, and range noise are all adjustable **while the simulation runs**, so you can watch map quality degrade under a noisy sensor or sharpen with a denser scan.

---

## How the SLAM Loop Works

Each frame executes the full estimate → sense → correct → map cycle:

```
        ┌─────────────────────────────────────────────────────────┐
        │                                                         │
        ▼                                                         │
  1. MOTION / ODOMETRY   true pose advances; the *estimated* pose │
     advances from odometry with injected Gaussian drift ─────────┤
        │                                                         │
        ▼                                                         │
  2. SENSE               the LiDAR takes a fresh 360° scan        │
        │                                                         │
        ▼                                                         │
  3. SCAN-MATCH          a hill-climb over pose offsets (dx,dy,dθ)│
     finds the correction that best aligns the scan's hit points  │
     with already-occupied map cells → nudges the estimate back ──┤
        │                                                         │
        ▼                                                         │
  4. MAP                 the scan is fused into the occupancy grid│
     in log-odds: cells along each beam marked free, endpoints    │
     marked occupied, values clamped ────────────────────────────┘
```

1. **Motion / Odometry** — The ground-truth robot moves; the robot's *belief* about its pose advances from noisy odometry, so the estimate steadily diverges from the truth. This drift is the core problem SLAM has to fight.
2. **Sense** — The LiDAR ray-casts a full scan against the environment, with per-beam range noise.
3. **Scan-Matching (Localization)** — A greedy search over small pose perturbations `(dx, dy, dθ)` scores how well the current scan's endpoints land on cells the map already believes are occupied, then applies the best correction toward the true pose.
4. **Mapping** — The corrected scan is integrated into an **occupancy grid** stored as log-odds probabilities: every cell the beam passes through gets evidence for *free*, the endpoint cell gets evidence for *occupied*, all clamped to avoid saturation.

The **Localization Error** readout (color-coded green → yellow → red) shows the live gap between the estimated and true pose. Turn odometry drift up and scan-matching down to watch localization fail; reverse them to watch SLAM recover.

---

## Features

- 🛰️ **Real-time 2D LiDAR simulation** — up to 720 beams, ray-cast against arbitrary wall geometry, with adjustable range and Gaussian noise.
- 🗺️ **Live occupancy-grid mapping** — probabilistic log-odds grid built incrementally as the robot explores, rendering free space, walls, and unexplored frontier distinctly.
- 📍 **Localization via scan-matching** — pose correction that counters odometry drift, with a live error metric against ground truth.
- 📷 **First-person camera feed** — a depth-shaded forward view rendered alongside the top-down map.
- 🎛️ **Fully interactive tuning** — change beam count, range, sensor noise, odometry drift, and correction strength *while running*, and see the effect immediately.
- 🤖 **Autonomous exploration** — a wall-following drive mode maps the space hands-free, or take manual control with `WASD` / arrow keys.
- 📊 **Live telemetry** — estimated pose, localization error, cells mapped, percentage explored, and FPS.
- ⚡ **Zero dependencies** — a single self-contained HTML file; nothing to install.

---

## Screenshots

**Occupancy grid with the robot and LiDAR field of view**

The robot (green) and its ground-truth position (red) sit inside the LiDAR cone. Blue cells are detected walls, the gray grid is confirmed free space, and the black region below is the unexplored frontier the robot has not yet sensed.

<p align="center">
  <img src="docs/occupancy-closeup.png" alt="Close-up of the occupancy grid, robot, and LiDAR cone" width="820"/>
</p>

**Mapping in progress**

Early in exploration, the mapped region grows outward from the robot along the LiDAR's range horizon, with wall segments locking in as the sensor confirms them.

<p align="center">
  <img src="docs/mapping-progress.jpg" alt="SLAM map partway through exploration" width="900"/>
</p>

---

## Getting Started

No installation, no build, no dependencies.

```bash
git clone https://github.com/kaiffarooqui970/-Lidar-Slam-WEB.git
cd -Lidar-Slam-WEB
open index.html          # macOS  (or: xdg-open index.html on Linux)
```

Or simply **double-click `index.html`**. Any modern browser works.

> Prefer a local server? `python3 -m http.server 8899` then visit `http://localhost:8899`.

---

## Controls

| Control | Action |
|---------|--------|
| **Auto-explore** | Toggle autonomous wall-following exploration. |
| **Manual** (`WASD` / arrows) | Drive the robot yourself. |
| **Reset map** | Clear the occupancy grid and snap the pose estimate back to truth. |
| **Pause** | Freeze / resume the simulation. |
| **LiDAR beams** | Number of range beams per scan (60–720). |
| **Range** | Maximum LiDAR range in pixels. |
| **Range noise** | Gaussian noise added to each beam's distance. |
| **Odom drift** | Magnitude of odometry error injected into the pose estimate. |
| **Scan-match** | Strength of the scan-matching pose correction. |

---

## Architecture

A single file, organized into clear stages:

```
index.html
├── World model        ground-truth walls as line segments
├── State              true pose, estimated pose, log-odds occupancy grid
├── Sensor model       ray/segment intersection · LiDAR scan · range noise
├── Mapping            log-odds occupancy-grid integration along each beam
├── Localization       greedy scan-matching pose correction
├── Motion             autonomous wall-follower + manual keyboard control
├── Rendering          Canvas 2D: grid, walls, trajectory, LiDAR, robot
├── Camera feed        per-column depth raycast → first-person strip
└── Main loop          requestAnimationFrame: estimate → sense → correct → map
```

---

## Design Notes & Limitations

This is an **educational visualization**, not a production SLAM stack — the goal is to make the algorithm legible, so some deliberate simplifications apply:

- **2D and grid-based.** The world is a set of line-segment walls and the map is a 2D occupancy grid; there is no 3D, no loop-closure graph optimization, and no landmark map.
- **Scan-matching is a lightweight greedy hill-climb**, not a full ICP or particle filter. It corrects small per-step drift well; under heavy sustained drift as the *sole* correction it can accumulate error — which is exactly why the live error metric is exposed as a teaching tool.
- **Sensors are simulated** against known ground-truth geometry rather than captured from hardware, which keeps the demo self-contained and reproducible.

These are natural extension points: swapping the greedy matcher for ICP, adding a particle-filter back-end, or feeding real LiDAR logs would all slot into the same loop.

---

## Tech Stack

- **Vanilla JavaScript** — all simulation and algorithms implemented from scratch
- **HTML5 Canvas 2D** — rendering of the map, sensors, and camera feed
- **No frameworks, no build tools, no dependencies**

---

<p align="center"><sub>Built as a from-scratch demonstration of the SLAM estimate–sense–correct–map loop.</sub></p>
