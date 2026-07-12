<div align="center">

# ⚡ Marvel Hand FX Pro

### Become a superhero with just your webcam — no gloves, no sensors, no installs.

**Real-time hand-gesture-controlled Marvel visual effects in a single HTML file.**
Cast Doctor Strange shields, charge Iron Man repulsors, shoot Spider-Man webs,
open portals to other universes, and snap like Thanos — all with your bare hands.

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-00A2FF?logo=google&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas%202D-60%20FPS-orange)
![License](https://img.shields.io/badge/license-MIT-green)

*No frameworks. No build step. No backend. Just open it in a browser.*

</div>

---

## ✨ Demo

Open `index.html`, allow camera access, raise your hand… and the magic begins.
A glowing hologram skeleton locks onto your hand and 9 superpowers are at your fingertips.

## 🖐 The 9 Powers (Gesture Guide)

| # | Gesture | Power | Effect |
|---|---------|-------|--------|
| 1 | 🖐 Open palm | **Mystic Shield** (Doctor Strange) | Spinning golden mandala with runes, counter-rotating rings & sparks on your palm |
| 2 | 🖐🖐 Both palms open | **Energy Link** (Thor vibes) | Crackling lightning arcs jump between your two hands |
| 3 | ✊ Fist | **Repulsor Charge** (Iron Man) | Blue arc-reactor glow builds from 0→100% the longer you hold |
| 4 | ✊ → 🖐 Snap fist open | **MEGA BLAST** | Full-screen repulsor beam + shockwave rings + screen shake + flash |
| 5 | ☝️ Index finger, draw a circle in the air | **Sling-Ring Portal** | A fiery Doctor Strange portal opens where you drew — showing *another universe inside* (5 universes cycle) |
| 6 | 🤟 Index + pinky | **Web Shooter** (Spider-Man) | Web strand fires from your palm and splats into a web pattern — *thwip!* |
| 7 | 👉 Finger gun (thumb + index) | **Energy Bolt** | Golden plasma bolts fire from your fingertip with impact bursts |
| 8 | 💨 Swipe hand fast | **Power Streak** | Motion-blur energy trail follows your hand like a speedster |
| 9 | 🫰 Snap (thumb + middle) | **Thanos Snap** | White flash + dust disintegration drifts across the screen |

**Keyboard:** `H` toggle hologram hands · `M` mute · click once anywhere to enable sound.

## 🚀 Run It Locally (30 seconds)

**Option 1 — just open it**

```
git clone https://github.com/<your-username>/marvel-hand-fx.git
cd marvel-hand-fx
```

Double-click `index.html` (Chrome/Edge recommended) → allow camera → done.

**Option 2 — local server (use this if the camera is blocked)**

```
cd marvel-hand-fx
python -m http.server 8000
```

Then visit **http://localhost:8000/index.html**

**Requirements:** a webcam, Chrome/Edge/Firefox, and an internet connection on first load (the MediaPipe AI model, ~3 MB, loads from CDN and is cached afterwards). Good lighting helps hand detection a lot.

## 🧠 How It Works (The Techniques)

The whole engine is ~700 lines of vanilla JavaScript in one file. Pipeline per frame:

```
Webcam frame ──► MediaPipe Hands (WASM/GPU) ──► 21 landmarks per hand
                                                       │
                     gesture classifier  ◄─────────────┘
                     (finger states + motion history)
                            │
             FX state machine (per hand: charge, cooldowns, trails)
                            │
             Canvas 2D renderer (additive glow compositing, 60 FPS)
                            │
             WebAudio synth (procedural sound, zero audio files)
```

**1. Hand tracking — Google MediaPipe Hands.**
A neural network runs *in the browser* (WebAssembly + GPU) and returns 21 3D landmarks per hand — every knuckle, joint and fingertip, up to 2 hands simultaneously, in real time.

**2. Gesture classification — geometry, not ML.**
Each finger is flagged extended/curled by comparing fingertip→wrist vs middle-joint→wrist distances (scale-invariant, so it works near or far from the camera). The combination of the 5 flags gives the static gesture: open palm, fist, web-shooter, finger gun, pointing.

**3. Motion gestures — trajectory analysis.**
- **Portal circle detection:** the index fingertip trail is stored (60 points). Compute the trail centroid, sum the signed angle swept around it, and check start/end closure. Sweep > 315° with a closed loop = a circle was drawn → portal spawns at the centroid with the drawn radius.
- **Mega blast:** rising-edge detection on the gesture state machine — *fist held (charge builds) → suddenly open* fires the beam with power proportional to charge.
- **Thanos snap:** two-phase detector — thumb+middle tips touching (primed) → within 14 frames the middle finger slams toward the palm while the tips fly apart = snap.
- **Power streaks:** palm velocity over a 10-frame history; above a hand-size-relative threshold, a fading polyline trail renders.

**4. Rendering — pure Canvas 2D with additive compositing.**
All glow is `globalCompositeOperation: 'lighter'` + `shadowBlur`, layered radial gradients, and a particle pool (capped at 900) for sparks, dust and embers. Portals use circular clipping to render a *procedural universe* (gradient nebulae + parallax starfield) inside the ring. Screen shake is a decaying random translate on the whole canvas.

**5. Sound — procedural WebAudio.**
No audio files: every blast, thwip and snap is synthesized live from oscillators with pitch/gain envelopes.

**6. Mirroring.** The feed is mirrored like a real mirror, and landmark x-coordinates are flipped (`x' = 1 − x`) so effects land exactly on your hand.

## 📁 Project Structure

```
marvel-hand-fx/
├── index.html              ← the full app (v3 Pro) — this is the one to open
├── versions/
│   ├── v1-basic.html       ← first build: 3 gestures (shield, repulsor, web)
│   └── v2-multiverse.html  ← experiment: AI background segmentation multiverse
├── README.md
├── LICENSE
└── .gitignore
```

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Hand tracking | [MediaPipe Hands](https://developers.google.com/mediapipe) (21-landmark model, WASM/GPU) |
| Camera | `getUserMedia` + MediaPipe camera_utils |
| Graphics | HTML5 Canvas 2D, additive blending, procedural particles |
| Audio | WebAudio API (procedural synthesis) |
| Language | 100% vanilla JavaScript — zero dependencies, zero build |

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| Camera won't start | Use Option 2 (local server), or check the browser's camera permission for the page |
| Hands not detected | Face a light source; avoid strong backlight; keep hand fully in frame |
| Portal won't open | Point with **only** the index finger and draw a slow, full circle |
| Laggy | Close other tabs; effects auto-degrade via the particle cap |

## 🗺️ Roadmap

- [ ] Two-hand Kamehameha charged beam
- [ ] Grab & throw energy balls between hands
- [ ] Session recording / GIF export
- [ ] Hulk smash shockwave on downward fist slam

## 📜 License

MIT — do whatever you want, a star ⭐ is appreciated.

<div align="center">

*"Dormammu, I've come to bargain."* — build your own magic. 🌀

</div>
