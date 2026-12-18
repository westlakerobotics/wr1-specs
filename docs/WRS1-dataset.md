# WRS1 — Dataset Standard

**Version:** 1  
**Status:** Draft

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when appearing in uppercase.

## 1. Directory structure

Datasets MUST conform to the following directory structure:

`<root>/<config_name>/<task_name>[+<device_name>]/episode_<session_id>/data.mpds.mp4`

## 2. Naming specifications

| Field | Description | Requirements |
|---|---|---|
| `config_name` | Data acquisition or processing configuration | MUST be a permitted configuration name |
| `task_name` | Task or collection objective | MUST use `snake_case` |
| `device_name` | Name of the data collection device | MAY be specified; MUST be filesystem-safe |
| `session_id` | Recording session identifier | MUST be unique within the parent directory |

The `+` character is reserved as the separator between `task_name` and `device_name` and MUST NOT appear in field values.

## 3. Permitted configurations

Only `config_name` is restricted to a predefined set of values.

| Configuration name | Applicable standard |
|---|---|
| `wrs2_unitree_g1_29dof` | [WRS2 — Unitree G1 29-DOF](./WRS2-dataset_config_unitree_g1_29dof.md) |
| `wrs3_unitree_g1_29dof` | [WRS3 — Unitree G1 29-DOF](./WRS3-dataset_config_unitree_g1_29dof.md) |
| `wrs4_agilex_piper` | [WRS4 — AgileX Piper](./WRS4-dataset_config_agilex_piper.md) |

New configurations MUST be added to this table before use.

### 3.1. Configuration definition

A new configuration MUST be defined for:

- Changes to robot embodiment, kinematics, or sensor configuration that materially affect the recorded data.
- Backward-incompatible changes to episode fields, data types, shapes, or semantics.
- Backward-incompatible changes to sampling frequencies or temporal alignment.
- Changes to data collection or processing procedures that break compatibility with the existing configuration.

Differences in tasks or collection objectives MUST NOT, by themselves, warrant a new configuration.

For example, G1 OEM and G1 with dual RealSense cameras require distinct configurations, whereas pick-and-place and object sorting using the same setup do not.

## 4. Episode format

Each episode MUST be stored as an [MPDS](https://mpds-python.readthedocs.io) file named `data.mpds.mp4`.

Episode fields, data types, sampling frequencies, and acquisition or processing requirements MUST conform to the applicable configuration standard.

## 5. Example

```text
<root>/
└── wrs2_unitree_g1_29dof/
    ├── pick_and_place+wr1-robo-4g/
    │   ├── episode_0/
    │   │   └── data.mpds.mp4
    │   └── episode_1/
    │       └── data.mpds.mp4
    └── object_sorting/
        └── episode_0/
            └── data.mpds.mp4
```
