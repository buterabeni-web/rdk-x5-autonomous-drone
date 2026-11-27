# Proposal — Lawn Scout: AI Lawn-Health Scanning on the RDK X5

**Challenge:** Robotics Dream Keeper Challenge — 2026 Winter, Stage 2 (Build)
**Participant:** ButeraBeni (Kigali, Rwanda)
**Repository:** <https://github.com/buterabeni-web/rdk-x5-autonomous-drone>

## 1. Problem

Lawns, school grounds, sports fields and small farm plots in Rwanda are checked by walking them. Dry patches and bare soil are noticed late, after the grass is already dying, and water is spread evenly instead of where it is needed. Many of these places have weak GPS and no reliable internet, so cloud-based analysis is not practical.

**Goal:** a drone-mounted scanning system that finds **dry/stressed grass** and **bare soil** with an AI model running entirely on the RDK X5, measures how big each problem is, and gives the user a map of where to water or reseed — with no GPS and no internet.

## 2. Approach: Prove the AI First, Then Fly

The perception system is built on the real drone hardware, but the project is delivered in phases so that the AI result does not depend on flight permission or flight tuning.

| Phase | How the drone moves | Goal | Target date |
|---|---|---|---|
| **1. Handheld scanning (final demo)** | Carried by a person at chest height or on a pole (1–4 m), **propellers removed** | Live AI segmentation, real patch sizes, lawn map, measured results | Dec 15 |
| 2. Pilot-flown scanning | A licensed pilot flies at ~4 m; the RDK only perceives and records | Same results from real aerial footage | After the handheld demo, if a pilot and authorization are available |
| 3. Autonomous scanning | The RDK commands the flight controller (pause and inspect problems) | Closed-loop flight | Future work |

## 3. Operating Scenario and Constraints

| Item | Value |
|---|---|
| Area | Home lawn (~10 × 15 m), with controlled test targets (dry grass clippings, soil patches, bottles) for measured tests |
| Scan height | 1–4 m (handheld or pole) |
| Speed | Walking pace, ≤ 0.5 m/s, straight lines across the lawn |
| Positioning | No GPS. The MTF-01 lidar gives height; its optical flow gives movement between frames |
| Connectivity | Local Wi-Fi to a phone or laptop for the live view only; the system works without it |
| Lighting | Daylight; overcast preferred |
| Power | Drone battery (6S) through a 5 V / 5 A BEC to the RDK X5 |
| Safety | Propellers removed for all handheld work; flight only in Phase 2 with a licensed pilot and authorization under Rwanda RCAA rules |

## 4. Intended User and Interaction Model

**Users:** home gardeners, school and hotel groundskeepers, sports-field managers, and smallholder farmers who manage grass or pasture.

**Interaction:**

1. The user plugs in the battery. The RDK X5 starts the camera, the AI models and recording automatically.
2. They open `http://<rdk-ip>:8080` on a phone or laptop (optional).
3. They walk across the lawn in straight lines, holding the drone level and pointing the camera down.
4. The browser shows the live camera view with problem areas coloured in and live numbers ("Healthy 81 % · Stressed 12 % · Bare 4 %"). The LED blinks when a problem is confirmed.
5. Afterwards they get a **map of the lawn** with every problem area marked, its **size in m²**, a close-up photo, and a suggested action (**water** for stressed grass, **reseed** for bare soil).

## 5. Core Capabilities

| Layer | Capability | How |
|---|---|---|
| **Perception** | Segment each frame into healthy grass, `stressed_patch` and `bare_spot` | Custom **YOLO11n-seg** trained on my own photos, INT8 on the **BPU** |
| | Detect plastic bottles (litter) and people | Stock COCO YOLO on the **BPU** (second concurrent model) |
| | Classic baseline for comparison | HSV green-index method built in Stage 2 (CPU) |
| | Height and movement | **MTF-01** ToF lidar + optical flow connected to the RDK X5 over UART |
| **Fusion** | Convert pixel areas to **m²**; place frames on a lawn map | Camera intrinsics + MTF-01 height + flow, time-synchronised in ROS 2 |
| **Decision** | Confirm a problem only after it is seen in several consecutive frames; log it once | Temporal filter in `lawn_analyzer` |
| **Actuation / output** | LED alert, live view, map and report | GPIO 37 LED, web UI on port 8080, files in `~/lawn_results` |

## 6. Innovation Compared With a Stock Demo

| Stock demo (Stage 1) | Lawn Scout |
|---|---|
| Pre-trained COCO YOLOv5, everyday objects | **Custom segmentation model** trained on my own lawn and field data for a real agricultural problem |
| One model | **Two BPU models running concurrently** (lawn segmentation + COCO detector) plus CPU fusion and mapping |
| Boxes on a screen | **Real sizes in m²** and a **map** the user can act on, from camera + lidar + optical-flow fusion |
| No comparison | Measured comparison of **AI vs. the classic HSV method** on the same images |
| — | Fully **offline**, **no GPS**, running on hardware that is ready to fly |

## 7. Measurable Success Targets

All measured on the RDK X5, not on a desktop:

| # | Metric | Target | How it is measured |
|---|---|---|---|
| T1 | Segmentation speed on the BPU | **≥ 15 FPS** model, **≥ 10 FPS** end-to-end at 640 × 480 | `hrt_model_exec perf`; `ros2 topic hz /lawn/seg` |
| T2 | Segmentation accuracy | **mask mAP50 ≥ 0.60** on held-out test photos not used for training | Ultralytics `val` on the held-out test split |
| T3 | AI vs. classic method | AI has **higher mask IoU than HSV** on the same test photos | Both methods scored against the same labels |
| T4 | Area accuracy | Within **± 20 %** of tape-measured area for 5 patches / test targets | Tape measure vs. reported m² |
| T5 | Alert latency | **≤ 300 ms** from camera frame to LED alert for a confirmed problem | ROS 2 timestamps |
| T6 | Map coverage | **≥ 90 %** of the scanned lawn appears in the map | Map vs. measured lawn outline |
| T7 | Concurrency | 2 BPU models + fusion + mapping + UI for **≥ 5 min** without dropped frames > 10 % | Topic rates, `top`, BPU usage |
| T8 | Thermal | No throttling after **10 min** of continuous inference | Board temperature log |

Controlled test targets (laid-down dry grass clippings, a patch of soil, bottles) are used for T4 and are clearly labelled as test targets in all results.
