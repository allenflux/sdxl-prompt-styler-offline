# SDXL Prompt Styler

简体中文 · [English](README.en.md)

## 简介

将自定义描述填入 SDXL 风格模板，生成配套的正向与负向提示词。

**主要功能**

- 分别选择正向和负向提示词模板
- 支持为 SDXL 的全局与局部编码器提供不同描述

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>为同一主体试用不同画风</summary>

将主体描述填入风格模板，一次生成配套的正向与负向提示词。保持主体和种子一致，轮换不同模板，比较光线、色彩和构图。

相关节点　[SDXL Prompt Styler](#node-1)

![为同一主体试用不同画风](docs-cn/art/workflow.svg)

![SDXL Prompt Styler 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>分开设置双路提示词</summary>

在 `base` 样式下，全局描述为 `paper lantern`，局部描述为 `evening`，两路共用负向词 `noise`。

示例节点　[SDXL Prompt Styler Advanced](#node-2)

![分开设置双路提示词](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[分开设置双路提示词 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/128-sdxl-style.json)

预览文本应包含 `paper lantern`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install sdxl-prompt-styler-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SDXL Prompt Styler`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>SDXL Prompt Styler</summary>

工作流标识 `SDXLPromptStyler`　·　菜单 `utils`

![SDXL Prompt Styler · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_positive` | `STRING` | 文本 |
| 必填 | `text_negative` | `STRING` | 文本 |
| 必填 | `style` | `COMBO` | 下拉选项 |
| 必填 | `log_prompt` | `BOOLEAN` | 布尔值 |
| 必填 | `style_positive` | `BOOLEAN` | 布尔值 |
| 必填 | `style_negative` | `BOOLEAN` | 布尔值 |
| 输出 1 | `text_positive` | `STRING` | 文本 |
| 输出 2 | `text_negative` | `STRING` | 文本 |

</details>

<a name="node-2"></a>

<details>
<summary>SDXL Prompt Styler Advanced</summary>

工作流标识 `SDXLPromptStylerAdvanced`　·　菜单 `utils`

![SDXL Prompt Styler Advanced · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_positive_g` | `STRING` | 文本 |
| 必填 | `text_positive_l` | `STRING` | 文本 |
| 必填 | `text_negative` | `STRING` | 文本 |
| 必填 | `style` | `COMBO` | 下拉选项 |
| 必填 | `negative_prompt_to` | `COMBO` | 下拉选项 |
| 必填 | `copy_to_l` | `BOOLEAN` | 布尔值 |
| 必填 | `log_prompt` | `BOOLEAN` | 布尔值 |
| 输出 1 | `text_positive_g` | `STRING` | 文本 |
| 输出 2 | `text_positive_l` | `STRING` | 文本 |
| 输出 3 | `text_positive` | `STRING` | 文本 |
| 输出 4 | `text_negative_g` | `STRING` | 文本 |
| 输出 5 | `text_negative_l` | `STRING` | 文本 |
| 输出 6 | `text_negative` | `STRING` | 文本 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# sdxl-prompt-styler-offline

Offline-ready, memory-guarded repackaging of [sdxl_prompt_styler](https://github.com/twri/sdxl_prompt_styler) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
