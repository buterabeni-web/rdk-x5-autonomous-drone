# Architecture — Lawn Scout (RDK X5)

Covers the four Stage 2 architecture items — data flow, module table, compute allocation, ROS 2 graph — plus the RDK constraints and safe fallbacks. Section 8 describes how the same graph extends to flight in Phases 2–3.

## 1. Hardware

```mermaid
flowchart LR
    BAT[6S 8000 mAh LiPo] --> BEC[5 V / 5 A BEC] --> RDK
    CAM[USB camera<br/>HBVCAM, down-facing] -->|USB| RDK[RDK X5<br/>BPU + CPU]
    MTF[MTF-01<br/>optical flow + ToF lidar] -->|UART 115200| RDK
    RDK -->|GPIO 37| LED[Alert LED]
    RDK -.->|Wi-Fi :8080| PH[Phone / laptop<br/>view only]
    FC[SpeedyBee F405 V3<br/>flight controller] -.->|Phase 2–3 only| RDK
```

All parts are mounted on the real drone: the RDK X5 sits on a printed deck above the flight-controller stack (2 rear poles + 2 stacked M3 standoffs), the USB camera faces down in the front mount, and the MTF-01 sits on a printed window plate at the tail. The battery is zip-tied under the bottom plate. For handheld scanning the **propellers are removed** and the flight controller is not needed.

## 2. Data Flow

```mermaid
flowchart LR
    C[USB camera<br/>640×480 MJPEG 30 Hz] --> DEC[hobot_codec<br/>MJPEG → NV12]
    DEC --> SEG[[BPU: YOLO11n-seg<br/>stressed_patch, bare_spot]]
    DEC --> DET[[BPU: COCO YOLO<br/>bottle, person]]
    M[MTF-01<br/>100 Hz] --> MR[mtf01_reader<br/>height, flow]
    SEG --> ANA[lawn_analyzer<br/>masks → % and m², temporal filter]
    DET --> ANA
    MR --> ANA
    MR --> MAP[lawn_mapper<br/>frames + height + flow → map]
    ANA --> MAP
    C --> HSV[hsv_baseline<br/>classic green index]
    ANA --> UI[web_ui :8080]
    HSV --> UI
    MAP --> UI
    ANA --> LED[led_alert<br/>GPIO 37]
    ANA --> REC[recorder<br/>video + results]
```

Each camera frame is decoded once and shared by both BPU models. `lawn_analyzer` combines the segmentation masks with the MTF-01 height (synchronised by timestamp) to turn pixel areas into m², confirms problems over several frames, and publishes health numbers and a problem list. `lawn_mapper` places each analysed frame using height and optical flow to build the lawn map. The web UI only displays results.

## 3. Module Table

| Node | Responsibility | Inputs | Outputs | Failure modes → handling |
|---|---|---|---|---|
| `hobot_usb_cam` | Capture frames | USB camera | `/image` (MJPEG) | No frame for 0.5 s → UI shows "camera lost", recording pauses, LED off |
| `hobot_codec` | Decode once, zero-copy | `/image` | `/hbmem_img` (NV12) | Decode errors → frames skipped, rate monitored |
| `lawn_seg` (hobot_dnn) | Lawn segmentation on BPU | `/hbmem_img` | `/lawn/seg` | Model fails to load → node exits, launch reports error; low confidence → ignored by temporal filter |
| `coco_det` (hobot_dnn) | Bottles and people on BPU | `/hbmem_img` | `/coco/detections` | Missed bottle → reported as limitation; people only shown, no action |
| `mtf01_reader` | Read MTF-01 over UART | `/dev/ttyS*` (115200) | `/mtf01/range`, `/mtf01/flow` | No data / out of range → analyzer falls back to a fixed height from `config/scan.yaml` and marks areas as "estimated" |
| `lawn_analyzer` | Masks → %, m², problem list; confirm over 5 frames | `/lawn/seg`, `/coco/detections`, `/mtf01/range` | `/lawn/health`, `/lawn/problems` | Lighting change → flicker → temporal filter; HSV shown alongside for comparison |
| `hsv_baseline` | Classic green-index result | `/image` | `/lawn/hsv_health` | Low-saturation camera → camera-specific thresholds (`config/hsv.yaml`) |
| `lawn_mapper` | Build lawn map from frames + height + flow | `/lawn/seg`, `/mtf01/*` | `/lawn/map`, map files | Flow drift → map distortion; fallback: image-feature stitching offline |
| `web_ui` | Live view, numbers, map | `/lawn/*`, `/coco/detections` | HTTP :8080 | Crash has no effect on perception or recording |
| `led_alert` | Blink LED on a confirmed problem | `/lawn/problems` | GPIO 37 | Not safety-critical |
| `recorder` (rosbag2 + video) | Evidence and benchmarks | selected topics | `bags/`, `videos/` | Disk full → stops recording, perception continues |

## 4. Compute Allocation

| Resource | Workload | Why | Expected load |
|---|---|---|---|
| **BPU** | YOLO11n-seg (INT8, 640 × 640 input) | Main AI workload, continuous real time | Target ≥ 15 FPS |
| **BPU** | Stock COCO YOLO (INT8) — bottles, people | Second concurrent model; reuses the Stage 1 pipeline | ~10 Hz |
| **CPU (8 × A55)** | Decode, mask post-processing, fusion, HSV baseline, mapping, MTF-01 reader, web UI, recording | Light logic and I/O; keeps the BPU free | Target < 60 % total |
| **Off-board** | Training on Kaggle GPU; phone/laptop for viewing | Training is not possible on the device; viewing is optional | Not needed during scanning |

