<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="SDXL Prompt Styler · 按风格模板生成正向与负向提示词"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/128-sdxl-style.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

将自定义描述填入 SDXL 风格模板，生成配套的正向与负向提示词。可保留同一主体描述，切换不同模板比较光线、色彩与构图。

## 使用示例

![编写主体描述 → 选择画面风格模板 → 生成正负提示词 → 切换模板对比画面](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install sdxl-prompt-styler-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SDXL Prompt Styler**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](#node-1) | `SDXLPromptStyler` | 6 / 0 | `STRING` |
| [SDXL Prompt Styler Advanced](#node-2) | `SDXLPromptStylerAdvanced` | 7 / 0 | `STRING` |

<a name="node-1"></a>

### SDXL Prompt Styler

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

<a name="node-2"></a>

### SDXL Prompt Styler Advanced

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
