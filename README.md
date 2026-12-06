# Robotic Assembly Cell – Data-Driven Cycle-Time Study

**Data-driven analysis and improvement of a 4-robot assembly cell, using 8 hours of open industrial sensor and camera data.**

**Problem:** Where does the cycle time go, how stable is the process, and how could output be increased?

**Key results**
- **Median cycle time 295 s.** Two states take over 50 % of every cycle: S08 assembly and S09 conveyor/wait, in which no robot moves.
- **SPC:** the undisturbed process is very stable (**Cpk 4.15** against an assumed 300 s target), yet **20 %** of cycles exceed 300 s. The losses come from disturbances, not normal variation.
- **Sensor fault detection:** the R02 gripper sensor failure was detected automatically **15 s** after it occurred, with no false alarms on the other robots.
- **Data integration:** found and corrected a constant **9.9 s** clock offset between camera and PLC data. Tested whether missing parts are visible in the images: with a control comparison, they are not (documented negative result, no model trained).
- **Simulation** (SimPy, validated against the measured run): halving S09 gives **+16 %** output per shift, removing disturbances **+4 %**. Robots are only **7–33 %** busy, so the one-tray design limits output; a second tray could in theory give up to **+93 %**, if layout and control allow it.

**Methods & tools:** time study, bottleneck analysis, SPC (I-MR, Cpk), anomaly detection, discrete-event simulation · Python (pandas, matplotlib, SimPy), Jupyter, Git/GitHub, Kaggle.

*Built with AI-assisted coding (Claude Code); I designed the analysis, verified every result and managed the project.*

