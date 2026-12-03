# VINS-Fusion for the M4E simulator: bias-rope version

This is upstream VINS-Fusion (HKUST, commit `be55a93`) with our changes added as separate
commits on the `m4e-biasrope` branch. To see exactly what changed: `git log` and `git diff be55a93`.

## What's changed

| Commit | Change |
|---|---|
| Base build | `failureDetection()` is turned on, but a large bias only prints a message instead of restarting. The Dockerfile also installs rviz |
| **Bias rope** | `vins_estimator/src/estimator/estimator.cpp`: keeps the IMU bias continuous between windows (see the commit message) |
| Configs | `config/m4e_sim/`: simulator camera + the partner's IMU calibration |

## Results (60 % helix in the simulator; each is a single run)

| | Median error | Final error |
|---|---|---|
| Upstream VINS-Fusion | 1.35 m | 8.6 m |
| + bias rope | 1.17 m | 1.6 m |
| + bias rope + `keyframe_parallax 20` (`vins_sim_gzcal_kfpar20.yaml`) | **0.89 m** | **0.71 m** |
| OpenVINS, for comparison | 1.26 m | 2.8 m |

## Build and run (ROS1 Noetic)

```bash
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws/src
git clone <this repo URL> VINS-Fusion && cd VINS-Fusion && git checkout m4e-biasrope
cd ~/catkin_ws && catkin_make && source devel/setup.bash
rosrun vins vins_node ~/catkin_ws/src/VINS-Fusion/config/m4e_sim/vins_sim_gzcal_kfpar20.yaml
```

Or with Docker: `docker build -t ros:vins-fusion docker/` (see `docker/`).

## Things to know

- **The rope assumes a 50 Hz IMU** (the `0.02` in the code). For another IMU rate, change it to 1/rate.
- **The config subscribes to the simulator topics** (`/drone/imu_gzavg50` and the PSDK stereo streams), and its IMU noise values are the partner's calibration converted for VINS-Fusion (per sample at 50 Hz). Change the topics for other data.
- **`estimate_td` and `estimate_extrinsic` must stay `0`.** Estimating the time offset made VINS-Fusion diverge in our tests.
- **Start the replay about 1 s into the recording**, so the IMU is already running when the first image arrives. Otherwise VINS-Fusion can freeze at the start.
- **VINS-Fusion must keep up with the playback.** On a slow laptop, play the recording at 0.2–0.5× speed.
- **The two `/data/vins_*.txt` dump files** are only written if a `/data` folder exists. They're for analysis only.
