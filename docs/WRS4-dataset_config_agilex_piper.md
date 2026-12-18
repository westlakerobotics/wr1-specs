# WRS4 — Dataset Configuration: AgileX Piper

**Version:** 1  
**Status:** Draft

The normative keywords defined in [WRS1](./WRS1-dataset.md) apply to this standard.

## 1. Configuration

**Configuration name:** `agilex_piper_wrs4`

**Description:** AgileX Piper robot data configuration.

Datasets MUST conform to [WRS1 — Dataset Standard](./WRS1-dataset.md) and the requirements defined below.

## 2. Episode fields

Each episode MUST contain the following fields unless explicitly marked as optional. Optional fields MAY be omitted.

| Field | Description | Frequency | Data structure |
|---|---|---|---|
| `task_description` | Task description, separated by steps [^1] | 100 Hz | `list[str]` |
| `body.dof_positions` | Body joint DOF positions | 100 Hz | |
| `piper.joint_w` | Piper joint angular velocity | 100 Hz | |
| `piper.joint_current_a` | Piper joint current | 100 Hz | |
| `hand.dof_positions` | Hand joint DOF positions | 100 Hz | |
| `submode` | Optional; MUST be either `WAITING` or `COLLECTING` [^2] | 100 Hz | `str` |
| `camera.front_head.rgb` | Front head camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.left_hand.rgb` | Left hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.right_hand.rgb` | Right hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |

[^1]: Currently, all tasks involve only a single step; therefore, the list always contains one element.

[^2]: `WAITING` is used during the data collector's preparation phase and mistake data collection, while `COLLECTING` is used during formal data collection. Under the current preprocessing pipeline, `WAITING` data participates in preprocessing and is removed after preprocessing is complete.