**Contents:** [Phase 1 – Cycle time](#key-findings-phase-1) · [Phase 2 – SPC](#key-findings-phase-2--spc) · [Phase 3a – Fault detection](#key-findings-phase-3a--sensor-fault-detection) · [Phase 3b – Image data](#key-findings-phase-3b--image-data) · [Phase 4 – Simulation](#key-findings-phase-4--simulation) · [Project structure](#project-structure) · [How to run](#how-to-run) · [Data source & licence](#data-source--licence)

---

Cycle-time analysis of a 4-robot assembly cell using open industrial sensor data (8-hour run, 92 complete cycles).
The goal is to find where cycle time goes, what varies, and where improvement potential lies – the way an
industrial engineer would approach a real production line.

## Key findings (Phase 1)
- **Median cycle time ≈ 295 s**, very stable (72 of 92 cycles within ±1 % of the median).
- **S09 (≈ 85 s, 29 %) has no robot motion** – the tray is on the conveyor / waiting. **S08 assembly (≈ 68 s, 23 %)** is the longest robot state. Together they are over half of every cycle.
- The cell runs **strictly sequentially** – only one robot moves at a time (except during assembly).
- Missing parts in the tray (defect scenarios) do **not** change cycle time.
- **~16 min (≈ 3 cycles of output) lost** in 10 slow cycles; ~70 % of that in cycles 82–84, where all robots ran at about half speed (cause not documented in the dataset).

The 21 cycle states are not documented in the dataset – which robot works in which state was derived from joint-angle motion.

![Cycle time per cycle](outputs/fig1_cycle_time_run_chart.png)
![Typical cycle](outputs/fig2_typical_cycle_timeline.png)
![Time per state](outputs/fig3_state_pareto.png)
![Slow-cycle losses](outputs/fig4_slow_cycle_losses.png)

## Key findings (Phase 2 – SPC)
- The undisturbed cell is **extremely repeatable**: short-term sigma of cycle time is only **0.37 s**. Against an assumed 300 s target, **Cpk = 4.15**.
- Yet **18 of 92 cycles (20 %) exceed 300 s** – the losses come from **special causes** (disturbances), not normal variation.
- **S09 (conveyor/wait) drifted** about 1–1.5 s slower from cycle ~55 to 84, then stepped back below its centre line from cycle 85.
- Recommendation: remove disturbances rather than reduce normal variation.

*The dataset has no spec limits – the 300 s target is an assumption.*

![I-MR cycle time](outputs/fig5_imr_cycle_time.png)
![I-MR S09](outputs/fig7_imr_s09.png)

## Key findings (Phase 3a – Sensor fault detection)
- A simple rule (10 s rolling median, alarm when the signal stays **below 10 % of its normal level for ≥ 10 s**) detects the **R02 gripper potentiometer failure automatically**. The alarm starts at 18:19:30 UTC and is **confirmed at 18:19:40, 15 s after the documented failure** (18:19:25).
- **No false alarms on R01, R03 or R04.** The smallest margin is on R04, whose gripper-open dips reach 17 % of normal against the 10 % threshold.
- The alarm holds for the rest of the run: the median filter removes short raw spikes in the failed signal (≤ 1.5 s). The rule needs no training data and is simple enough for a PLC or edge device.
- **Open question:** at about 14:45 UTC, R02's resting level jumped from about 11,780 to about 14,100, and its regular gripper-open dips stopped. The dataset does not say why, so it is unclear whether this is linked to the later failure.

![Gripper signals](outputs/fig8_gripper_signals.png)
![R02 failure detection](outputs/fig9_r02_failure_detection.png)

## Key findings (Phase 3b – Image data)
- **Data integration:** the camera clock is US Eastern time (UTC−4) and **lags the PLC by a constant 9.9 s** (std 0.19 s), so image records are matched to cycles via the PLC signal `CycleState`, not by timestamp.
- **Labels verified:** the cycle numbers derived from `CycleState` match the PLC cycle counter in **all 93 cycles**. Each image pair gets its defect scenario from the Phase 1 table.
- **Negative result – missing parts are not detectable in the images.** In the assembly-area crop, Normal vs missing-part frames differ by a mean grayscale difference of only **≈ 5** (0–255). The difference does not grow with the number of missing parts.
- **Control:** two *Normal* cycles (11 vs 88) differ by **5.92 (cam0) and 6.74 (cam1)**, which is more than any scenario difference. A classifier would learn noise or time-of-day effects, so **no model was trained**. A possible follow-up is recognising the cycle state from images, because robot positions differ clearly between states.

![Crop and difference image, camera 1, state 8](outputs/fig10_phase3b_crop_diff_cam1_s08.jpg)

*Camera 1, cycle state 8: the same crop for Normal and the three missing-part scenarios, and on the right the difference Normal vs all three missing. The difference is spread-out noise, not a spot where parts are missing.*

## Key findings (Phase 4 – Simulation)
- **The baseline model reproduces the measured run**: the simulated median cycle time is **295.5 s**, against **295.4 s** measured. A hold-out check showed that the share of slow cycles is **not stable within the run**, so the scenario results below are **relative changes vs the baseline**, not absolute forecasts.
- **Shorter S09** (no robot motion): **−25 % → +7.6 %** cycles per 8 h, **−50 % → +16.4 %**. Whether S09 can be shortened that much is an open question, because the dataset does not show what S09 consists of.
- **No disturbances → +3.9 %**, about **3–4 cycles per shift**. This is what the slow cycles cost.
- **Robot utilisation is only 7–33 %**. The cell is limited by its **one-tray, sequential operation**, not by robot capacity.
- **Theoretical:** a **second tray → +93 %**, a **third → +171 %**. With three trays, **R02 becomes the bottleneck (90 % busy)**. This only holds if the layout, conveyor and PLC allow more than one tray in the cell, which needs a feasibility study.

![Improvement scenarios vs baseline](outputs/fig11_phase4_scenarios.png)

## Project structure
```

data/                 raw analog sensor data (7 files)
notebooks/            analysis notebooks
  Phase1_Cycle_Time_Study.ipynb    cycle-time study: state-time table, bottlenecks, slow cycles
  Phase2_SPC.ipynb                 SPC: I-MR control charts and process capability
  Phase3_Anomaly_Detection.ipynb   Phase 3a: R02 gripper sensor fault detection
  Phase3b_Explore_Images.ipynb     Phase 3b step 1: image data, clock offset, cycle labels (Kaggle)
  Phase3b_Step2a_Frames.ipynb      Phase 3b step 2a: frames, crops, control – negative result (Kaggle)
  Phase4_Simulation.ipynb          Phase 4: SimPy model, validation, hold-out check, improvement scenarios
outputs/              charts and the state-time table (Excel)
requirements.txt      Python libraries used
```

## How to run
Requires **Python 3.12**.
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
Then open the notebooks in `notebooks/` and run all cells of each, in this order:

1. `Phase1_Cycle_Time_Study.ipynb` – reads the raw data, builds the state-time table and saves cached copies of the data (`outputs/_cache_*.pkl`)
2. `Phase2_SPC.ipynb` – uses the state-time table from Phase 1
3. `Phase3_Anomaly_Detection.ipynb` – uses the cached robot data from Phase 1 (reads the Excel files itself if the cache is missing)
4. `Phase4_Simulation.ipynb` – uses the state-time table from Phase 1 (`outputs/phase1_state_time_table.xlsx`); takes about 2–3 min to run

No path editing is needed: these notebooks use relative paths (`../data`, `../outputs`), so run them from the `notebooks/` folder (VS Code and Jupyter do this by default).

**Phase 3b runs on Kaggle, not locally** (the image data is too large for the repository). In each Phase 3b notebook, attach these inputs, then run all cells:
- the three parts of the multi-modal dataset (`ff-2024-08-13-multi-modal-dataset`)
- the Phase 1 table `phase1_state_time_table.xlsx` (from `outputs/`), uploaded as a Kaggle dataset

Run `Phase3b_Explore_Images.ipynb` first, then `Phase3b_Step2a_Frames.ipynb`. Each one reads its inputs from `/kaggle/input` and does not need the other's output.

## Roadmap
- [x] Phase 1 – Cycle-time study (state-time table, bottlenecks, slow-cycle analysis)
- [x] Phase 2 – SPC: I-MR control charts and process capability
- [x] Phase 3a – Sensor fault detection (R02 gripper potentiometer failure, false-alarm check)
- [x] Phase 3b – Missing-part image classification (negative result: missing parts not detectable in images)
- [x] Phase 4 – Improvement scenarios with discrete-event simulation

## Data source & licence
Data: *Analog and Multi-modal Manufacturing Datasets Acquired on the Future Factories Platform V2*,
Harik et al., University of South Carolina, 2025 – [arXiv:2502.05020](https://arxiv.org/abs/2502.05020),
[Kaggle](https://www.kaggle.com/datasets/ramyharik/ff-2024-08-13-analog-dataset).
Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); the data in `data/` is redistributed unchanged under the same licence.

## Author
**Karthickk Rahul Srinivasan** – M.Sc. Industrial Engineering, VŠB – Technical University of Ostrava
[LinkedIn](https://www.linkedin.com/in/karthickk-srinivasan)