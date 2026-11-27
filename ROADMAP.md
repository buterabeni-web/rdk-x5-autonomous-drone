# Roadmap — Lawn Scout (RDK X5)

**Final demo (Dec 15, 2026):** a handheld scan of a real lawn with the drone hardware (propellers removed). The RDK X5 runs a custom segmentation model on the BPU to find **stressed grass** and **bare soil** live, detects **plastic bottles** with a second BPU model, measures each problem in **m²** using the MTF-01, builds a **map of the lawn**, and shows measured results: speed, accuracy, area accuracy, and AI vs. the classic method.

**Next (after Dec 15):** pilot-flown scanning at ~4 m, then autonomous scanning.

| Phase | Dates | Stage | Result | Status |
|---|---|---|---|---|
| 0. Board bring-up, camera, first BPU demo | Nov 1–10 | 1 | Flash, SSH, `/image` at 30 Hz, YOLOv5 on the BPU | ✅ Done |
| 1. Agriculture pivot; HSV lawn experiments | Nov 11–20 | 2 | Grid, outline and live browser view at 640 × 480 | ✅ Done |
| 2. Hardware design and parts | Nov 18–26 | 2 | RDK deck and MTF-01 plate designed and printed; MTF-01 and 6S battery owned | ✅ Done |
| 3. Stage 2 documents | Nov 21–27 | 2 | Proposal, architecture, engineering plan, roadmap, showcase PR | ✅ Submitted |
| 4. Data | Nov 28–30 | 3 | 150+ photos of my lawn and test targets, labelled in Roboflow | ⏳ |
| 5. Model | Nov 30–Dec 1 | 3 | YOLO11n-seg trained and running on the BPU | ⏳ |
| 6. Live app | Dec 2 | 3 | Live coloured view, health %, LED alert | ⏳ |
| 7. Mid-point sharing | **Dec 3, 14:00 UTC** | 3 | Live handheld demo | ⏳ |
| 8. Full system | Dec 4–6 | 3 | On the drone; MTF-01 height; bottle detection; recording; auto-start | ⏳ |
| 9. Results | Dec 7–9 | 3 | Lawn map; area tests; AI vs HSV; benchmarks | ⏳ |
| 10. Film and document | Dec 10–11 | 3 | Demo footage; BENCHMARKS.md, SAFETY.md, Quick Start | ⏳ |
| 11. Submit | Dec 12–15 | 3 | Video, Discord post, final showcase PR | ⏳ |
| 12. Pilot-flown scanning | After Dec 15 | — | Same pipeline from real flight | Planned |
| 13. Autonomous scanning | Later | — | RDK commands the flight controller | Planned |

---

## Stage 3 — Steps

### Phase 4: Data (Nov 28–30)
1. Photograph my lawn, including controlled test targets (dry grass clippings, patches of soil) placed in different spots to add more problem examples; test targets are clearly labelled as such.
2. About 60 % of photos from 3–5 m (pole, window), 40 % from 1–2 m; morning, noon and evening; phone **and** the USB camera.
3. Photograph each problem area many times; include healthy-only photos.
4. Label in Roboflow with polygons: `stressed_patch`, `bare_spot`. Keep a test split of photos not used for training.

### Phase 5: Model (Nov 30–Dec 1)
1. Train YOLO11n-seg on Kaggle.
2. Export and convert to INT8 with the RDK Model Zoo (`rdk_x5`), using 50+ calibration images.
3. Check on the board: `hrt_model_exec perf` for speed; float vs INT8 accuracy.

### Phase 6–7: Live app and mid-point (Dec 2–3)
1. ROS 2 package `lawn_scout`: camera → codec → `lawn_seg` → `lawn_analyzer` → `web_ui`; LED alert.
2. Show it live at the mid-point session.

### Phase 8: Full system (Dec 4–6)
1. Mount the RDK, camera, MTF-01 and battery on the drone; **propellers removed**; RDK powered through the BEC.
2. `mtf01_reader` on the RDK UART; height in `/lawn/health`; areas in m².
3. `coco_det` for bottles and people (second BPU model).
4. Recorder and auto-start on boot.

### Phase 9: Results (Dec 7–9)
1. `lawn_mapper`: walk the lawn in straight lines; save the map and problem list.
2. Area test: 5 tape-measured patches or test targets (clearly labelled as test targets).
3. AI vs HSV on the same test photos.
4. Benchmarks: FPS, latency, CPU/BPU load, temperature, two models together for 5+ minutes.

### Phase 10–11: Film, document, submit (Dec 10–15)
1. Demo video (3–7 min): problem → hardware → **≥ 30 s continuous live AI** → map and results → impact.
2. README Quick Start (clone, build, launch, stop, recovery); BENCHMARKS.md; SAFETY.md.
3. Discord post; update the showcase file to Stage 3; PR before **Dec 15**.

## Safety
- Propellers removed for all handheld and bench work.
- RDK power from a BEC whose output was checked with a multimeter.
- Flight only in Phase 2, with a licensed pilot, RCAA authorization, an open area, a spotter, and failsafes enabled.
