# Simulation-Based Data Generation and Visual-Degradation Robustness Evaluation for Track-Object Detection in Autonomous Racing

**Research Proposal, June 2026**
**Xianshen Hu**

> Status: research in progress. No experimental results yet; this document is the proposal, and all expected outcomes below are plans and hypotheses, not findings.

**Name:** Xianshen Hu
**Supervisor(s):** (as in the original proposal)
**Research title (Chinese):** 面向自动驾驶赛车赛道目标检测的仿真数据生成与复杂视觉退化鲁棒性评估
**English title:** Simulation-Based Data Generation and Visual-Degradation Robustness Evaluation for Track-Object Detection in Autonomous Racing
**Date:** June 2026

## 1. Origin of the Topic

This topic comes from the intersection of image synthesis, racing simulation, and visual perception for autonomous racing. In recent years, object detection models have achieved good results on city roads and general vision tasks, but under high speed, on closed tracks, and in extreme visual conditions they still tend to miss detections, detect late, and localise with bias. High-speed mobile platforms such as autonomous race cars, GT3 track driving assistance, and Formula Student Driverless place higher demands on the real-time performance and stability of the perception system; in particular, the model must remain reliable under wide field of view (FOV), rain, low light, high-speed motion, and distant small objects.

Collecting real high-speed track data is expensive and dangerous, the amount of usable onboard video from the same car, the same track, and the same viewpoint is limited, and manual annotation is labour-intensive. This project therefore plans to use a high-fidelity racing simulation environment, Assetto Corsa Competizione (ACC), as a controllable image source, build a simulation data generation pipeline around track-object detection, and use manually annotated frames from real GT3 race onboard video as the main real-domain test set. It should be stated clearly that the main task of this work is GT3 track onboard object detection; cone detection datasets from Formula Student Driverless, such as FSOCO, serve only as a public auxiliary benchmark to supplement validation of the experimental pipeline's reproducibility, and are not substitute data for the main Spa, Monza, or BMW M4 GT3 experimental scenarios.

This project retains the Sim-to-Real problem, but does not present it as a goal that has already been fully solved; instead it treats it as the core object of validation: using controllable simulation data to supplement the shortage of real GT3 samples, and observing the actual contribution of different simulation variables in testing on real onboard video. To avoid the concept of "robustness" being too broad, this work narrows it to "complex visual degradation robustness", namely the magnitude of the detection performance drop relative to a clean baseline when the track onboard image exhibits wide-FOV edge distortion, rain reflection, low light, distant small objects, and blur or rapid scale change caused by high-speed approach, and the degree of recovery after supplementing with targeted simulation data.

## 2. Significance of the Topic and Review of Domestic and International Research

### 2.1 Significance

An autonomous race car is an intelligent mobile platform characterised by high-speed motion, strong dynamic change, and closed-track constraints, and its perception task differs markedly from ordinary city-road autonomous driving. City-road object detection usually focuses on vehicles, pedestrians, traffic lights, and road signs, whereas racing perception focuses on the rapid recognition of track markers, distance boards, roadside markers, kerbs, cones, and the vehicle ahead during high-speed approach. Such objects often appear small in the image, are visible only briefly, show obvious edge distortion, and are strongly affected by motion blur; once a detection is missed or late, subsequent path planning and control decisions may be affected.

From the research-value perspective, this project tries to answer a question of engineering significance: when real GT3 onboard video can hardly cover extreme FOV, rain, night, and high-speed dynamic conditions at scale, can data generated in a controllable racing simulation environment serve as an effective supplement to real data? Unlike work that only improves network architecture, this study focuses on data generation strategy, comparison against real onboard video, validation on a public auxiliary dataset, and per-condition degradation evaluation, aiming to improve the detection stability of lightweight object detection models under clearly defined visual degradation conditions without significantly increasing model inference cost.

