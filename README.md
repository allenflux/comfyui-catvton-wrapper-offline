# CatVTON Wrapper

简体中文 · [English](README.en.md)

## 简介

用人物照片、换装区域蒙版和服装参考图生成试穿效果。

**主要功能**

- 独立接入人物图、服装参考图和蒙版
- 通过 `mask_grow` 扩大换装范围
- 支持混合精度、固定种子与自定义采样步数

<details>
<summary>常用参数的可选值</summary>

- [CatVTON Wrapper](#node-1) · `mixed_precision`  
  `fp32` · `fp16` · `bf16`

</details>

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>用服装参考图生成试穿效果</summary>

相关节点　[CatVTON Wrapper](#node-1)

![用服装参考图生成试穿效果](docs-cn/art/workflow.svg)

![CatVTON Wrapper 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>预览印花 T 恤试穿效果</summary>

![预览印花 T 恤试穿效果](workflow/catvton_example.jpg)

</details>

## ComfyUI 工作流

在画布上添加 [CatVTON Wrapper](#node-1)。

选取人物照片和服装参考图，用蒙版标出需要换装的区域。生成前检查衣领、肩线和袖口，必要时向外扩展蒙版以覆盖原有衣物。

[预览印花 T 恤试穿效果 · JSON](workflow/catvton_example.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-catvton-wrapper-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `CatVTON Wrapper`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>CatVTON Wrapper</summary>

工作流标识 `CatVTONWrapper`　·　菜单 `😺dzNodes/CatVTON Wrapper`

![CatVTON Wrapper · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `refer_image` | `IMAGE` | 图像批次 |
| 必填 | `mask_grow` | `INT` | -999 ～ 999 |
| 必填 | `mixed_precision` | `COMBO` | 下拉选项 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 14.0 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-catvton-wrapper-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_CatVTON_Wrapper](https://github.com/chflame163/ComfyUI_CatVTON_Wrapper) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `7` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `3` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
