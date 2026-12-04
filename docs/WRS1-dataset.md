# WR1 数据规范

Version: v1
Status: draft

## 版本控制

数据规范版本号由 `vN`、`vNa0`、`vNb0`、`vNa0_variant` 等组成，其中：
- `vN`：表示第 N 个的 stable 稳定发布 版本，N 为整数（如 `v0`, `v1`, `v2`）
- `vNa0`：表示第 N 个版本的 alpha 版本，a 为整数（如 `v1a0`, `v1a1`, `v2a0`）
- `vNb0`：表示第 N 个版本的 beta 版本，b 为整数（如 `v1b0`, `v1b1`, `v2b0`）
- `vNa0_variant`：表示第 N 个版本的 alpha 版本的变体，variant 为字符串（如 `v1a0_variant`, `v2a0_variant`）

在以下情况下，必须提升主版本号 N：
- 数据集的结构发生了变化，导致与之前版本不兼容。这包括但不限于：
  - 新增或删除字段
  - 字段的数据类型发生了变化
  - 字段的含义发生了变化
  - 字段的频率发生了变化

## Episode 集合目录结构

每条采集的 episode 保存在 `<root>/<robot_name>/<version:vN>/<date:YYYYMMDD>_<task>/episode_<N>/data.mpds.mp4` 下：

- `<root>`: 数据集根目录
- `<robot_name>`: 机器人名称（如 `g1`, `piper`）
- `<version:vN>`: 数据集版本（如 `v0`, `v1`, `v1a0`, `v1b0`, `v1a0_variant`）
- `<date:YYYYMMDD>`: 采集日期（如 `20260626`）
- `<task>`: 任务名称（如 `pick_cube_bottle`）
- `episode_<N>`: episode 序号（如 `episode_0`, `episode_1000`），不允许填充

示例：
- `<root>/g1/v1/20260626_pick_cube_bottle/episode_0/data.mpds.mp4`
- `<root>/piperx/v1a0_bfloat16_h265/20260626_pick_cube_bottle/episode_1000/data.mpds.mp4`

## Episode 字段说明

每个 episode 是一个 [MPDS](https://mpds-python.readthedocs.io) 文件。每个 episode 包含以下字段：

| 字段 | 说明 | 频率 | 数据结构 |
| --- | --- | --- | --- |
| `task_description` | 任务描述；按步骤分开[^1] | 100Hz | `array((n,), dtype=str)` |
| `submode` | （可选）子模式，必须是以下选项之一：`WAITING`/`COLLECTING`[^2] | 100Hz | `str` |
| `camera.front_head.rgb` | 头部相机 RGB 图像 | 20Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.front_head_wide.rgb` | （可选）头部广角相机 RGB 图像 | 20Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.left_hand.rgb` | 左手相机 RGB 图像 | 20Hz | `array((h, w, 3), dtype=uint8)` |
| `camera.right_hand.rgb` | 右手相机 RGB 图像 | 20Hz | `array((h, w, 3), dtype=uint8)` |
| `imu.orientation` | IMU 方向四元数 `[qw, qx, qy, qz]` | 100Hz | `array((4,), dtype=float64)` |
| `body.dof_positions` | 机身关节自由度位置 | 100Hz | `array((d_body,), dtype=float64)` |
| `hand.dof_positions` | 手部关节自由度位置 | 100Hz | `array((d_hand,), dtype=float64)` |
| `mocap.body.poses` | 动捕机身关键点位姿；每个关键点为 `[x, y, z, qw, qx, qy, qz]` | 100Hz | `array((n_keypoints, 7), dtype=float64)` |
| `mocap.hand.dof_positions` | 动捕手部关节目标自由度位置 | 100Hz | `array((d_hand,), dtype=float64)` |

[^1]: 当前一切任务仅涉及单个步骤，因此，n 始终为 1。
[^2]: `WAITING` 用于数采人员的准备阶段及 mistake 数据采集，`COLLECTING` 用于正式数据采集。按照现有预处理流程，`WAITING` 数据会参与预处理，并在预处理结束后被删除。