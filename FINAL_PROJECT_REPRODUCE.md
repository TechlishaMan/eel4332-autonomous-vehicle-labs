# Goosebot Final Project — Kevin Garcia-Sanchez

ROS 2 Jazzy + Gazebo Harmonic on Ubuntu 24.04 (WSL2). In every terminal:
    source /opt/ros/jazzy/setup.bash && source ~/goosebot_ws/install/setup.bash
    cd ~/courses/eel4332-autonomous-vehicle-labs

## Saved results
- `final_project_simulation/results/ist_map.yaml` + `ist_map.pgm` — my IST SLAM map (0.05 m/cell)
- `final_project_simulation/results/gps_rtk_comparison/` — `comparison.png`, `metrics.json`
- Robot model/config: `final_project_simulation/src/goosebot_0/` (course defaults, no tuning)

## IST mapping (Steps 3–5)
1. `ros2 launch "$PWD/final_project_simulation/goosebot/world.launch.py" world:="$PWD/final_project_simulation/ist/ist.sdf"`
2. `ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true slam_params_file:="$PWD/final_project_simulation/goosebot/slam_goosebot.yaml"`
3. `rviz2 --ros-args -p use_sim_time:=true` (Fixed Frame: map; LaserScan /scan; Map /map)
4. `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p speed:=0.5 -p turn:=1.0`
5. Save: `ros2 run nav2_map_server map_saver_cli -f "$PWD/final_project_simulation/results/ist_map" --ros-args -p use_sim_time:=true -p save_map_timeout:=20.0`

Route: outer oval corridor → center hall → curved connectors → two left-side classrooms → back to start (loop closure).

## IST navigation (Step 6)
1. World launch as above (SLAM stopped).
2. `ros2 launch "$PWD/final_project_simulation/goosebot/navigation.launch.py" map:="$PWD/final_project_simulation/results/ist_map.yaml"`
3. `rviz2 -d "$(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz" --ros-args -p use_sim_time:=true`
4. 2D Pose Estimate at map origin (0, 0) facing +X (robot spawn point).
5. Nav2 Goal sequence: **Destination 1** = center-left classroom → **Destination 2** = upper-left classroom → **Home** = start/spawn point.

## Campus raw sensors + GPS comparison (Step 9A)
1. `ros2 launch "$PWD/final_project_simulation/goosebot/world.launch.py" world:="$PWD/final_project_simulation/campus/campus.sdf" gps_profile:=comparison`
2. `ros2 launch "$PWD/final_project_simulation/goosebot/gps_compare.launch.py" output:="$PWD/final_project_simulation/results/gps_rtk_comparison"` — wait for READY, drive a ~20 m loop with teleop, stop, Ctrl+C.
3. `python3 final_project_simulation/goosebot/gps_compare.py report --input final_project_simulation/results/gps_rtk_comparison`

| Estimate | RMSE (m) | Final error (m) |
|---|---|---|
| A — odometry + IMU | 0.026 | 0.045 |
| B — A + ordinary GPS | 0.263 | 0.159 |
| C — A + RTK-like GPS | 0.023 | 0.014 |

## Campus RTK-GPS navigation (Step 9B)
1. `ros2 launch "$PWD/final_project_simulation/goosebot/world.launch.py" world:="$PWD/final_project_simulation/campus/campus.sdf" gps_profile:=rtk`
2. `ros2 launch "$PWD/final_project_simulation/goosebot/gps_navigation.launch.py" profile:=rtk reference_map:="$PWD/final_project_simulation/campus/reference.yaml"` — wait for GPS_LOCALIZATION_READY and CAMPUS_MAP_READY.
3. `rviz2 -d "$PWD/final_project_simulation/goosebot/gps_reference_navigation.rviz" --ros-args -p use_sim_time:=true`
4. `python3 final_project_simulation/goosebot/gps_goal.py --waypoint A && python3 final_project_simulation/goosebot/gps_goal.py --waypoint B && python3 final_project_simulation/goosebot/gps_goal.py --home`

## Videos
- IST navigation: https://www.youtube.com/watch?v=afhZDVRX0oU
- Campus navigation: https://www.youtube.com/watch?v=Hd6MWiuaLpM

## Notes
- WSL: `export GALLIUM_DRIVER=d3d12` for GPU rendering; if RViz shows a GLSL error, set Map Color Scheme to `raw` or launch RViz with `LIBGL_ALWAYS_SOFTWARE=1`.