**Concurrent workloads (Stage 3):** lawn segmentation (BPU) + COCO detection (BPU) + sensor fusion and mapping (CPU).

## 5. ROS 2 Graph (Humble / TogetheROS.Bot)

```mermaid
flowchart LR
    cam(hobot_usb_cam) -->|/image · sensor_msgs/Image · 30 Hz| codec(hobot_codec)
    codec -->|/hbmem_img · NV12 · 30 Hz| seg(lawn_seg)
    codec -->|/hbmem_img| det(coco_det)
    seg -->|/lawn/seg · ai_msgs/PerceptionTargets · 15 Hz| ana(lawn_analyzer)
    det -->|/coco/detections · ai_msgs/PerceptionTargets · 10 Hz| ana
    mtf(mtf01_reader) -->|/mtf01/range · sensor_msgs/Range · 50 Hz| ana
    mtf -->|/mtf01/flow · geometry_msgs/TwistStamped · 50 Hz| map(lawn_mapper)
    mtf -->|/mtf01/range| map
    seg -->|/lawn/seg| map
    ana -->|/lawn/health · lawn_scout_msgs/LawnHealth · 10 Hz| ui(web_ui)
    ana -->|/lawn/problems · lawn_scout_msgs/ProblemArray · event| led(led_alert)
    ana -->|/lawn/problems| ui
    map -->|/lawn/map · sensor_msgs/Image · 1 Hz| ui
    cam -->|/image| hsv(hsv_baseline)
    hsv -->|/lawn/hsv_health · LawnHealth · 5 Hz| ui
```

**Services:** `/scan/start` and `/scan/stop` (`std_srvs/Trigger`) start and stop a scan session (new map, new results folder); `/scan/save_map` (`std_srvs/Trigger`) writes the map and report.

**Custom messages (`lawn_scout_msgs`):**
- `LawnHealth`: header, `healthy_pct`, `stressed_pct`, `bare_pct`, `bottle_count`, `height_m`, `source` (seg / hsv).
- `Problem`: header, `type`, `area_m2`, `area_estimated` (bool), `center` (map coordinates), `confidence`, `snapshot_path`. `ProblemArray`: list of `Problem`.

**QoS:**

| Topics | QoS | Reason |
|---|---|---|
| Camera, `/hbmem_img`, `/lawn/seg`, `/coco/detections`, `/mtf01/*` | `sensor_data` (best effort, depth 1–5) | The latest sample matters most |
| `/lawn/problems`, services | Reliable, depth 10 | Events must not be lost |
| `/lawn/map` | Reliable, transient local, depth 1 | A late-joining UI gets the latest map |

**Time synchronisation:** the camera and MTF-01 run at different rates, so `lawn_analyzer` and `lawn_mapper` pair each segmentation result with the MTF-01 sample nearest in time (`message_filters` approximate-time policy, 30 ms tolerance).

All nodes run as the normal user (`sunrise`), never with `sudo`; in Stage 1 a `sudo` process could not receive the TROS topics.

## 6. RDK Constraints and Assumptions

| Item | Assumption / budget |
|---|---|
| Camera | 640 × 480 MJPEG at 30 fps (Stage 1: `/image` ≈ 30 Hz); 1280 × 720 tested for higher scans |
| Model input | 640 × 640 letterboxed (512 × 512 if needed for speed) |
| Latency budget | capture 33 ms + decode 10 ms + BPU 40–60 ms + post-processing 20 ms ≈ **≤ 130 ms** per frame; alert after 5 confirmed frames ≤ 300 ms (T5) |
| Memory | 8 GB; two INT8 models + ROS 2 graph expected < 2 GB |
| Power | RDK X5 ≈ 5–10 W, camera ≈ 1 W, MTF-01 0.5 W, from the 6S battery through a 5 V / 5 A BEC (output checked before connecting) |
| Thermal | Stock heatsink with airflow through the deck vents; 10-minute soak test (T8) |
| Storage | 64 GB microSD; recordings rotated per session |

## 7. Outputs, Actuation and Safe Fallbacks

| Path | Normal | Fallback |
|---|---|---|
| LED alert (GPIO 37) | Blinks on a confirmed problem | Not safety-critical; results are still logged |
| Live view | Browser on port 8080 | Recording continues without a viewer |
| Area in m² | Uses MTF-01 height | Fixed height from config, marked "estimated" |
| Handheld safety | **Propellers removed**, motors not armed, flight controller disconnected | — |

## 8. Extension to Flight (Phases 2–3)

The perception graph stays the same. Additions:
- **Phase 2 (pilot-flown):** the MTF-01 moves to the flight controller's UART6 for position hold; the RDK reads height and pose through **MAVROS** on UART3 instead of `mtf01_reader`. The pilot flies; the RDK only perceives and records. RC failsafes stay enabled.
- **Phase 3 (autonomous):** a `mission_manager` node sends setpoints and mode changes to ArduPilot through MAVROS (scan pattern, pause over problems, return, land), with the pilot's RC switch able to take over at any time and ArduPilot failsafes landing the drone if the RDK or link fails.
