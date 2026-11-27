# Engineering Plan — Lawn Scout (RDK X5)

Covers the Stage 2 engineering items: BOM, schedule, top five risks, and repository structure.

## 1. Bill of Materials

Costs are left out for parts I already own.

### Phase 1 — handheld scanning (final demo)

| # | Part | Qty | Supplier / SKU | Voltage / interface | Status |
|---|---|---|---|---|---|
| 1 | D-Robotics RDK X5, 8 GB | 1 | D-Robotics | 5 V / 5 A USB-C; USB camera; UART to MTF-01; GPIO 37 LED | Owned |
| 2 | microSD card, 64 GB | 1 | Generic | RDKOS 3.5.0 Desktop | Owned |
| 3 | USB camera HBVCAM-W20217 V22 | 1 | HBVCAM | USB UVC, MJPEG 640 × 480 @ 30 fps (up to 1280 × 720) | Owned |
| 4 | MicoAir MTF-01 optical flow + ToF lidar | 1 | MicoAir | 5 V, 3.3 V UART at 115200; 29.3 × 17 mm; holes 24.3 × 12 mm (M2) | Owned |
| 5 | LiPo battery 6S 22.2 V 8000 mAh | 1 | Local shop | XT60 / XT90 | Bought |
| 6 | 5 V / 5 A BEC | 1 | Local shop | 6S input → 5 V to the RDK; output checked with a multimeter first | To buy |
| 7 | Long-X carbon frame with SpeedyBee F405 V3 stack | 1 | Existing drone | Carries everything; **propellers removed** for handheld use | Owned |
| 8 | Printed RDK X5 deck | 1 | Printed, PETG (`cad/rdk_x5_deck.step`) | 108 × 66 mm; M3 to the frame; M2.5 posts on the 58 × 49 mm pattern | ✅ Printed |
| 9 | Printed MTF-01 window plate | 1 | Printed, PETG (own SolidWorks design) | 2 × M3 to the tail end; 4 × M2 to the sensor; lenses through the window | ✅ Printed |
| 10 | M3 kit (screws, nuts, male-female standoffs) | 1 | Local shop | Front deck supports, plate mounting | Bought |
| 11 | M2 and M2.5 screws | 4 + 4 | Local shop | MTF-01 (M2), RDK X5 (M2.5) | Bought |
| 12 | Heavy-duty zip ties (≥ 5 mm) + foam tape | 1 pack | Local shop | Battery under the bottom plate | Bought |
| 13 | LED + 220 Ω resistor + jumper wires | 1 | Owned | GPIO 37 / GND 39; MTF-01 to the 40-pin header | Owned |
| 14 | Tape measure, long pole, test targets (dry grass clippings, soil, 2–3 plastic bottles) | — | Household | For area tests and 3–4 m views | Gather |

### Phase 2–3 — flight (after the demo)

| Part | Notes |
|---|---|
| ArduPilot firmware on the SpeedyBee F405 V3 | Check that optical flow is included; otherwise use the ArduPilot custom firmware build |
| GY-271 compass | I2C to the flight controller, for heading without GPS |
| Landing legs or taller pads | So the battery does not touch the ground |
| 7-inch propellers (spares), 6S-rated motors confirmed, thrust ≥ 2 × total weight | Checked before any flight |
| Licensed pilot and RCAA authorization | Required for Phase 2 |

## 2. Schedule to the Final Demo (Stage 3: Nov 27 – Dec 15)

