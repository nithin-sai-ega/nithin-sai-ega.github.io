---
layout: page
title: WandPoint
description: Turn an iPhone into a spatial air mouse for a Windows PC
importance: 1
summary: Turns an iPhone into an air mouse for a Windows PC. Point the phone and the cursor follows, while small PyTorch models filter out hand tremor and click recoil and keep learning from everyday use.
tech:
  - Python
  - PyTorch
  - ONNX Runtime
  - OpenCV
  - WebSockets
  - JavaScript
---

**Python, PyTorch, ONNX Runtime, OpenCV, WebSockets, JavaScript** · [Source on GitHub](https://github.com/nithin-sai-ega/WandPoint)

- Built a spatial air mouse that turns an iPhone into a pointer for a Windows PC with no app install: a Safari web page streams the phone's motion sensors at 60 Hz over a TLS-secured WebSocket, and a touch deck on the phone gives left and right click, drag lock, and a scroll strip.
- Designed two small PyTorch models: a temporal convolutional network and a webcam-fusion network. The temporal network cleans up gyro readings and damps the jolt from tapping the screen, cutting angular-rate error from 5.34 to **1.25 °/s** and click-recoil error from 10.16 to **0.72 °/s** on held-out synthetic data, with 0.99 F1 at detecting recoil.
- Exported the models to ONNX for about **0.08 ms** inference; the engine handles each sensor packet in about 0.27 ms, for an estimated 10 ms end-to-end latency.
- Designed the pointing to stay steady: a speed-adaptive tremor filter, a stillness dead zone, pointer acceleration, and One-Euro smoothing keep the cursor still when your hand is, while quick moves pull it back to where the phone points so it never drifts.
- Added personal fine-tuning: it records compact sensor features (never camera images) during normal use and retrains in the background after every 10 new minutes of use, swapping in the new model only if it does measurably better on held-out recent data and passes safety checks, with a one-click revert.
- Added a gesture clutch (tilting the phone toward landscape or laying it flat pauses the cursor), a 9-point calibration wizard, DPI-aware cursor control across multiple monitors, and QR-code pairing through a local certificate authority.
- Built a desktop HUD with live traces from three pointing estimators, a per-stage latency breakdown, and an ablation switch to compare them, plus an optional OpenCV webcam tracker that anchors the pointer when you stand back from the screen.
- Tuned it against real phone sessions by replaying recordings through the engine, halving the cursor-to-phone gap right after a fast move (79 px to 38 px), and wrote 102 automated tests, including an end-to-end run with a simulated phone over a secure WebSocket.
