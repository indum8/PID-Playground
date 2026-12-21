# PID Playground

An interactive educational laboratory for PID control using a simulated rover.

**Live demo:** https://pid-rover-playground.indumathi8795.chatgpt.site

## Features
- Adjustable Kp, Ki and Kd and P, PI, PD and PID presets
- Animated rover path following, error graphs and live controller contributions
- Disturbance scenarios, guided experiments and Python implementation

## Run locally
Open index.html in a browser. No dependencies or build step required.
You can also run `python3 -m http.server 8000` and open http://localhost:8000.

## Model limitations
The simulated rover uses simplified lateral dynamics, not a calibrated physical rover model. Hardware deployment requires actuator constraints, safety checks and tuning.
