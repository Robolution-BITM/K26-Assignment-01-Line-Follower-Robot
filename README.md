# K26 Assignment 1 - "Lane-Following Two-Wheel Robot"

A differential-drive robot starts a little off-centre and off-heading in a
straight lane (two white lines, 0.5 m apart). Its only senses are a
forward-looking camera, wheel encoders and wheel-speed sensors. Your code must
**see the lane, steer with PID, turn wheel-speed commands into motor torques
with PID, keep track of where it is with odometry, and stop on the green finish
stripe 6 m ahead** - without leaving the lane.

You only edit **`student.py`**.

## Demo - what a finished run looks like

![Demo of the finished robot following the lane, with the live camera feed](recording/demo.gif)

*Left: the PyBullet simulator - the robot drives down the lane and stops on the green finish stripe.
Right: the "Robot camera feed" window showing each stage of your vision pipeline (camera → gray + blur →
edges after ROI → line segments).*
▶ Full-quality video: [`recording/demo.mp4`](recording/demo.mp4)

## Setup (Windows / Linux / macOS)
```
python -m venv venv
venv\Scripts\activate          # Windows   (Linux/macOS: source venv/bin/activate)
pip install -r requirements.txt
python self_test.py                # everything starts as TODO
```

## Running it (double-click friendly)
Double-click `run_mission.py` (or `python run_mission.py`). The PyBullet window opens and the robot does **as much as your
finished functions allow** - anything still `NotImplementedError` is skipped and listed in the window and the console, so you
can test one part at a time and watch it. The window stays open until you close it.

Options: `--headless` (no window), `--seed N` (different start). On Linux you may need to right-click → *Run as a Program* /
*Open with Python*; on Windows just double-click.

### The camera feed (great for Part 5)
`run_mission.py` also opens a second window, **"Robot camera feed"**, with four live panels:
**1** camera · **2** gray + blur · **3** edges after your ROI · **4** your line segments in green.
A panel that says *waiting for: `<function>`* means that stage isn't implemented yet. Tune `detect_edges`,
`region_of_interest` and `detect_line_segments` while watching it. Hide it with `--no-feed`
(it needs `opencv-python`, not `opencv-python-headless`).

## Parts
| # | Topic | Functions in `student.py` | Pts |
|---|-------|---------------------------|-----|
| 1 | Differential-drive kinematics | `wheel_speeds_from_twist`, `twist_from_wheel_speeds` | 10 |
| 2 | Wheel odometry | `update_odometry` | 15 |
| 3 | Transforms / camera geometry | `pose_to_transform`, `transform_point`, `pixel_to_ground` | 15 |
| 4 | PID (used twice) | `PID`, tune `WHEEL_GAINS`, `STEER_GAINS` | 10 |
| 5 | Computer vision | `to_grayscale`, `gaussian_blur`, `detect_edges`, `region_of_interest`, `detect_line_segments` | 20 |
| 6 | Lane geometry & logic | `lane_center_from_segments`, `steering_error`, `plan_speed` | 15 |
| 7 | Full mission | everything together + good gains | 15 |

`python self_test.py --part 3` runs one part (`K26_TRACE=1` shows tracebacks).

## The control loop (what the mission does with your code)
```
camera (15 Hz) ─ to_grayscale ─ gaussian_blur ─ detect_edges ─ region_of_interest
   ─ detect_line_segments ─ pixel_to_ground (each end point → floor, robot frame)
   ─ lane_center_from_segments ─ steering_error ─ steering PID ─► w
encoders (60 Hz) ─ update_odometry ─► x ─ plan_speed ─► v
(v, w) ─ wheel_speeds_from_twist ─► target wheel speeds
target − measured ─ wheel PID (per wheel) ─► motor torques ─► robot
```
Try it: `python run_mission.py --gui --seed 2`. Debug images are written to
`output/segments.png` (detected line segments) and `output/edges.png`.

## What counts as a pass (Part 7, on 4 start positions)
Finish and stop within 15 cm of the green stripe, never leave the lane, finish in **18 s or less**, and be
within **2 cm of the lane centre** after the first 4 s. The starter gains are too weak to do that - tuning is part of the job.

## Submitting (graded run)
1. Finish and test with `python self_test.py` (shows what passes/fails, **not** marks).
2. **Start a screen recording** of your whole screen.
3. Double-click / run `submit.py`. Enter your name and roll number the first time. It re-runs every check and
   the 4 missions with the simulator window visible, then prints an **encrypted submission code** and saves it to the file
   **`submission_code.txt`** (in the same folder as `submit.py`). It contains your marks, the **attempt number**, the time and fingerprints of your files.
   Only the instructor can read it - you can't, and neither can any tool.
4. Stop the recording after the code appears. Send your instructor these **3 things**:
   * **`submission_code.txt`** - send the *file itself* (don't retype it or screenshot it: a copied code can lose
     characters and then can't be read). It is one file that collects **every attempt** (each run adds a new
     encrypted block), so always send the whole file,
   * your **screen recording**, and
   * your **`student.py`**.

Every `submit.py` run is one attempt (counted even if you cancel), so only run it when you are ready.
Don't edit anything except `student.py` - changed files are detected, and your instructor re-runs your
`student.py` on their own machine with different start positions to confirm the marks.

## Rules
* Only `student.py`. Keep names/signatures.
* `cv2` only in `gaussian_blur`, `detect_edges`, `detect_line_segments`, `region_of_interest`.
* Grading uses other random start offsets, so don't hard-code anything.
* The robot must not use ground truth - only what the mission loop passes in.

## Hints
* Tune the wheel PID first (so wheels follow commands), then the steering PID.
* Too much steering `kp` → the robot snakes; add `kd`. Too little → it drifts to a line.
* The simulator's torque limit is ±0.1 N·m per wheel; a big `kp` just saturates.
* Odometry drifts a little because wheels slip - that is normal.
* If steering is wrong, check in order: segments.png → `pixel_to_ground` → `lane_center_from_segments` → gains.
