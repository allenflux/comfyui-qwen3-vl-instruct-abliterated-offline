# Qwen3-VL Instruct Abliterated · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### Comfyui_Qwen3-VL-Instruct

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load Image Advanced](ports-01.md#node-1) | `ImageLoader` | 1 / 0 | `IMAGE` · `MASK` · `PATH` |
| [Load Video Advanced](ports-01.md#node-2) | `VideoLoader` | 1 / 0 | `VIDEO` · `PATH` |
| [Load Video Advanced (Path)](ports-01.md#node-3) | `VideoLoaderPath` | 1 / 0 | `VIDEO` · `PATH` |
| [Multiple Paths Input](ports-01.md#node-4) | `MultiplePathsInput` | 2 / 4 | `PATH` |
| [Qwen3 VQA](ports-01.md#node-5) | `Qwen3_VQA` | 10 / 2 | `STRING` |
