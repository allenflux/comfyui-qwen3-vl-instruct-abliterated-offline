# Qwen3-VL Instruct Abliterated

简体中文 · [English](README.en.md)

## 简介

使用 Qwen3-VL 对图片或视频进行视觉问答。

**主要功能**

- 支持图像输入和媒体文件路径
- 可按最小和最大像素数限制视觉输入规模
- 可调整量化方式、采样温度和回答长度

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>向模型询问视频画面细节</summary>

读取图片或视频后，针对画面细节提出具体问题，例如人物正在做什么、背景有哪些变化。也可以汇集多个素材路径，在同一次提问中比较。

相关节点　[Load Video Advanced](docs-cn/ports-01.md#node-2) · [Qwen3 VQA](docs-cn/ports-01.md#node-5)

![向模型询问视频画面细节](docs-cn/art/workflow.svg)

![Load Video Advanced 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>整理单个媒体路径</summary>

将 `inputcount` 设为 `1`，把 `path_1` 中的文件名加入路径列表。

示例节点　[Multiple Paths Input](docs-cn/ports-01.md#node-4)

![整理单个媒体路径](docs-cn/art/node-004.svg)

</details>

## ComfyUI 工作流

[整理单个媒体路径 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/080-qwen-image-descriptor.json)

预览文本应包含 `synthetic-marker.png`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-qwen3-vl-instruct-abliterated-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Qwen3 VQA`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-qwen3-vl-instruct-abliterated-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_Qwen3-VL-Instruct-abliterated](https://github.com/T8mars/ComfyUI_Qwen3-VL-Instruct-abliterated.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `3` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
