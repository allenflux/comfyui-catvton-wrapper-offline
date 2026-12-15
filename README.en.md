# CatVTON Wrapper

[简体中文](README.md) · English

## About

Generate virtual try-on images from a portrait, a garment reference and a mask that defines where the clothing should change.

**Features**

- Use separate inputs for the portrait, garment reference and mask
- Expand the clothing region with `mask_grow`
- Configure mixed precision, seed and sampling steps

<details>
<summary>Supported options for common parameters</summary>

- [CatVTON Wrapper](#node-1) · `mixed_precision`  
  `fp32` · `fp16` · `bf16`

</details>

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Try on a garment from a reference image</summary>

Nodes · [CatVTON Wrapper](#node-1)

![Try on a garment from a reference image (Chinese diagram)](docs-cn/art/workflow.svg)

![CatVTON Wrapper wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Try on a graphic T-shirt</summary>

![Try on a graphic T-shirt](workflow/catvton_example.jpg)

</details>

## ComfyUI workflow

Start with [CatVTON Wrapper](#node-1).

1. Load portrait and garment images.
2. Mask the clothing area.
3. Extend the mask around collar and cuffs.
4. Generate the try-on image.

[Try on a graphic T-shirt · JSON](workflow/catvton_example.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-catvton-wrapper-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `CatVTON Wrapper`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>CatVTON Wrapper</summary>

Workflow ID `CatVTONWrapper` · Menu `😺dzNodes/CatVTON Wrapper`

![CatVTON Wrapper · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `refer_image` | `IMAGE` | Image batch |
| Required | `mask_grow` | `INT` | -999 to 999 |
| Required | `mixed_precision` | `COMBO` | Dropdown |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 14.0 |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
