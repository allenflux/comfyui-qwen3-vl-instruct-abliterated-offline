# Qwen3-VL Instruct Abliterated · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Load Image Advanced](#node-1) | `ImageLoader` | 1 / 0 | `IMAGE` · `MASK` · `PATH` |
| [Load Video Advanced](#node-2) | `VideoLoader` | 1 / 0 | `VIDEO` · `PATH` |
| [Load Video Advanced (Path)](#node-3) | `VideoLoaderPath` | 1 / 0 | `VIDEO` · `PATH` |
| [Multiple Paths Input](#node-4) | `MultiplePathsInput` | 2 / 4 | `PATH` |
| [Qwen3 VQA](#node-5) | `Qwen3_VQA` | 10 / 2 | `STRING` |

<a name="node-1"></a>

### Load Image Advanced

工作流标识 `ImageLoader`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

![Load Image Advanced · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `PATH` | `PATH` | — |

<a name="node-2"></a>

### Load Video Advanced

工作流标识 `VideoLoader`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

![Load Video Advanced · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file` | `COMBO` | 下拉选项 |
| 输出 1 | `VIDEO` | `VIDEO` | 视频 |
| 输出 2 | `PATH` | `PATH` | — |

<a name="node-3"></a>

### Load Video Advanced (Path)

工作流标识 `VideoLoaderPath`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

![Load Video Advanced (Path) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file` | `STRING` | 文本 |
| 输出 1 | `VIDEO` | `VIDEO` | 视频 |
| 输出 2 | `PATH` | `PATH` | — |

<a name="node-4"></a>

### Multiple Paths Input

工作流标识 `MultiplePathsInput`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

![Multiple Paths Input · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inputcount` | `INT` | 1 ～ 1000 |
| 必填 | `path_1` | `PATH` | — |
| 可选 | `sample_fps` | `INT` | 1 ～ 1000 |
| 可选 | `max_frames` | `INT` | 整数 |
| 可选 | `use_total_frames` | `BOOLEAN` | 布尔值 |
| 可选 | `use_original_fps_as_sample_fps` | `BOOLEAN` | 布尔值 |
| 输出 1 | `paths` | `PATH` | — |

<a name="node-5"></a>

### Qwen3 VQA

工作流标识 `Qwen3_VQA`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

![Qwen3 VQA · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `quantization` | `COMBO` | 下拉选项 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `temperature` | `FLOAT` | 0 ～ 1 |
| 必填 | `max_new_tokens` | `INT` | 128 ～ 256000 |
| 必填 | `min_pixels` | `INT` | 3136 ～ 12845056 |
| 必填 | `max_pixels` | `INT` | 3136 ～ 12845056 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `attention` | `COMBO` | 下拉选项 |
| 可选 | `source_path` | `PATH` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