From the application-value perspective, the results could provide a reference for GT3 track onboard perception, unmanned racing platforms, high-speed mobile platforms in closed parks, and training data generation for embodied intelligence. If experiments can show that targeted simulation data has supplementary value on real GT3 test frames and shows some transferability on public auxiliary benchmarks such as FSOCO, a small-scale, reproducible, low-cost Sim-to-Real research paradigm can be formed. If the experimental results are stable, this can later be developed into the basis for a journal paper submission, as noted in the expected outcomes.

### 2.2 Current State of Domestic and International Research

In real-time object detection, the YOLO family has become a common detection baseline in industry and academia because it is end-to-end, strongly real-time, and convenient to deploy. YOLO recast object detection as a single-stage regression problem, providing an important foundation for real-time detection [4]. Subsequently, YOLOv8, released by Ultralytics, has been widely used in detection, segmentation, and pose estimation, and lightweight models such as YOLOv8n and YOLOv8s suit resource-constrained edge deployment environments [5]. However, general object detection models are usually pretrained or evaluated on conventional datasets such as COCO and KITTI, whose data distribution differs markedly from high-speed racing vision scenes; in particular, they lack systematic robustness analysis for FOV distortion, rain reflection, low light, and high-speed distant small objects.

In simulation and Sim-to-Real, open autonomous driving simulation platforms such as CARLA have demonstrated the important value of simulation environments for sensor configuration, scene control, and algorithm validation [2]. Sim-to-Real research points out that multi-level domain differences exist between simulation and reality in appearance, lighting, texture, camera parameters, and physical dynamics. The domain randomization idea proposed by Tobin et al. expands appearance and environment variation in simulation so that the real scene becomes one possible variation within the training distribution, providing an important approach for transferring from simulated images to real images [3]. However, existing research concentrates more on general robot manipulation or city driving scenes, with relatively insufficient study of high-speed dynamics, wide FOV, and track objects in racing perception.

In unmanned racing and racing perception, the FSOCO dataset provides public real images and manual annotations for Formula Student Driverless cone detection, and is a public cone detection benchmark usable for auxiliary validation [1]. Existing Formula Student Driverless systems usually combine LiDAR, cameras, SLAM, path planning, and control modules to achieve closed-loop driving, and related research shows that cone detection and track boundary recognition are important parts of the unmanned race car perception system [6-7]. But FSOCO scenes mainly come from Formula Student Driverless team testing and event environments, and do not contain the Spa, Monza, BMW M4 GT3 cockpit viewpoints and GT3 track objects required for the main experiments of this work. FSOCO is therefore not suitable as the main real-domain comparison for this work and should serve as a public auxiliary benchmark; the main real-domain testing should instead come from real GT3 race onboard video matched to the ACC simulation conditions.

Overall, domestic and international research has made positive progress in real-time object detection, autonomous driving simulation, Sim-to-Real transfer, and unmanned racing systems, but three shortcomings remain: first, public real data for GT3 track onboard perception is scarce, with insufficient coverage of extreme operating conditions; second, much research focuses on model structure improvement and lacks systematic evaluation of the data generation variables themselves; third, simulation data is often used as a training supplement, but whether its gain on real onboard video and public auxiliary datasets is stable still needs verification through clearly defined controlled experiments. This project plans to work on these shortcomings and establish a complex visual degradation evaluation pipeline for track-object detection.

## 3. Research Objectives, Research Content, and Key Problems to Be Solved

### 3.1 Research Objectives

This project aims to study the shortage of real data and the complex visual degradation problem in autonomous racing track-object detection, analyse the influence of factors such as wide-FOV edge distortion, rain reflection, low light, distant small objects, and high-speed approach blur on the performance of lightweight object detection models, explore targeted data generation methods based on a high-fidelity racing simulation environment, and validate their effectiveness in layers through manually annotated real GT3 onboard video data and the FSOCO public auxiliary benchmark.

