# Anahata Phase 2: interactive 3D flyby

An interactive 3D model of **Anahata Phase 2** by Ishtika, in Hoskote, Bengaluru. It runs in the browser from one self-contained `index.html` file: all five residential towers, the clubhouse, the grounds and the site lighting.

**Live site:** https://usriva2405.github.io/ishtika-anahata-render/

Open `index.html` in Chrome, Safari, Edge or Firefox on desktop or mobile. It needs an internet connection the first time, to load three.js from the jsDelivr CDN. Nothing else is downloaded: every building, tree and person is generated in code.

## What's in the model

- **Towers A, B, C, D and E**: stilt plus 13 residential levels (G to 12th floor). Floor plans are traced from the brochure block plans.
- **Clubhouse**, with the swimming pool under its double-height hall, as in the sales model.
- **Site**: the perimeter cycling and jogging track, the football turf with a wire fence and floodlights, courts, an amphitheatre, a skating rink, a pets park, a camp fire area, the kids' play area, landscaping, the fire-tender lane, and the entrance gate and security cabin on the east road.
- **Lighting**: 9 m road poles, 3.6 m posts along the tracks and walks, bollards, turf floodlights and lit stilt ceilings. These all light up in the evening and at night.
- **Stilt parking**: perpendicular bays (2.5 × 5.0 m, three cars between columns) with painted lines and wheel stops under every tower face a car can reach, sized for hatchbacks, sedans and SUVs.
- **Traffic**: a mix of hatchbacks, sedans and SUVs. Cars enter from the east road, drive to a free bay, park nose-in, and later reverse out and leave. Inside the gate they keep under 10 km/h, at about 8 km/h on the drive and 4 km/h while parking. On the road they go up to 40 km/h. They stop for anyone in their path, cross the jogging track only at one marked crossing, and wait at the gate for a gap in traffic. Walkers wait for moving cars.
- **Life**: about 170 people walking the tracks, standing in groups and on balconies, plus lit windows at night.

## Features

- **Viewpoints**: ten preset camera positions, plus an automatic flyby.
- **Walk mode**: explore at eye level (1.65 m), with no flying up or down.
- **Time of day and season**: the real sun path for Hoskote in IST, from dawn to night.
- **Speed slider**: separate speeds for flying and walking.
- **Balcony view**: pick any flat to see which amenities its balconies can see and which are blocked by buildings. You can also stand on a balcony and look around.
- **Labels**: names every amenity, plus the clubhouse, the gate, the fire-tender lane and the stilt parking. Each label floats above a gold dot on its spot. Nearer labels sit in front and hide farther ones they would cover, and labels also hide when a building is in the way. Tap or click a label to fly to a view of that feature from about 30 ft (9 m) up. Toggle labels with the Labels button or the L key.
- **Inferred parts**: highlights in orange everything that was estimated rather than read from a drawing.
- **Controls** (the 🎮 button) switches between three styles, which work with touch and mouse:
  - **Tap to go** (default): tap or click a spot to glide there, and drag to look around.
  - **Hold to move**: hold to go forward and slide to steer.
  - **On-screen pad**: a joystick for moving, with ▲ ▼ for up and down.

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
| L | Show or hide labels |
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
| Stilt parking layout, car routes | Assumed: standard 2.5 × 5.0 m bays between the stilt columns | Not from a drawing |
| Windows, planting, equipment, column grid | Inferred | Not from a drawing |

This is an illustrative model, not an architectural drawing.

## Technical notes

- A single HTML file using three.js 0.160 (ES modules through an import map). There is no build step and there are no model files.
- Geometry is procedural. Static boxes are merged per material, and trees, people, poles and lights are instanced, so the page stays light.
- Coordinates are in metres, with +x east and +z south. The data tables at the top of the script define the plans, the tower placements, the site boundary, the clubhouse and the amenities.

## Versions

- **0.9**: the baseline for all future changes, with the controls switch.
- **0.10**: stilt parking bays, moving cars, amenity labels with a toggle, and tap to go as the default control.
- **0.11**: labels ordered nearest first and kept from overlapping, floating on stems; tap a label to fly to it.
- **0.12**: on-screen pad mode, dragging now steers the view (slide left turns left), like hold mode.
- **0.13**: a flat tag shows which flat you are next to (within 3 m), with buttons to step a floor up or down in the same flat, hop to the next balcony left or right round the tower, and jump to another tower on the same floor and facing.
- **0.14**: balcony, floor and tower hops use a quick fade instead of a flight (easier on the eyes), and every hop lands centred on a balcony looking out. Labels no longer draw over the side panel.
- **0.15**: in tap to go, tapping a flat's wall or balcony from within about 90 m puts you on that flat's nearest balcony, centred and looking out, so the flat buttons appear.
