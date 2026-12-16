# Autonomous Warehouse Surveillance UGV

A ROS 2 mobile robotics portfolio project for warehouse surveillance and operator-defined patrol workflows. The codebase combines robot simulation, navigation configuration, sensor interfaces, mission management and safety-oriented command handling.

**Stack:** ROS 2 · Gazebo Harmonic · GLIM LiDAR-inertial SLAM · Nav2 · Python · C++ · TF2 · URDF/Xacro

## Engineering highlights

| Component | Implemented source |
| --- | --- |
| Robot & environment | Robot visual assets, Xacro description, Gazebo launch configuration and simulated sensor interfaces |
| Navigation | SLAM/Nav2 configuration, mapping-related utilities, command arbitration and navigation launch contracts |
| Operator dashboard | Browser 2D/3D visualization, robot model rendering, mission management and geofence controls |
| Sensor & health integration | LiDAR/scan adaptation, odometry and IMU interfaces, health-aware command gateway and GNSS quality contracts |
| Verification tooling | Navigation-result tests, visualization and transform tests, launch and sensor contract checks |

## System architecture

```text
Simulated sensors / external interfaces
                 |
       Sensor adapters + TF
                 |
        SLAM / localization
                 |
          Nav2 navigation
                 |
     Arbitration + health checks
                 |
       Simulated drive interface

Operator dashboard <--> ROS 2 mission and telemetry interfaces
```

## Source and documentation

- [Robot description, models and simulation launch](src/warehouse_description/)
- [Mission dashboard and web interface](src/warehouse_dashboard/)
- [Dashboard setup, coordinate handling and test notes](src/warehouse_dashboard/README.md)
- [Bringup contracts and sensor interfaces](src/warehouse_bringup/README.md)
- [Navigation/visualization test source](src/warehouse_dashboard/test/)
- [Original project documentation and migration context](docs/ORIGINAL_PROJECT_README.md)

## Run and inspect

The repository includes several launch paths and legacy configuration. Use the relevant package documentation to resolve the required ROS distribution, dependencies, external SLAM underlay and simulation configuration for your target environment before building.

Use simulated motion only while validating the robot model, map, TF, sensor freshness and navigation behavior. Hardware mode requires separate calibration, commissioning and safety measures. Some documentation retains historical ROS distribution references; do not assume that all launch paths are interchangeable.

## Current status

Warehouse-specific rover assets and navigation/dashboard integration source are present. Full end-to-end warehouse navigation regression evidence, verified collision geometry and physical commissioning remain outstanding; this repository is not a production or safety-certified robot.

The software architecture was migrated from an existing surveillance project. Review the repository's provenance and asset licensing before reuse.

[Mayuresh Shastri — GitHub portfolio](https://github.com/mayureshcode)
