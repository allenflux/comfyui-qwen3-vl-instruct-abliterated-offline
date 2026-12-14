# ComfyUI\_Qwen3-VL-Instruct-abliterated · 接线图册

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

```mermaid
flowchart LR
    N["Load Image Advanced"]
    A["image · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>PATH"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `PATH` | `PATH` | — |

<a name="node-2"></a>

### Load Video Advanced

工作流标识 `VideoLoader`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

```mermaid
flowchart LR
    N["Load Video Advanced"]
    A["file · COMBO"] -->|必填| N
    N -->|输出| Z["VIDEO<br/>PATH"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file` | `COMBO` | 下拉选项 |
| 输出 1 | `VIDEO` | `VIDEO` | 视频 |
| 输出 2 | `PATH` | `PATH` | — |

<a name="node-3"></a>

### Load Video Advanced (Path)

工作流标识 `VideoLoaderPath`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

```mermaid
flowchart LR
    N["Load Video Advanced (Path)"]
    A["file · STRING"] -->|必填| N
    N -->|输出| Z["VIDEO<br/>PATH"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file` | `STRING` | 文本 |
| 输出 1 | `VIDEO` | `VIDEO` | 视频 |
| 输出 2 | `PATH` | `PATH` | — |

<a name="node-4"></a>

### Multiple Paths Input

工作流标识 `MultiplePathsInput`　·　菜单 `Comfyui_Qwen3-VL-Instruct`

```mermaid
flowchart LR
    N["Multiple Paths Input"]
    A["inputcount · INT<br/>path_1 · PATH"] -->|必填| N
    B["sample_fps · INT<br/>max_frames · INT<br/>use_total_frames · BOOLEAN<br/>use_original_fps_as_sample_fps · BOOLEAN"] -->|可选| N
    N -->|输出| Z["paths · PATH"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Qwen3 VQA"]
    A["text · STRING<br/>model · COMBO<br/>quantization · COMBO<br/>keep_model_loaded · BOOLEAN<br/>另有 6 项"] -->|必填| N
    B["source_path · PATH<br/>image · IMAGE"] -->|可选| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
