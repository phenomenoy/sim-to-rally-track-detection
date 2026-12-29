# Sim-to-Rally: Simulation-Based Data Generation and Visual-Degradation Robustness Evaluation for Track-Object Detection in Autonomous Racing

A research-in-progress project by Xianshen Hu (Hunan University of Technology and Business), proposal stage since June 2026. **No formal paper yet, not submitted to any venue, and no experimental results are claimed.** This README explains the background, motivation, and research route in full, including what is not yet done.

---

## Background

Object detectors trained on city-road data work well at urban speeds and moderate fields of view. A closed racing track at GT3 speed breaks the same detector in specific, repeatable ways:

- **Wide-FOV edge distortion** — braking boards and track markers enter the frame at the periphery, where lens distortion stretches them most.
- **Rain glare and low light** — wet asphalt reflects headlights and floodlights; dusk and night sessions drop contrast exactly when braking references matter.
- **Distant small objects** — a distance board must be read hundreds of metres before the corner, when it occupies a handful of pixels.
- **Motion blur from fast approach** — at racing closing speeds, consecutive frames change scale faster than urban datasets ever show.

Real GT3 onboard data covering these extremes is scarce. Collecting it is expensive and dangerous, onboard viewpoints are inconsistent between cars and sessions, and manual annotation of high-speed footage is costly. A detector team cannot simply "collect more real data" for the conditions that matter most.

## Motivation: a data question, not an architecture question

Most lightweight-detection work asks how to make the network smaller. This project asks the prior question: **where does the training data for rare, dangerous visual conditions come from, and how do we know it helped?**

Racing simulation offers a controlled alternative. In Assetto Corsa Competizione (ACC), field of view, weather, time of day, and track can be varied one at a time — exactly the variables that degrade real onboard detection, and exactly the variables that cannot be controlled on a real circuit. If targeted simulation data can compensate a named degradation on real test frames, that is a cheap, safe, repeatable way to harden a detector. If it cannot, knowing where it stops helping is equally valuable, because it tells the team which conditions still require real data.

That is why the evaluation is organised by **degradation slice** rather than a single mAP number: the claim to test is never "simulation helps" in general, but "this simulation variable recovers this degradation, by this much, on real frames."

## Research questions

1. Which visual degradations (edge-FOV distortion, rain glare, low light, small objects, motion blur, cross-track shift) cause the largest detection drop on real GT3 onboard frames?
2. Can controllable ACC simulation data, generated per degradation, recover part of that drop when mixed with or used to pre-train before real data?
3. Where does the Sim-to-Real gap remain — which degradations does simulation fail to compensate, and why?

## Data design: three layers, kept strictly separate

Domain confusion is the easiest way to fool yourself in Sim-to-Real work, so the three data layers never mix roles:

- **ACC simulation** — the controllable training supplement. FOV 37/45/55/65, weather, time of day, tracks (Spa, Monza). Seven formal videos recorded so far (Spa, May 2026).
- **Real GT3 onboard frames** — manually annotated, and the **main real-domain test set**. Every robustness claim must be measured here, never on simulation frames.
- **FSOCO** (Formula Student cone dataset) — a public auxiliary benchmark only, used to check pipeline reproducibility. Cone detection on Formula Student tracks does not validate GT3 track-object detection, and the project does not treat it as a substitute.

Detection targets: distance boards, track markers, roadside markers, and the lead vehicle; cones are an auxiliary task for FSOCO comparability.

## Research route

1. **Task definition** — classes above, annotation rules, and a split protocol that keeps consecutive frames from one video out of both train and test.
2. **Simulation data generation** — ACC recording pipeline with controlled variables, frame extraction, YOLO-format conversion.
3. **Training strategies compared** — Real-only, Sim-only, Real+Sim, Sim-pretrain + Real-finetune, plus an FSOCO auxiliary run, all on lightweight YOLOv8n/s so the comparison is about data, not model size.
4. **Degradation-slice evaluation** — per-class AP, per-degradation AP (rain / low-light / blur / edge-FOV / cross-track), small-object AP, edge-region miss rate, and two defined quantities: degradation drop ΔAP = APclean − APdegraded, and recovery gain from targeted simulation data.
5. **Failure analysis** — where the Sim-to-Real gap shows up, and where targeted simulation stops helping.

## Expected contributions (hypotheses, not results)

- A degradation-slice evaluation protocol for track-object detection that reports *which condition* breaks the detector, not only average accuracy.
- Evidence, positive or negative, on whether per-degradation simulation data recovers real-domain performance, and at what mixing ratio.
- A documented Sim-to-Real gap analysis for ACC-to-GT3 transfer, usable by anyone deciding between simulation and real data collection.

None of these are claimed yet. Training and cross-domain evaluation have not been run.

## Known limitations (honest list)

- **No results yet.** This is a proposal with seven recorded simulation videos. Any robustness claim would be premature.
- **Real GT3 test set is small and hand-annotated** — annotation cost and inconsistent onboard viewpoints limit statistical strength; it supports preliminary validation, not large-scale conclusions.
- **Simulation realism gap** — ACC rendering, camera model, and vehicle dynamics differ from real GT3 onboard footage; domain randomization is limited to FOV/weather/light/track, not textures or sensor noise.
- **FSOCO mismatch** — auxiliary benchmark only, as stated above.
- **Leakage risk** — the frame-split protocol is defined but not yet audited on real data.
- **Scope control** — few classes and a lightweight detector keep the project feasible, at the cost of generality.

## Materials

- `proposal.md` — full research proposal (Chinese), June 2026: background, data design, evaluation protocol, and limitations in detail.
- `proposal_en.md` — full research proposal (English translation), June 2026.
- `dataset/` — hand-annotated labels by the author: 200 frames, 233 boxes (`race_car` 227, `brake_marker` 6), in both YOLO format and CVAT image 1.1 XML. Annotation images are not included.
- Original `.docx` proposal and `.pptx` slides are kept locally by the author (binary files are not in this repo).

## References

FSOCO (Vödisch et al., 2022); CARLA (Dosovitskiy et al., CoRL 2017); Domain Randomization (Tobin et al., IROS 2017); YOLO (Redmon et al., CVPR 2016); Ultralytics YOLOv8; Formula Student Driverless systems (Tian et al., 2018; Alvarez et al., 2022).

## Author

Xianshen Hu, Software Engineering, Hunan University of Technology and Business, Changsha, China. Research interests: efficient AI, model compression and quantisation, efficient LLM inference and deployment, data and annotation efficiency. This project sits in the data-efficiency line: getting more detector robustness out of scarce real data.
