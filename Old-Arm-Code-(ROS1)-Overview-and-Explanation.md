# ROS1 Arm File Paths

The old arm code can be found in the ros1 [rsx-rover](https://github.com/rsx-utoronto/rsx-rover) mega package.

Most of the arm code can be found within the following file path: rsx-rover/rover/arm/ros1. However, not all folders within it are useful and some crucial arm is shared with software so it can be found in different file paths. The following diagram should illustrate where arm code can be found:
![Arm Folder Strucutre in rsx-rover drawio](https://github.com/user-attachments/assets/ca19bcc4-afd2-4a60-9f03-723ad1e785c6)


# ROS1 Arm Node Architecture

## Standard 6-DoF Nodes

### Arm_Controller

### CAN_recv

### CAN_send

### Safety

### manual

### arm_inverse_kinematics
File Path: rsx-rover/rover/arm/ros1/IK/arm_inverse_kinematics.py

## Arm-Sci Nodes

The only ros node difference between the 6-dof arm and arm-sci arm is that Arm_Sci replaces manual and arm_inverse_kinematics.

### Arm-Sci