# Qwen3-VL Instruct Abliterated · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Image Advanced](#node-1) | `ImageLoader` | 1 / 0 | `IMAGE` · `MASK` · `PATH` |
| [Load Video Advanced](#node-2) | `VideoLoader` | 1 / 0 | `VIDEO` · `PATH` |
| [Load Video Advanced (Path)](#node-3) | `VideoLoaderPath` | 1 / 0 | `VIDEO` · `PATH` |
| [Multiple Paths Input](#node-4) | `MultiplePathsInput` | 2 / 4 | `PATH` |
| [Qwen3 VQA](#node-5) | `Qwen3_VQA` | 10 / 2 | `STRING` |

<a name="node-1"></a>

### Load Image Advanced

Workflow ID `ImageLoader` · Menu `Comfyui_Qwen3-VL-Instruct`

![Load Image Advanced · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `PATH` | `PATH` | — |

<a name="node-2"></a>

### Load Video Advanced

Workflow ID `VideoLoader` · Menu `Comfyui_Qwen3-VL-Instruct`

![Load Video Advanced · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file` | `COMBO` | Dropdown |
| Output 1 | `VIDEO` | `VIDEO` | Video |
| Output 2 | `PATH` | `PATH` | — |

<a name="node-3"></a>

### Load Video Advanced (Path)

Workflow ID `VideoLoaderPath` · Menu `Comfyui_Qwen3-VL-Instruct`

![Load Video Advanced (Path) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file` | `STRING` | Text |
| Output 1 | `VIDEO` | `VIDEO` | Video |
| Output 2 | `PATH` | `PATH` | — |

<a name="node-4"></a>

### Multiple Paths Input

Workflow ID `MultiplePathsInput` · Menu `Comfyui_Qwen3-VL-Instruct`

![Multiple Paths Input · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inputcount` | `INT` | 1 to 1000 |
| Required | `path_1` | `PATH` | — |
| Optional | `sample_fps` | `INT` | 1 to 1000 |
| Optional | `max_frames` | `INT` | Integer |
| Optional | `use_total_frames` | `BOOLEAN` | Boolean |
| Optional | `use_original_fps_as_sample_fps` | `BOOLEAN` | Boolean |
| Output 1 | `paths` | `PATH` | — |

<a name="node-5"></a>

### Qwen3 VQA

Workflow ID `Qwen3_VQA` · Menu `Comfyui_Qwen3-VL-Instruct`

![Qwen3 VQA · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `model` | `COMBO` | Dropdown |
| Required | `quantization` | `COMBO` | Dropdown |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `temperature` | `FLOAT` | 0 to 1 |
| Required | `max_new_tokens` | `INT` | 128 to 256000 |
| Required | `min_pixels` | `INT` | 3136 to 12845056 |
| Required | `max_pixels` | `INT` | 3136 to 12845056 |
| Required | `seed` | `INT` | Integer |
| Required | `attention` | `COMBO` | Dropdown |
| Optional | `source_path` | `PATH` | — |
| Optional | `image` | `IMAGE` | Image batch |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md)