The research ultimately hopes to form a reproducible experimental pipeline in which simulation data is not merely used to display visual realism, but can demonstrate an actual compensating effect for specific visual degradation conditions in the main real GT3 scene test and the public auxiliary benchmark. The research conclusions will be refined from "whether to use simulation data" to "which simulation variables can reduce the performance drop under which class of degradation condition".

### 3.2 Research Content

First, task definition. Clarify the research objects, detection categories, application scenarios, and evaluation boundaries of this work. This work prioritises objects that match GT3 track onboard video better, such as distance boards, track markers, roadside markers, kerb regions, and the vehicle ahead; cone detection serves as an auxiliary task, forming a public benchmark comparison with the FSOCO public dataset and avoiding forcibly equating Formula Student venue data with GT3 track data.

Second, simulation data generation. Build a controllable video capture pipeline based on ACC, controlling variables such as car, track, camera FOV, time, weather, road surface state, and lighting, to generate data for object detection. Recorded videos will undergo cropping, frame extraction, screening, and annotation, and be converted into a data format suitable for YOLO training.

Third, real-domain validation. Use manually annotated frames from real GT3 onboard video as the main real-domain test source, prioritising Spa, Monza, BMW M4 GT3, or similar GT3 cockpit/onboard footage close to the ACC conditions. FSOCO is used only for the cone detection subtask and public auxiliary validation, to supplement the explanation of the experimental pipeline's reproducibility on public data.

Fourth, complex visual degradation analysis. The study does not only report overall mAP, but divides test samples into several clearly defined slices: FOV edge regions, rain reflection regions, low-light frames, distant small-object frames, high-speed approach blur frames, and frames from different track domains. For each slice, the performance drop and the recovery gain brought by targeted simulation data are computed separately. For samples with large false detections, missed detections, and localisation bias, possible causes will be discussed together with the image content, so as to analyse the manifestations of the Sim-to-Real gap and the effective boundary of targeted simulation data.

### 3.3 Key Problems to Be Solved

First, solve the complementary relationship problem between real data and simulation data. Real GT3 onboard video matches the ACC simulation scenes best, but the obtainable quantity is limited and annotation cost is high; FSOCO has public availability and reproducibility, but its scenes, cars, and object categories are not fully consistent with the GT3 main experiment. This work needs to clarify the role each of the three data types plays, avoiding data-domain confusion.

Second, solve the problem of judging the effectiveness of simulation data. Simulation data is not naturally equivalent to effective training data, so controlled experiments such as Real-only, Sim-only, Real+Sim, and Sim-pretrain+Real-finetune are needed to judge whether simulation data can bring stable gains on real GT3 test frames. This work will decompose the gain specifically into degradation slices such as FOV edge distortion, rain reflection, low light, distant small objects, and high-speed approach blur, rather than claiming in general terms that model robustness has improved.

Third, solve the experimental feasibility problem. The project must complete data recording, frame extraction, annotation, training, and paper writing within a limited time, so the number of categories, model complexity, and the range of experimental variables must be controlled. This work will focus on lightweight YOLO models and a small-category detection task, prioritising completion of the minimum verifiable closed loop, then expanding track, weather, and public auxiliary data experiments according to progress.

## 4. Research Methods, Technical Route, Experimental Plan, and Feasibility Analysis

### 4.1 Research Methods

This study adopts a combination of literature analysis, simulation data generation, model training, and experimental validation. Literature analysis is used to review the current state of autonomous driving simulation, Sim-to-Real, Formula Student Driverless perception, GT3 track onboard vision, and lightweight object detection; simulation data generation is used to construct controllable-variable data; model training is used to compare the effects of different data combination strategies; and experimental validation is completed jointly through real GT3 onboard video, an ACC extreme-condition test set, and the FSOCO public auxiliary benchmark. The reason for choosing this method is that the core contribution of this work is not proposing a complex new network structure, but validating the supplementary value of controllable simulation data in a real racing perception task.

