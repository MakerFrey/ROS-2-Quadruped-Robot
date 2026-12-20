# ROS 2 Quadruped Robot Model

Robot URDF model of a quadruped robot with measurements based on a modified version of the Unitree Go2 URDF model based on real measurements and potential additional modifications. This Repository serves as a guideline package for additional modifications that may be given to the model in the future.

## Preview

| **Robot Quadruped URDF Model** |
|:---:|
| ![Quadruped Robot RViz2](documentation/images/rvizRobot.png) |
| Source: screenshot from RViz2|

| **Unitree Go2 EDU Plus XT16 Setup** (no camera) |
|:---:|
| ![Quadruped Robot XT LiDAR](documentation/images/LiDARXT.png) |
| Source: [LiDAR XT-16 Image](https://support.unitree.com/home/en/developer/Payload) |

|**Stock Unitree Go2 EDU Plus XT16 Setup** |
|:---:|
| ![Quadruped Robot Base](documentation/images/Go2.png) |
| Source: [Go2 EDU Plus Image](https://github.com/gkgk0119gmail-arch/RUDOLPH_Go2-Edu) |

## Requirements

- [Ubuntu 22.04 LTS](https://documentation.ubuntu.com/release-notes/22.04/)
- [ROS 2 Humble — Ubuntu Installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- Graphical URDF Viewer (RViz2)

My development environment utilized Windows 11 Visual Studio Code and Ubuntu 22.04 through [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install)

## Installation 

### Install Dependencies

From the point of installing ROS 2 Humble:

```bash
source /opt/ros/humble/setup.bash

sudo apt update
sudo apt install ros-humble-robot-state-publisher -y
sudo apt install ros-humble-joint-state-publisher-gui -y
sudo apt install ros-humble-rviz2 -y
sudo apt install iburdfdom-tools -y
```

### Clone Repository
```bash
mkdir -p ~/ROS-2-Quadruped-Robot

git clone https://github.com/MakerFrey/ROS-2-Quadruped-Robot.git
cd /quadruped_robot
```

## Usage

### URDF Structure Validation

```bash
source /opt/ros/humble/setup.bash
cd  ~/ROS-2-Quadruped-Robot/quadruped_robot

check_urdf urdf/quadruped_robot.urdf
```

URDF structure validated when the check prints the robot's link tree. The check does not validate physical behaviors or the visualization or placement of every element.

### Direct Source Launch

```bash
cd  ~/ROS-2-Quadruped-Robot/quadruped_robot

ros2 launch ./launch/display.launch.py
```
This will launch:
- `robot_state_publisher` publishing robot's link transform.
- `joint_state_publisher_gui` joint slider GUI for visualization.
- `rviz2` displays the robot model.

### Configuring RViz2

Ensure RViz2 configurations are set to the following to ensure the robot is able to be displayed.

| Setting | Value |  
|---|---|
| Global Options → Fixed Frame | `base_link` |
| Add Display | `RobotModel`  |
| RobotModel → Description Source | `Topic` |
| RobotModel → Description Topic| `/robot_description`  |

## Repository Structure
```text
ROS-2-Quadruped-Robot/
├ README.md
├ LICENSE 
├ .gitignore
├ documentation/
|   └ images/
|        ├ Go2.png
|        ├ LiDARXT.png
|        └ rvizRobot.png   
| 
└ quadruped_robot/          # ROS 2 quadruped URDF package              
    ├ CMakeLists.txt   
    ├ package.xml
    ├ launch/               # ROS 2 Package launch file
    |   └ display.launch.py
    ├ rviz/                 # RViz2 Display Config
    |   └ view.rviz
    └ urdf/                 # Quadruped URDF model
        └ quadruped_robot.urdf
```

## Workflow

1.  Edit `quadruped_robot.urdf`.
2.  Save file changes.
3.  Run `check_urdf`.
4.  Launch & configure RViz2 display to validate changes.

## References
- [ROS 2 Humble Documentation](https://docs.ros.org/en/humble/index.html)
- [ROS 2 URDF tutorials](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html)
- [Go2 EDU Plus Image](https://github.com/gkgk0119gmail-arch/RUDOLPH_Go2-Edu)
- [Go2 Documents & Measurements](https://support.unitree.com/home/zh/developer/about_Go2) 
- [Go2 English Documents & Measurements](https://support.unitree.com/home/en/developer/about_Go2)

## License

This project is licensed under the [Apache License 2.0](LICENSE).


## Author

[Nicolas Frey](https://github.com/MakerFrey)
