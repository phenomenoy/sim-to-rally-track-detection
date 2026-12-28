# Sim-to-Rally: Simulation-Based Data Generation and Visual-Degradation Robustness Evaluation for Track-Object Detection in Autonomous Racing

> Status: research in progress (proposal stage, June 2026). Not submitted to any venue. No experimental results are claimed yet.

## Background

Object detectors work well on city roads, but high-speed closed-track racing breaks them in specific ways: wide-FOV edge distortion, rain glare, low light, distant small objects, and motion blur from fast approach. Real GT3 onboard data covering these extremes is scarce, expensive, and dangerous to collect, and manual annotation is costly.

This project asks a data question rather than a network-architecture question: can controllable simulation data (Assetto Corsa Competizione, ACC) supplement scarce real GT3 onboard frames, and which simulation variables actually compensate which visual degradation on real test frames?

Three data layers, kept strictly separate to avoid domain confusion:

- **ACC simulation** — controllable FOV (37/45/55/65), weather, time of day, track (Spa, Monza). Seven formal videos recorded so far.
- **Real GT3 onboard frames** — manually annotated, the main real-domain test set.
- **FSOCO** (Formula Student cone dataset) — public auxiliary benchmark only; it is not a substitute for GT3 data.

## Research route

1. **Task definition** — distance boards, track markers, roadside markers, lead vehicle; cones as an auxiliary task for FSOCO comparability.
2. **Simulation data generation** — ACC recording pipeline with controlled variables, frame extraction, YOLO-format conversion.
3. **Training strategies compared** — Real-only, Sim-only, Real+Sim, Sim-pretrain + Real-finetune, plus an FSOCO auxiliary run, all on lightweight YOLOv8n/s.
4. **Degradation-slice evaluation** — not just overall mAP: per-class AP, per-degradation AP (rain / low-light / blur / edge-FOV / cross-track), small-object AP, edge-region miss rate, and two defined quantities: degradation drop ΔAP = APclean − APdegraded, and recovery gain from targeted simulation data.
5. **Failure analysis** — where the Sim-to-Real gap shows up, and where targeted simulation stops helping.

## Known limitations (honest list)

- **No results yet.** This is a proposal with seven recorded simulation videos; training and cross-domain evaluation have not been run. Any robustness claim would be premature.
- **Real GT3 test set is small and hand-annotated** — annotation cost and inconsistent onboard viewpoints limit statistical strength; it supports preliminary validation, not large-scale conclusions.
- **Simulation realism gap** — ACC rendering, camera model, and vehicle dynamics differ from real GT3 onboard footage; domain randomization is limited to FOV/weather/light/track, not textures or sensor noise.
- **FSOCO mismatch** — cone detection on Formula Student tracks does not validate GT3 track-object detection; it only checks pipeline reproducibility.
- **Leakage risk** — consecutive frames from one video must not split across train/test; the split protocol is defined but not yet audited on real data.
- **Scope control** — few classes and a lightweight detector keep it feasible, at the cost of generality.

## Files

- `proposal.md` — full research proposal (Chinese), June 2026.
- Original `.docx` proposal and `.pptx` slides are kept locally by the author (binary files are not in this repo).

## References

FSOCO (Vödisch et al., 2022); CARLA (Dosovitskiy et al., CoRL 2017); Domain Randomization (Tobin et al., IROS 2017); YOLO (Redmon et al., CVPR 2016); Ultralytics YOLOv8; Formula Student Driverless systems (Tian et al., 2018; Alvarez et al., 2022).