### 4.2 Technical Route

This study plans to advance along the closed-loop route of "problem definition — data construction — model training — cross-domain validation — degradation slice analysis — conclusion summary". First, through literature reading, real GT3 onboard video research, and public dataset analysis, clarify the small-object, FOV, weather, and lighting challenges in racing perception; next, use ACC to record multiple sets of controllable simulation video, and combine manually annotated real GT3 video frames and FSOCO public cone data to construct layered training and test data; then train detection models under different data strategies based on YOLOv8n or YOLOv8s; afterwards validate on real GT3 test frames, the ACC extreme-condition test set, and the FSOCO auxiliary benchmark; finally, summarise the effective boundary of simulation data through ablation experiments, degradation slice curves, and failure case analysis.

| Stage | Main work | Output |
|---|---|---|
| Problem definition | Review the current state of racing perception, Sim-to-Real, and data generation research | Research questions, variable definitions, and evaluation boundaries |
| Data construction | Capture controllable ACC video, annotate real GT3 frames, organise FSOCO auxiliary data | Sim data, GT3 Real test set, and auxiliary benchmark |
| Model training | Fix the lightweight YOLO model, vary the training data strategy | Multiple sets of comparable model weights |
| Cross-domain validation | Evaluate on real GT3, ACC extreme conditions, and the FSOCO auxiliary benchmark | Detection performance, degradation slices, and speed metrics |
| Result analysis | Analyse variable contributions, the Sim-to-Real gap, and failure cases | Paper experimental conclusions and improvement suggestions |

### 4.3 Experimental Plan

The experimental data is divided into three layers. The first layer is ACC simulation video data, mainly used to generate training and test samples with controllable FOV, weather, lighting, and track. The second layer is data from real GT3 race onboard video, frame-extracted and manually annotated, prioritising Spa, Monza, BMW M4 GT3, or similar GT3 onboard footage close to the ACC recording conditions, as the main real-domain test set of this work. The third layer is public real datasets such as FSOCO, used only for cone detection auxiliary experiments and public benchmark comparison, and not as a source of conclusions for the GT3 main experiment.

The real GT3 test set will use a unified annotation standard: unified category names, unified bounding box annotation rules, and as far as possible the same crop region and resolution; for objects such as distance boards, track markers, roadside markers, and the vehicle ahead, annotate the visible bounding rectangle; for severely occluded, reflective, or overly small objects, define a minimum visible area and recognisability standard. The training, validation, and test split will avoid consecutive frames from the same video entering both training and testing, reducing data leakage.

| Degradation dimension | Sample slice or construction method | Main metrics | Question answered |
|---|---|---|---|
| FOV edge distortion | Group by FOV 37/45/55/65, and count objects in the image centre region and edge region | Edge-region AP, edge-region miss rate, ΔmAP relative to clean FOV | Does wide FOV mainly harm edge object detection |
| Rain reflection | Compare rainy wet conditions with sunny conditions on the same track and FOV; mark strong-reflection or water-mist frames | Rain AP, miss rate, false detection type distribution | Does rain degradation come from weakened object edges or increased background false detections |
| Low light | Compare dusk 18:00 and night 20:00 low-light frames with sunny 14:00 | Low-light AP, Recall, mean confidence change | Does low light mainly cause confidence drop and loss of distant objects |
| Distant small objects | Divide into small/medium objects by bounding box area or relative pixel height | Small-object AP, distant detection rate | Does targeted simulation improve detection of distant distance boards, markers, and the vehicle ahead |
| High-speed approach blur | Construct test slices from high-speed straights, braking zones, and artificially motion-blurred augmented frames | Blur slice AP, localisation error, miss rate | Does motion blur cause late detection or unstable box positions |
| Track domain transfer | Compare Spa training/testing with Monza testing or supplementary training | Cross-track ΔmAP, recovery gain | Does simulation data only memorise the appearance of a single track |

