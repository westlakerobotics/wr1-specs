# WRS4 — Dataset Configuration: Piper

**Version:** 1  
**Status:** Draft

The normative keywords defined in [WRS1](./WRS1-dataset.md) apply to this standard.

## 1. Configuration

**Configuration name:** `piper`

**Description:** Piper robot data configuration.

Datasets MUST conform to [WRS1 — Dataset Standard](./WRS1-dataset.md) and the requirements defined below.

## 2. Episode fields

Each episode MUST contain the following fields.

| Field | Description | Frequency | Data structure |
|---|---|---|---|
| `task_description` | Task description | 100 Hz | |
| `body.dof_positions` | Body joint DOF positions | 100 Hz | |
| `piper.joint_w` | Piper joint angular velocity | 100 Hz | |
| `piper.joint_current_a` | Piper joint current | 100 Hz | |
| `hand.dof_positions` | Hand joint DOF positions | 100 Hz | |
| `submode` | Submode | 100 Hz | |
| `camera.front_head.rgb` | Front head camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.left_hand.rgb` | Left hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.right_hand.rgb` | Right hand camera RGB image | 20 Hz | `array((h, w, 3), dtype=uint8)` |
