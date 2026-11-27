# Robot Forward Kinematics & Hand–Eye Calibration

**Python · NumPy · OpenCV · UFACTORY Lite 6 · November 2026**  
Imperial College London

A robotics laboratory project connecting a six-joint robot's forward-kinematics model with camera and hand–eye calibration. The work combines coordinate transformations, camera modelling and independent-pose validation.

<p align="center">
  <img src="docs/assets/lite6-laboratory.jpeg" alt="UFACTORY Lite 6 robot and laboratory workstation with calibration targets" width="820">
</p>
<p align="center"><em>Lite 6 laboratory setup with the robot-control workstation and calibration targets.</em></p>

## Work completed

- Implemented and verified a Python forward-kinematics model for the six-joint UFACTORY Lite 6 using modified Denavit–Hartenberg parameters and homogeneous transformations.
- Calibrated a wrist-mounted camera in OpenCV using varied chessboard images to estimate camera intrinsics, lens distortion and reprojection error.
- Determined the robot flange-to-camera transformation from varied robot poses and ArUco-marker observations using hand–eye calibration.
- Compared standard and RANSAC-based solutions and validated the complete kinematics-and-vision pipeline using independent poses.

## Methods and engineering purpose

### Forward kinematics

The model composes the transformations between successive joints to predict the robot flange pose from its joint configuration. Modified Denavit–Hartenberg parameters describe the geometry between joint coordinate frames.

### Camera calibration

Chessboard observations at different viewpoints provide the image-to-geometry constraints used to estimate focal parameters, the principal point and lens distortion. Reprojection error describes how closely the estimated camera model predicts the observed image points.

### Hand–eye calibration

The calibration uses the relationship **AX = XB**. Here, **A** represents relative robot-flange motion, **B** represents the corresponding relative camera motion inferred from the calibration target, and **X** is the unknown flange-to-camera transformation. Consistent coordinate-frame conventions are essential when comparing the robot model and image observations.

### Validation

Standard and RANSAC-based solutions were compared, with independent poses used to check the combined pipeline. RANSAC seeks a solution supported by a consistent subset of observations rather than letting individual outliers dominate the estimate.

## Evidence and publication status

This repository currently contains a project case study and laboratory photograph, based on the November 2026 project description. Source code, calibration datasets, numerical error tables and reproducible execution instructions have not yet been published here. No numerical accuracy or robustness improvement is claimed without those results.

The photograph documents the laboratory context; it is not a measurement of calibration accuracy. This is an educational robotics project, not a clinically validated system.

[Return to the engineering portfolio →](https://github.com/Jo-YuHuang/Jo-YuHuang)
