# Anahata Phase 2: interactive 3D flyby

An interactive 3D model of **Anahata Phase 2** by Ishtika, in Hoskote, Bengaluru. It runs in the browser from one self-contained `index.html` file: all five residential towers, the clubhouse, the grounds and the site lighting.

Open `index.html` in Chrome, Safari, Edge or Firefox on desktop or mobile. It needs an internet connection the first time, to load three.js from the jsDelivr CDN. Nothing else is downloaded: every building, tree and person is generated in code.

## What's in the model

- **Towers A, B, C, D and E**: stilt plus 13 residential levels (G to 12th floor). Floor plans are traced from the brochure block plans.
- **Clubhouse**, with the swimming pool under its double-height hall, as in the sales model.
- **Site**: the perimeter cycling and jogging track, the football turf with a wire fence and floodlights, courts, an amphitheatre, a skating rink, a pets park, a camp fire area, the kids' play area, landscaping, the fire-tender lane, and the entrance gate and security cabin on the east road.
- **Lighting**: 9 m road poles, 3.6 m posts along the tracks and walks, bollards, turf floodlights and lit stilt ceilings. These all light up in the evening and at night.
- **Life**: about 170 people walking the tracks, standing in groups and on balconies, plus lit windows at night.

## Features

- **Viewpoints**: ten preset camera positions, plus an automatic flyby.
- **Walk mode**: explore at eye level (1.65 m), with no flying up or down.
- **Time of day and season**: the real sun path for Hoskote in IST, from dawn to night.
- **Speed slider**: separate speeds for flying and walking.
- **Balcony view**: pick any flat to see which amenities its balconies can see and which are blocked by buildings. You can also stand on a balcony and look around.
- **Inferred parts**: highlights in orange everything that was estimated rather than read from a drawing.
- **Controls** (the 🎮 button) switches between three styles, which work with touch and mouse:
  - **Hold to move**: hold to go forward and slide to steer.
  - **On-screen pad**: a joystick for moving, with ▲ ▼ for up and down.
  - **Tap to go**: tap or click a spot to glide there.

## Keyboard

| Key | Action |
| --- | --- |
| Drag | Look around (double-click to lock the mouse) |
| W A S D | Move |
| E / Q | Up / down |
| Shift | Faster |
| 1–9 | Viewpoints |
| F | Auto flyby |
| G | Walk mode |
| V | Balcony view |
| T | Time +1 hour |
| P | Show or hide people |
| X | Inferred parts |
| Esc | Menu |

## Accuracy and sources

| Part | Source | Accuracy |
| --- | --- | --- |
| Tower B | Traced from the B block plan, with the scale calibrated on the printed room sizes | Within about 3% |
| Towers A, D and E | Traced from their block plans | About ±5% |
| Tower C | Reuses Tower B's plan, which the brochure shows as almost identical | Same as Tower B |
| Tower positions, amenities, tracks, clubhouse footprint | Site plan and its legend | About ±3 m |
| Clubhouse heights, entrance gate, lighting layout | Estimated from the 1:100 sales model video and brochure renders | Estimated |
| Floor height | Assumed | 3.0 m per floor, 3.3 m stilt |
| Windows, planting, equipment, column grid | Inferred | Not from a drawing |

This is an illustrative model, not an architectural drawing.

## Technical notes

- A single HTML file using three.js 0.160 (ES modules through an import map). There is no build step and there are no model files.
- Geometry is procedural. Static boxes are merged per material, and trees, people, poles and lights are instanced, so the page stays light.
- Coordinates are in metres, with +x east and +z south. The data tables at the top of the script define the plans, the tower placements, the site boundary, the clubhouse and the amenities.

## Versions

This repository starts from **draft 0.9**, the baseline for all future changes.
