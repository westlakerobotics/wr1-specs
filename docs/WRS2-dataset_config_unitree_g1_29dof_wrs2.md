# WRS2 — Dataset Configuration: Unitree G1 29-DOF

**Version:** 1  
**Status:** Draft

The normative keywords defined in [WRS1](./WRS1-dataset.md) apply to this standard.

## 1. Configuration

**Configuration name:** `unitree_g1_29dof_wrs2`

**Description:** Unitree G1 with a 29-DOF configuration.

Datasets MUST conform to [WRS1 — Dataset Standard](./WRS1-dataset.md) and the requirements defined below.

## 2. Episode fields

Each episode MUST contain the following fields unless explicitly marked as optional. Optional fields MAY be omitted.

| Field | Description | Frequency | Data structure |
|---|---|---|---|
| `task_description` | Task description, separated by steps [^1] | 100 Hz | `list[str]` |
| `submode` | Optional; MUST be either `WAITING` or `COLLECTING` [^2] | 100 Hz | `str` |
| `camera.front_head.rgb` | Head camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.front_head_wide.rgb` | Optional; wide-angle head camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.left_hand.rgb` | Left hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.right_hand.rgb` | Right hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `imu.orientation` | IMU orientation quaternion `[qw, qx, qy, qz]` | 100 Hz | `array((4,), dtype=float64)` |
| `body.dof_positions` | Body joint DOF positions | 100 Hz | `array((d_body,), dtype=float64)` |
| `hand.dof_positions` | Hand joint DOF positions | 100 Hz | `array((d_hand,), dtype=float64)` |
| `mocap.body.poses` | Motion capture body keypoint poses; each keypoint is represented as `[x, y, z, qw, qx, qy, qz]` | 100 Hz | `array((n_keypoints, 7), dtype=float64)` |
| `mocap.hand.dof_positions` | Motion capture target hand joint DOF positions | 100 Hz | `array((d_hand,), dtype=float64)` |

[^1]: Currently, all tasks involve only a single step; therefore, the list always contains one element.

[^2]: `WAITING` is used during the data collector's preparation phase and mistake data collection, while `COLLECTING` is used during formal data collection. Under the current preprocessing pipeline, `WAITING` data participates in preprocessing and is removed after preprocessing is complete.
