# Tanks.io — Architecture & Technical Specification

## 1. Overview & Vision
- Concept: Fast-paced arcade 3D tank combat combining Krunker.io (instant browser access, clean responsive hit feedback, low latency) and World of Tanks (turret traverse vs chassis steering, armor ricochets, tactical abilities).
- Stack: Pure HTML5, WebGL via bundled Three.js (r128), Vanilla JavaScript. Zero external npm dependencies or bundlers required.
- Platform Support: Desktop (Keyboard + Mouse) and Mobile (Dual-Stick Touch + Gestures).

---

## 2. File Structure
```
tanks-io/
├── index.html        # Complete single-file game client (HTML, CSS HUD, WebGL engine, loop)
├── three.min.js      # Bundled local Three.js (r128) library for offline resilience
├── ARCHITECTURE.md   # System architecture, control mechanics, and development roadmap
├── README.md         # Quickstart, controls, and live play links
└── assets/           # In-game screenshots and UI mockups
    ├── Marc_Tanks_IO_Prototype_Preview.png
    └── Marc_Live_Tanks_Fixed_Screenshot.png
```

---

## 3. Core Systems Breakdown (index.html)

### A. Renderer & Scene Setup
- WebGL Context: Uses THREE.WebGLRenderer with antialias: true and mobile fallback configuration.
- Camera Rig: Third-person chase camera mounted behind player tank with pitch, yaw, and distance offset. Supports smooth interpolation (lerp) and mobile drag/swipe camera rotation.
- Lighting: Directional sun light with soft shadow mapping (PCFSoftShadowMap) + ambient fill light.

### B. Controls & Input Mapping
- Desktop:
  - W / S: Throttle (Forward / Reverse).
  - A / D: Hull steering (Yaw rotation).
  - Mouse Movement: Aim turret / crosshair raycasting onto ground plane.
  - Left Click: Fire main cannon.
  - Q / E: Manual turret slew trim.
  - 1, 2, 3: Abilities (1: Smoke Screen, 2: Speed Overdrive, 3: Kinetic Energy Shield).
- Mobile (Dual-Stick Touch):
  - Left Virtual Joystick: Hull drive and steering.
  - Right Virtual Joystick: Turret rotation & aim. Designed 100% camera-relative (UP is forward relative to camera, RIGHT turns right).
  - Aim Persistence: When right joystick is released, turret maintains its last heading instead of snapping back to zero.
  - Screen Swipe Area: Touch drag across upper half of screen rotates the third-person camera independently.
  - Dual Reticle System: 3D cannon bore reticle (where the barrel is actually pointing) + UI aim pip (where you want to shoot) with lock-on indicator when aligned.
  - On-screen Buttons: Touch trigger for firing and dedicated HUD pills for abilities.

### C. Tank Physics & Procedural Construction
- Chassis & Turret: Procedurally assembled from Three.js primitive meshes (BoxGeometry, CylinderGeometry) with distinct hulls, tread covers, turrets, and elevating barrels.
- Turret Traverse: Turret orientation interpolates towards target angle at finite angular velocity (traverseSpeed), creating realistic mechanical turret lag.
- Recoil & Impulse: Firing triggers an impulse backwards on the hull mesh with spring recovery.

### D. Ballistics & Combat Loop
- Projectiles: Physics-simulated cannon shells with velocity, ballistic drop, and collision bounding boxes.
- Damage Model: Direct hits inflict base damage with critical multiplier depending on impact angle.
- Particle VFX:
  - Cannon muzzle flash and smoke puff on fire.
  - Tracer trails on flying rounds.
  - Debris and spark explosions on obstacle/tank impacts.
  - Active smoke screen volumetric particle cloud.

### E. AI Enemy Bots
- State Machine:
  - PATROL: Roam between random waypoints on the arena perimeter.
  - ENGAGE: Rotate hull and traverse turret towards player within line-of-sight threshold.
  - LEAD AIM: Calculate lead angle based on player speed and distance.
  - EVADE: Reverse or flank when taking heavy damage.

---

## 4. Next Iteration Roadmap (For Woody / Machine Hand-off)
1. Multiplayer Backend (Node.js + WebSockets / Colyseus):
   - Extract state update loop to an authoritative server.
   - Client-side prediction for local player drive/aim with server reconciliation.
2. Audio Pipeline (Web Audio API):
   - Engine rumble / tread tracks pitch-shifted by speed.
   - Distinct cannon fire crack, shell flying whistle, explosion impacts, and ricochet pings.
3. Map Features & Obstacles:
   - Procedural destructible brick walls and concrete barriers.
   - Elevated ramps / tactical vantage points.
4. Tank Classes & Customization:
   - Light Tank (High speed, fast reload, fragile).
   - Medium Tank (Balanced combatant).
   - Heavy Tank / Tank Destroyer (Slow turret traverse, heavy frontal armor, massive alpha damage).
