# sdxl prompt styler

将自定义描述填入 SDXL 风格模板，生成配套的正向与负向提示词。可保留同一主体描述，切换不同模板比较光线、色彩与构图。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/128-sdxl-style.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["编写主体描述"] --> B["选择画面风格模板"] --> C["生成正负提示词"] --> D["切换模板对比画面"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install sdxl-prompt-styler-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SDXL Prompt Styler**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Prompt Styler](#node-1) | `SDXLPromptStyler` | 6 / 0 | `STRING` |
| [SDXL Prompt Styler Advanced](#node-2) | `SDXLPromptStylerAdvanced` | 7 / 0 | `STRING` |

<a name="node-1"></a>

### SDXL Prompt Styler

工作流标识 `SDXLPromptStyler`　·　菜单 `utils`

```mermaid
flowchart LR
    N["SDXL Prompt Styler"]
    A["text_positive · STRING<br/>text_negative · STRING<br/>style · COMBO<br/>log_prompt · BOOLEAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["text_positive · STRING<br/>text_negative · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["SDXL Prompt Styler Advanced"]
    A["text_positive_g · STRING<br/>text_positive_l · STRING<br/>text_negative · STRING<br/>style · COMBO<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["text_positive_g · STRING<br/>text_positive_l · STRING<br/>text_positive · STRING<br/>text_negative_g · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