| mAP/AP refinement level | Specific statistical definition | Main use |
|---|---|---|
| Overall detection performance | Report mAP50, mAP50-95, Precision, Recall | Give overall baseline results for different training strategies |
| Per-category AP | Count AP separately for categories such as distance boards, track markers, roadside markers, vehicle ahead, cones | Judge which class of track object simulation data mainly improves |
| Per-degradation-condition AP | Count APclean, APrain, APlowlight, APblur, APedge-FOV, APcross-track separately | Judge the influence of different visual degradations on detection performance |
| Per-object-scale AP | Divide into small, medium, large by bbox area or relative pixel height, focusing on small-object AP | Evaluate whether distant small objects truly benefit |
| Per-image-region AP | Divide objects into centre region and edge region; report edge-region AP and edge-region miss rate | Verify whether wide-FOV distortion mainly affects edge objects |
| Relative change metrics | Compute ΔAPdegrade, AP retention rate, and Gain | Avoid reporting only absolute mAP; highlight the drop caused by degradation and the recovery brought by the method |

| Experimental group | Training data | Test data | Validation purpose |
|---|---|---|---|
| Baseline A | A small number of real GT3 annotated frames | Real GT3 test frames | Establish the main real-domain baseline |
| Baseline B | ACC simulation data | Real GT3 test frames | Evaluate the domain gap from Sim-only to GT3 Real |
| Baseline C | A small number of GT3 annotated frames + ordinary ACC data | Real GT3 test frames, ACC extreme test set | Validate whether ordinary simulation mixing brings gains |
| Proposed | A small number of GT3 annotated frames + targeted ACC data | The same GT3 test frames and ACC extreme test set | Validate the value of targeted simulation variables such as FOV, rain, and low light |
| Proposed Plus | ACC targeted data pretraining + a small number of GT3 annotated frames for finetuning | Real GT3 test frames | Validate whether simulation pretraining combined with real finetuning is better than direct mixed training |
| Auxiliary | FSOCO public cone data + optional cone simulation data | FSOCO test set | As a public auxiliary benchmark, validate pipeline reproducibility |

The evaluation metrics fall into three classes. The first class is basic detection performance, including mAP50, mAP50-95, Precision, Recall, and small-object AP; the second class is degradation slice metrics, including ΔmAP, relative performance retention rate, distant object detection rate, edge-region miss rate, low-light confidence drop, and blur-frame localisation error; the third class is deployment efficiency metrics, including FPS, parameter count, and model size. This work will not support its conclusions with a single overall mAP, but will refine AP to four levels: category, object scale, image region, and degradation condition. This work defines two core quantities: the performance drop ΔAPdegrade = APclean − APdegrade, used to measure the influence of a given class of visual degradation; and the recovery gain Gain = APproposed,degrade − APbaseline,degrade, used to measure whether targeted simulation data truly alleviates that degradation. In this way, the paper's conclusions can be written specifically as "targeted rain simulation mainly improves Recall and APrain on the rain reflection slice", rather than in general terms as "model robustness is better".

### 4.4 Feasibility Analysis

In terms of theoretical foundation, object detection, synthetic data, domain randomization, and Sim-to-Real already have relatively mature research foundations, and work such as YOLO, CARLA, and FSOCO also provides methods and evaluation approaches this work can draw on. This topic therefore has the theoretical conditions to proceed.

In terms of data conditions, ACC can provide controllable simulation video, real GT3 onboard video can be obtained from public race onboard recordings with a small amount of manual annotation, and FSOCO can provide a public cone detection auxiliary benchmark. Seven sets of formal ACC video recording have currently been completed, providing a basis for further data expansion. It should be noted that real GT3 video has limitations such as high manual annotation cost and unstable viewpoint and image quality, so its role is better suited to preliminary real-domain validation than to large-scale real training data.

