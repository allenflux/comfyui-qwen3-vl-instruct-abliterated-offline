# Qwen3-VL Instruct Abliterated · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### Comfyui_Qwen3-VL-Instruct

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Load Image Advanced](ports-01.md#node-1) | `ImageLoader` | 1 / 0 | `IMAGE` · `MASK` · `PATH` |
| [Load Video Advanced](ports-01.md#node-2) | `VideoLoader` | 1 / 0 | `VIDEO` · `PATH` |
| [Load Video Advanced (Path)](ports-01.md#node-3) | `VideoLoaderPath` | 1 / 0 | `VIDEO` · `PATH` |
| [Multiple Paths Input](ports-01.md#node-4) | `MultiplePathsInput` | 2 / 4 | `PATH` |
| [Qwen3 VQA](ports-01.md#node-5) | `Qwen3_VQA` | 10 / 2 | `STRING` |
