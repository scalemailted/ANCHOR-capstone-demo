# Capstone Grid Rover Demo (Browser)

This folder contains a **standalone browser demo** for a basic version of the capstone:

- **One rover** moving in a **grid (default 10×10 tiles)**
- A **time-varying vector field** per tile (currents)
- A **time-varying ROI scalar field** per tile (targets / value map)
- Optional **JSON import** for the tile matrices over time

## Files

- `capstone_grid_rover_demo.html` — the app (open in a browser)
- `sample_env.json` — an example imported environment (currents + ROI over time)

## Run

1. Download both files.
2. Open `capstone_grid_rover_demo.html` in Chrome/Firefox/Edge.
3. In the app, load `sample_env.json` using **Import → Choose file**.
4. Check **Use imported field**.

## Controls

- **Play/Pause**, **Step**, **Reset**
- Arrow keys (**↑ ↓ ← →**) command the rover (when Autopilot is OFF)
- **Autopilot**: a simple greedy controller that climbs the ROI field

The rover’s motion is:
`rover_velocity = command_velocity + drift_gain * current_vector`

## Import JSON format

The app expects:

```json
{
  "meta": {
    "name": "My Environment",
    "gridSize": 10,
    "dt": 0.1,
    "wrap": true,
    "units": {"vector":"tiles/sec", "roi":"0..1"}
  },
  "frames": [
    {
      "t": 0.0,
      "vector": [
        [[u00, v00], [u01, v01], ...],
        ...
      ],
      "roi": [
        [r00, r01, ...],
        ...
      ]
    },
    ...
  ]
}
```

### Notes

- `vector[y][x]` must be a 2-element list `[u, v]`
- `roi[y][x]` must be a number in `[0, 1]` (the demo clamps values)
- `gridSize` must currently match the demo’s `gridN` (defaults to **10**).  
  (It’s easy to extend the code to resize dynamically.)

## Export

Click **Export Log** to download `rover_trace_log.json`, which contains a time-stamped rover trajectory and ROI values at the rover position.