In terms of technical environment, video cropping, frame extraction, annotation conversion, YOLO data format generation, and model training can all be completed through the Python, OpenCV, and Ultralytics toolchain. The research focus is data strategy and evaluation protocol, and does not depend on large-scale network structure modification, so the computing resource requirements are relatively controllable.

In terms of schedule, this project will ensure feasibility by controlling the number of categories, model complexity, and the range of experimental variables. It will prioritise completing the minimum closed loop of the three lines — GT3 main real-domain testing, ACC targeted simulation data, and the FSOCO auxiliary benchmark — then supplement more track, weather, or low-light scenarios according to result stability.

## 5. Innovativeness of the Topic

The innovativeness of this topic is first reflected in the research scenario. Existing autonomous driving visual perception research mostly concentrates on city-road scenes, whereas this topic focuses on the autonomous racing track-object detection task. Object detection in a high-speed, closed-track environment has stronger dynamics and specificity; this work conducts experiments around typical boundary conditions such as wide FOV, rain, low light, high-speed motion, and distant small objects, making the research questions closer to the actual perception needs of autonomous race cars and high-speed mobile platforms.

Second, the innovativeness is reflected in the data generation strategy. This work does not simply use simulation images as ordinary data augmentation, but performs targeted simulation data generation around specific degradation dimensions such as FOV edge distortion, rain reflection, low light, distant small objects, high-speed approach blur, and cross-track appearance change, and analyses the influence of different simulation variables on real detection performance through controlled experiments. This design allows the research to go deeper, from "whether to use simulation data" to "which simulation variables can alleviate which class of visual degradation".

Third, the innovativeness is reflected in the evaluation protocol. This work uses manually annotated real GT3 onboard frames as the main real-domain test set, FSOCO as the public auxiliary benchmark, and performs layered comparison of ACC simulation data against both. Through experimental settings such as GT3 Real-only, Sim-only, GT3 Real+Sim, Sim-pretrain+GT3 Real-finetune, and FSOCO auxiliary, it analyses the Sim-to-Real gap and its mitigation relatively systematically, avoiding the limitation of validating only inside the simulation environment.

Finally, the innovativeness is reflected in engineering feasibility. This work plans to use lightweight object detection models such as YOLOv8n or YOLOv8s as the main detector, focusing on reducing missed and late detections under specific visual degradation conditions through data strategy rather than relying on large-scale network structure modification. If experimental results show that targeted simulation data can reduce the performance drop in rain, low-light, wide-FOV, or distant small-object slices without significantly increasing inference cost, this research could provide some reference for onboard edge computing and low-cost unmanned racing platforms.

## 6. Planned Schedule and Expected Outcomes

| Time period | Main tasks | Stage outcomes |
|---|---|---|
| Late June — early July 2026 | Complete research direction argumentation, proposal writing, ACC recording plan formulation, and partial video capture | Research proposal, recording plan, seven sets of formal ACC video |
| Mid-July 2026 | Supplement remaining video such as night low light and Monza generalisation, collect real GT3 onboard video and extract frames for annotation, organise FSOCO auxiliary data | First version of complete Sim data, first version of GT3 Real test set, public auxiliary data organisation results |
| Late July 2026 | Complete video cropping, frame extraction, sample screening, annotation, and YOLO data format conversion | Trainable dataset, data split files, and annotation files |
| Early August 2026 | Train models such as GT3 Real-only, Sim-only, GT3 Real+Sim, Sim-pretrain+GT3 Real-finetune, and FSOCO auxiliary | Multiple sets of model weights and preliminary experimental results |
| Mid-August 2026 | Carry out ablation experiments, degradation slice curve analysis, failure case analysis, and result visualisation | Experimental charts, comparison tables, and paper result analysis material |
| Late August 2026 | Complete the paper first draft, revise the experimental narrative, supplement references, and adjust submission format | Paper first draft and basis for a submittable version |