| Dates | Work package | Exit criterion |
|---|---|---|
| Nov 28–29 | Photos of my lawn and test targets (150+, 60 % from 3–5 m); buy the BEC | Photos uploaded; BEC checked |
| Nov 29–30 | Label `stressed_patch` and `bare_spot` in Roboflow | Dataset exported with train / val / test split |
| Nov 30–Dec 1 | Train YOLO11n-seg on Kaggle; convert to INT8 with the RDK Model Zoo | Model runs on the board |
| Dec 2 | ROS 2 package: segmentation + analyzer + web UI + LED | Live coloured view in the browser |
| **Dec 3** | **Mid-point sharing session (14:00 UTC)** | Live handheld demo shown |
| Dec 4–6 | Mount everything on the drone; MTF-01 reader; COCO bottle/person node; recorder; auto-start | Both BPU models running together; height in m |
| Dec 7–9 | Area tests with test targets; AI vs HSV comparison; lawn map | Results for T1–T8 |
| Dec 10–11 | Film the demo; write BENCHMARKS.md, SAFETY.md, README Quick Start | Footage and docs complete |
| Dec 12–15 | Edit the video; Discord post; final showcase PR | Submitted before Dec 15 |
| After Dec 15 | Phase 2: pilot-flown scanning | — |

## 3. Top Five Risks

| # | Risk | Mitigation | Trigger | Fallback |
|---|---|---|---|---|
| 1 | **Not enough visible problem examples** (my lawn is mostly healthy) | Photograph each patch many times from different heights and light; add honest test targets (dry grass clippings, soil patches) in different spots | < 80 labelled problem instances by **Nov 30** | Merge into one `problem_area` class; more test targets; heavier augmentation |
| 2 | **Model conversion or INT8 accuracy drop** on the BPU | Follow the RDK Model Zoo YOLO11-seg export path; calibrate with 50+ real lawn images; compare float vs INT8; use the Stage 2 one-hour technical support session | Conversion fails, or INT8 mAP drops > 10 points | Smaller input (512); YOLOv8n-seg; detection boxes instead of masks |
| 3 | **Phone photos differ from the USB camera** (the USB camera has low colour saturation) | Include USB-camera frames in training and in the test set; colour augmentation | Accuracy on USB-camera frames much lower than on phone photos | Fine-tune on USB-camera frames only; adjust camera settings with `v4l2-ctl` |
| 4 | **Power or heat problems** when running from the battery (brownouts, throttling) | Dedicated 5 V / 5 A BEC, checked under load; airflow through deck vents; 10-minute soak test | Board resets, or temperature throttling | Lower input size or rate; power from a 5 V supply for bench tests |
| 5 | **Schedule slip** (one person, 18 days) | Scope frozen to 2 classes + bottles; working model by Dec 2; film milestones as they happen | Model not running on the board by **Dec 3** | Show the HSV pipeline at the mid-point; drop the map, keep live segmentation + area + benchmarks |

Flight risks (authorization, weight with the 6S 8000 mAh battery, optical-flow position hold) are moved to Phase 2 and do not affect the final demo.

## 4. Repository Structure

```text
rdk-x5-autonomous-drone/
├── README.md                 # overview, Quick Start, stage evidence
├── ROADMAP.md
├── LICENSE                   # MIT
├── docs/
│   ├── PROPOSAL.md
│   ├── ARCHITECTURE.md
│   ├── ENGINEERING_PLAN.md
│   ├── BENCHMARKS.md         # Stage 3 measured results
│   └── SAFETY.md             # propellers off, power, flight rules
├── src/
│   ├── lawn_scout/           # ROS 2 Python package: analyzer, mapper, mtf01_reader, web_ui, led_alert, hsv_baseline
│   └── lawn_scout_msgs/      # LawnHealth, Problem, ProblemArray
├── launch/
│   └── scan.launch.py        # camera + codec + 2 BPU models + MTF-01 + analyzer + mapper + UI + recorder
├── config/
│   ├── lawn_seg.json         # hobot_dnn config
│   ├── hsv.yaml              # camera-specific HSV thresholds
│   └── scan.yaml             # camera intrinsics, fallback height, thresholds
├── models/
│   ├── lawn_seg.bin          # BPU model (INT8)
│   └── lawn_seg.names
├── notebooks/
│   └── train_lawn_seg.ipynb  # Kaggle training + export
├── scripts/                  # lawn_live.py, lawn_mode.py, lawn_outline.py, benchmarks, auto-start
├── cad/                      # RDK deck (STEP/STL), MTF-01 plate, reference models
├── tests/                    # analyzer unit tests, recorded-bag replay
└── images/                   # evidence screenshots
```
