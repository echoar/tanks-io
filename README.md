# Tanks.io

Krunker.io x World of Tanks in HTML5 / Three.js. Instant in-browser 3D tank combat on web & mobile.

* Play Live (GitHub Pages): https://echoar.github.io/tanks-io/
* Architecture & Specs: See ARCHITECTURE.md

---

## Features
- Instant Browser 3D: Lightweight WebGL engine built on Three.js (r128) with zero build steps.
- Dual-Control Support: Full desktop keyboard/mouse and dedicated dual-stick mobile touch interface.
- Tactical Combat: Turret traverse lag, cannon recoil, dynamic dual-reticle aim, and combat abilities (Smoke, Boost, Shield).
- AI Bots: Combat bots with pathfinding, target acquisition, and lead aiming.

---

## Desktop Controls
* WASD: Drive & Steer Hull
* Mouse: Aim Turret
* Left Click: Fire Main Cannon
* Q / E: Manual Turret Slew
* 1 / 2 / 3: Abilities (Smoke / Boost / Shield)

## Mobile Controls
* Left Joystick: Drive & Steer
* Right Joystick: Camera-relative Turret Aim (maintains heading on release)
* Screen Swipe: Camera Look / Pan
* Touch Buttons: Fire & Abilities

---

## Local Development
Clone and run any local static file server:
```bash
git clone https://github.com/echoar/tanks-io.git
cd tanks-io
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```
