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
| `g1_oem_mistake` | [WRS2 — G1 OEM Mistake](./WRS2-dataset_config_g1_oem_mistake.md) |

New configurations MUST be added to this table before use.

## 4. Episode format

Each episode MUST be stored as an [MPDS](https://mpds-python.readthedocs.io) file named `data.mpds.mp4`.

Episode fields, data types, sampling frequencies, and acquisition or processing requirements MUST conform to the applicable configuration standard.

## 5. Example

```text
<root>/
└── g1_oem_mistake/
    ├── pick_and_place+wr1-robo-4g/
    │   ├── episode_0/
    │   │   └── data.mpds.mp4
    │   └── episode_1/
    │       └── data.mpds.mp4
    └── object_sorting/
        └── episode_0/
            └── data.mpds.mp4
```