Expected outcomes include: a structurally complete research proposal; a set of ACC simulation video capture and processing procedures for autonomous racing object detection; a set of layered controlled experiment results including real GT3 onboard annotated data, a public cone auxiliary benchmark, and simulation data; and an academic paper first draft on simulation data generation and complex visual degradation evaluation. If the experimental results are relatively stable, the compensating effect of targeted simulation data on specific visual degradation slices can be further taken as the focus of a subsequent paper submission.

## 7. Related Work Accumulation and Existing Research Results

At present, this project has completed research direction selection, preliminary literature research, experimental pipeline design, and partial simulation data recording. In the early stage, the main line was defined as "simulated racing + image synthesis + Sim-to-Real + real racing perception problems", and the research objective was narrowed from generalised autonomous driving simulation transfer to autonomous racing track-object detection. At the same time, an ACC internal screen recording script, video naming conventions, an experiment manifest file, and a frame-extraction quality inspection process have been established, laying a foundation for subsequent systematic experiments.

| Completed data | Track | FOV | Conditions | Status |
|---|---|---|---|---|
| sim_spa_fov54_clear_1400_clean02_20260530_180716.mp4 | Spa | 37 | Sunny 14:00 | Formal sample; the filename retains the historical fov54, actual FOV is 37 |
| sim_spa_fov37_clear_1800_clean01_20260530_182553.mp4 | Spa | 37 | Sunny 18:00 | Formal sample |
| sim_spa_fov45_clear_1400_clean01_20260530_201959.mp4 | Spa | 45 | Sunny 14:00 | Formal sample, needs cropping |
| sim_spa_fov55_clear_1400_clean01_20260530_202958.mp4 | Spa | 55 | Sunny 14:00 | Formal sample, needs cropping |
| sim_spa_fov65_clear_1400_clean01_20260530_205613.mp4 | Spa | 65 | Sunny 14:00 | Formal sample, needs cropping |
| sim_spa_fov37_cloudy_1400_clean01_20260530_210901.mp4 | Spa | 37 | Cloudy 14:00 | Formal sample, needs cropping |
| sim_spa_fov37_rain_1400_clean01_20260530_211640.mp4 | Spa | 37 | Rainy wet 14:00 | Formal sample, needs cropping |

Regarding real-domain data, it has been clarified that FSOCO cannot be used directly as substitute real-domain data for the Spa, Monza, and BMW M4 GT3 main experiments. Subsequently, manually annotated real GT3 onboard video frames will serve as the main real test set, prioritising the search for Spa, Monza, BMW M4 GT3, or similar GT3 cockpit/onboard video; FSOCO will be retained as a public cone detection auxiliary benchmark, used to respond to public dataset comparison requirements and supplement validation of the method's reproducibility.

## References

[1] Vödisch N, Dodel D, Schötz M. FSOCO: The Formula Student Objects in Context Dataset[J]. SAE International Journal of Connected and Automated Vehicles, 2022, 5(12-05-01-0003).

[2] Dosovitskiy A, Ros G, Codevilla F, et al. CARLA: An Open Urban Driving Simulator[C]//Proceedings of the 1st Annual Conference on Robot Learning. 2017.

[3] Tobin J, Fong R, Ray A, et al. Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World[C]//2017 IEEE/RSJ International Conference on Intelligent Robots and Systems. 2017.

[4] Redmon J, Divvala S, Girshick R, et al. You Only Look Once: Unified, Real-Time Object Detection[C]//Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition. 2016: 779-788.

[5] Ultralytics. Ultralytics YOLOv8 Documentation[EB/OL]. https://docs.ultralytics.com/models/yolov8/.

[6] Tian H, Ni J, Hu J. Autonomous Driving System Design for Formula Student Driverless Racecar[EB/OL]. arXiv:1809.07636, 2018.

[7] Alvarez A, Denner N, Feng Z, et al. The Software Stack That Won the Formula Student Driverless Competition[EB/OL]. arXiv:2210.10933, 2022.
