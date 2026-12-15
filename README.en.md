# SDXL Prompt Styler

[简体中文](README.md) · English

## About

Apply a style template to a subject description and generate paired positive and negative prompts for SDXL.

**Features**

- Independent templates for positive and negative prompts
- Separate prompts for the global and local SDXL encoders

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Compare styles for the same subject</summary>

1. Describe the subject.
2. Select a style template.
3. Generate positive and negative prompts.
4. Switch templates and compare images.

Nodes · [SDXL Prompt Styler](#node-1)

![Compare styles for the same subject (Chinese diagram)](docs-cn/art/workflow.svg)

![SDXL Prompt Styler wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Use separate SDXL prompts</summary>

The `base` style pairs the global prompt `paper lantern` with the local prompt `evening` and sends `noise` to both negative inputs.

Example node · [SDXL Prompt Styler Advanced](#node-2)

![Use separate SDXL prompts](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Use separate SDXL prompts · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/128-sdxl-style.json)

The preview should contain `paper lantern`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install sdxl-prompt-styler-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SDXL Prompt Styler`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>SDXL Prompt Styler</summary>

Workflow ID `SDXLPromptStyler` · Menu `utils`

![SDXL Prompt Styler · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_positive` | `STRING` | Text |
| Required | `text_negative` | `STRING` | Text |
| Required | `style` | `COMBO` | Dropdown |
| Required | `log_prompt` | `BOOLEAN` | Boolean |
| Required | `style_positive` | `BOOLEAN` | Boolean |
| Required | `style_negative` | `BOOLEAN` | Boolean |
| Output 1 | `text_positive` | `STRING` | Text |
| Output 2 | `text_negative` | `STRING` | Text |

</details>

<a name="node-2"></a>

<details>
<summary>SDXL Prompt Styler Advanced</summary>

Workflow ID `SDXLPromptStylerAdvanced` · Menu `utils`

![SDXL Prompt Styler Advanced · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_positive_g` | `STRING` | Text |
| Required | `text_positive_l` | `STRING` | Text |
| Required | `text_negative` | `STRING` | Text |
| Required | `style` | `COMBO` | Dropdown |
| Required | `negative_prompt_to` | `COMBO` | Dropdown |
| Required | `copy_to_l` | `BOOLEAN` | Boolean |
| Required | `log_prompt` | `BOOLEAN` | Boolean |
| Output 1 | `text_positive_g` | `STRING` | Text |
| Output 2 | `text_positive_l` | `STRING` | Text |
| Output 3 | `text_positive` | `STRING` | Text |
| Output 4 | `text_negative_g` | `STRING` | Text |
| Output 5 | `text_negative_l` | `STRING` | Text |
| Output 6 | `text_negative` | `STRING` | Text |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
