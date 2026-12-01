# Norman Figure 使用说明 / User Guide

**v2.0.0** · 小红书 **N同学** · 抖音 / B站 **耐心的N同学**

根据真实数据和研究问题制作、组装和检查可复现的科研图。内置已发表图件索引、设计样式、Python 绘图及 PDF 工具。可导出 Python 和 R 源文件用于修改与复现。

Design, assemble, and audit reproducible scientific figures from real data. The package includes a published-figure index, style resources, Python plotting and PDF tools, and exportable Python and R sources.

## 安装 / Installation

下载[完整编译版 ZIP](https://github.com/N-tongxue/norman-skill/releases/download/norman-figure-v2.0.0/norman-figure-v2.0.0.zip)，解压得到含五个可执行文件和说明的技能目录。

Download the [compiled ZIP](https://github.com/N-tongxue/norman-skill/releases/download/norman-figure-v2.0.0/norman-figure-v2.0.0.zip) and extract the skill folder with all five executables and documentation.

将完整的 `norman-figure` 文件夹放入支持 `SKILL.md` 的客户端技能目录。可以直接输入“使用 `$norman-figure` 根据 measurements.csv 绘制配对变化，标注观测单位，交付 PDF 和可复用代码。”

Copy the complete `norman-figure` folder into your client’s skill directory. For example, ask “Use `$norman-figure` to plot paired changes from measurements.csv, label the observation unit, and deliver a PDF and reusable code.”

| 系统 / System | 可执行文件 / Executable |
|---|---|
| Windows x64 | `norman-figure.exe` |
| macOS Apple Silicon | `norman-figure-macos-arm64` |
| macOS Intel | `norman-figure-macos-x64` |
| Linux ARM64 (glibc) | `norman-figure-linux-arm64` |
| Linux x64 (glibc) | `norman-figure-linux-x64` |

命令包含运行所需的 Python、Matplotlib 和 PyMuPDF，可离线执行。导出的 R 样式需用本地 R 运行。读取已发表原图或核实期刊最新版要求时，由客户端访问来源。

The commands bundle Python, Matplotlib, and PyMuPDF for offline use. Exported R styles use your local R installation. The host client retrieves published originals and current journal guidance when needed.

## 命令 / Commands

在技能目录打开 PowerShell。macOS 和 Linux 用户选择对应文件。若解压后没有执行权限，先对对应文件运行 `chmod +x`。

Run the following in PowerShell from the skill folder. On macOS and Linux, use the corresponding executable. If the archive did not preserve the executable bit, run `chmod +x` on that file first.

```powershell
.\norman-figure.exe guide
.\norman-figure.exe list
.\norman-figure.exe read references/design-system.md
.\norman-figure.exe extract .\figure-resources
.\norman-figure.exe match --kind paired --output figure.reference.json
.\norman-figure.exe plot paired measurements.csv --x visit --y amount --id subject --order 'baseline,followup' --output Figure_1 --svg
```

| 命令 / Command | 用途 / Purpose |
|---|---|
| `guide`, `list`, `read <resource>` | 查看技能说明，列出和读取内置文件 / Read the skill guide and list or read embedded resources |
| `extract <new-dir>` | 导出参考资料、Python 源码和 R 样式到新目录 / Export references, Python sources, and R styles into a new directory |
| `match` | 匹配已发表图件，输出案例和设计参数 / Match published figure examples and return design settings |
| `plot` | 从 CSV 生成 PDF、PNG、可选 SVG 及设计检查报告 / Plot CSV data to PDF, PNG, optional SVG, and a design report |
| `compose` | 按版面 JSON 组装单页 PDF 面板并保留矢量内容 / Compose single-page PDF panels from a layout JSON while keeping vector content |
| `audit` | 检查 PDF 页面、文字、图像和可选面板布局 / Audit PDF pages, text, images, and optional measured panel layouts |
| `submission` | 按期刊及投稿阶段的配置筛查可测量指标 / Screen measurable properties against a journal and submission stage profile |
| `example` | 用指定格式的 CSV 运行七面板示例 / Render the seven-panel example from a CSV in the documented format |

绘图与 PDF 命令支持 `--help`。导出资源后，参考文档中原有的 `python scripts/…` 示例可用自己的 Python 环境执行，依赖见导出的 `requirements.txt`。

Use `--help` on the plotting and PDF commands. After extracting the resources, run the original `python scripts/…` examples in your own Python environment with the exported `requirements.txt`.
