# Qwen3-VL Instruct Abliterated

[简体中文](README.md) · English

## About

Ask Qwen3-VL questions about images or video and return the answer as text. Combine multiple media paths for a single request.

**Features**

- Accept images or media file paths
- Set minimum and maximum pixel counts for visual inputs
- Choose quantization, temperature, and response length

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Ask about details in a video</summary>

1. Load a video for analysis.
2. Ask about its contents.
3. Run the vision-language model.
4. Read the text description.

Nodes · [Load Video Advanced](docs-en/ports-01.md#node-2) · [Qwen3 VQA](docs-en/ports-01.md#node-5)

![Ask about details in a video (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Video Advanced wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Package a single media path</summary>

Set `inputcount` to `1` to collect the filename from `path_1` in a path list.

Example node · [Multiple Paths Input](docs-en/ports-01.md#node-4)

![Package a single media path](docs-cn/art/node-004.svg)

</details>

## ComfyUI workflow

[Package a single media path · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/080-qwen-image-descriptor.json)

The preview should contain `synthetic-marker.png`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-qwen3-vl-instruct-abliterated-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Qwen3 VQA`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
