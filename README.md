# 用 AI Agent 自动生成 NI Multisim 电路 —— 通用接入指南

> 适用对象：想让 AI Agent（WorkBuddy / Claude Code 等）自动生成可编辑 `.ms14` 电路、做离线自检并读取真实仿真数据的人。
> 环境：Windows 10/11 + NI Multisim 14.x（已授权）+ Python 3.10+。
> 工具：开源项目 **MultisimForge**（把 `.ms14` 当 XML 容器读写，按「网表 + 坐标」生成原理图并自动布线）。

---

## 1. 先说结论

**NI Multisim 没有公开的「放元件、画导线」API**，只暴露一个必须在 **32 位进程**里调用的 COM 接口。常见误区是以为装了 Multisim 的 MCP 就能让 Agent 画图——大多数 Multisim MCP 只能打开工程、枚举网络、读仿真结果，**没有放元件/连线接口**，元件库也常缺 74 系列、数码管等原生符号。

目前可行的路线是 **MultisimForge**：

```text
spec.json（网表 + 元件坐标） ──► build ──► .ms14（可编辑）
                                     ├──► check     离线自检（图纸 vs 网表）
                                     ├──► preview   通过 Multisim 导出原理图 PNG
                                     ├──► sim       用 Multisim 引擎跑 OP/AC/TRAN 取真值
                                     └──► capture   真实示波器/波特图面板截图
```

不需要 Multisim 在运行时也能生成并校验电路；只有出图、仿真、截图时才启动 Multisim。

---

## 2. 环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11（仅 Windows；Linux 只能跑离线编解码与布线部分） |
| Multisim | NI Multisim 14.x，已授权安装 |
| Python | 3.10+（建议用带 Pillow / numpy / scipy 的环境） |
| 32 位 Python | **必须**：带 `pywin32`，供 Multisim 32 位 COM 使用（如嵌入式 Python 3.11 32 位，或 `py -3-32`） |
| 可选 | Node.js（仅在 `parts fetch` 回退解码时用到） |

环境变量（可选，不设则自动探测）：

```powershell
$env:MULTISIMFORGE_PYTHON32 = "C:\path\to\python32\python.exe"   # 32 位 Python 路径
```

也可在仓库根目录建 `config.json`，键名同环境变量（如 `{"python32": "C:\\path\\to\\python32\\python.exe"}`）。其余可覆盖项：`multisim_exe`、`samples_dir`、`master_db`、`library_dir`、`work_dir`、`com_idle_timeout`。

---

## 3. 安装

```powershell
git clone <MultisimForge 仓库地址> MultisimForge
cd MultisimForge
python -m pip install -e ".[capture]"        # 含截图依赖；只要画图可省去 [capture]
$env:MULTISIMFORGE_PYTHON32 = "C:\path\to\python32\python.exe"
python -m multisimforge parts init           # 从本机 Multisim 样例建元件模板库，约 30 秒
```

`parts init` 把元件模板写到 `%LOCALAPPDATA%\multisimforge\parts`（机器本地目录，不随仓库分发）。

验证：

```powershell
python -m multisimforge parts list 74LS
```

输出为 JSON 信封，`status` 应为 `PASS`。状态码含义：

| status | exit code | 含义 |
| --- | --- | --- |
| `PASS` | 0 | 全部检查通过 |
| `WARN` | 0 | 可用，但有版面提示（交叉多、自动微调过坐标） |
| `FAIL` | 2 | 设计有错：`problems` 指明问题，必须修 |
| `ERROR` | 1 | 工具或环境失败 |
| `CANCELLED` | 130 | 被中断 |

---

## 4. 让 Agent 接入：三种方式

### 方式 A：CLI（推荐，最稳）

Agent 写 `spec.json`，再调用模块命令。**`.ms14` 的绝对路径建议始终写全**，避免工作目录不同导致的相对路径歧义。

```powershell
cd <MultisimForge目录>
$env:MULTISIMFORGE_PYTHON32 = "C:\path\to\python32\python.exe"
python -m multisimforge build  "<spec.json>" --preview "<preview.png>"
python -m multisimforge inspect "<design.ms14>"
```

Git Bash 写法：

```bash
cd <MultisimForge目录>
MULTISIMFORGE_PYTHON32="C:/path/to/python32/python.exe" \
  python -m multisimforge build "<spec.json>"
```

### 方式 B：MCP Server（让 Agent 以工具形式调用）

在 MCP 客户端配置（如 `~/.workbuddy-ai/mcp.json` 或 Claude Desktop 配置）的 `mcpServers` 下**合并**一项，不要覆盖已有配置：

```json
"multisimforge": {
  "command": "python",
  "args": ["<MultisimForge目录>/mcp_adapter/server.py"],
  "env": {
    "MULTISIMFORGE_PYTHON32": "C:\\path\\to\\python32\\python.exe",
    "PYTHONIOENCODING": "utf-8"
  }
}
```

需先 `python -m pip install -e ".[mcp]"`。改完配置后在客户端信任/启用该服务才生效。

暴露的工具：`runtime_status`、`parts`、`build_schematic`、`preview_design`、`check_design`、`inspect_design`、`list_sections`、`simulate`、`capture_instruments`、`cursor_readings`、`set_sim_time`、`convert_design`、`run_cli`。

MCP 侧写操作默认限制在 `work/` 目录；写到别处需设 `MULTISIMFORGE_MCP_OUTPUT_ROOT`。修改元件库需 `MULTISIMFORGE_MCP_ALLOW_LIBRARY_WRITES=1`。`run_cli` 只读（`check` / `inspect` / `cursors`）。

### 方式 C：Skill（让 Agent 自动识别任务）

把仓库根的 `SKILL.md` 放到 Agent 的技能目录（如 `~/.workbuddy-ai/skills/multisimforge/SKILL.md`），Agent 遇到 Multisim / `.ms14` 任务时会自动加载其中流程与硬规则（例如：仿真数值必须来自真实仿真、截图必须来自真实窗口、不允许画假图）。

---

## 5. 标准画图流程（六步）

### 第 1 步：确认元件与引脚

```powershell
python -m multisimforge parts list 74LS        # 搜索元件库
python -m multisimforge parts show LM555CM     # 引脚顺序、隐藏电源脚、pin_xy 偏移、body 尺寸
python -m multisimforge parts fetch LM555CN    # 库里没有时从 Multisim 主数据库抓取
python -m multisimforge parts harvest "<已有.ms14 或目录>"   # 从现成工程整包采集（含模型+符号）
```

网表里的引脚名必须与 `parts show` 的 `pins` 完全一致。**优先 `parts harvest`**：从已有的、Multisim 能正常打开的 `.ms14` 采集，比 `parts fetch` 更稳（部分 3D/虚拟类别在 NI 的 COM 进程里会崩）。

### 第 2 步：写 `spec.json`

最小可运行示例（仓库自带 `examples/rc_lowpass.json`）：

```json
{
  "netlist": "V1 vin 0 DC 0 AC 1 SIN(0 1 1k)\nR1 vin vout 1k\nC1 vout 0 0.1u\nXSC1 vin vout 0 nc1 0 nc2 OSCILLOSCOPE\n",
  "output": "out/rc.ms14",
  "layout": {
    "V1": [108, 216], "R1": [252, 180], "C1": [396, 252, 90], "XSC1": [540, 126],
    "GND": [[108, 306], [396, 342], [612, 198]]
  },
  "instruments": {"XSC1": {"timebase": "500us", "a_scale": "1V", "b_scale": "1V", "trigger": "none"}},
  "sim_time": "5ms"
}
```

语法速查（完整版见仓库 `docs/spec.md`）：

- **网表**：`*` 注释行，`+` 续行；`0` / `gnd` 是地；网络名不区分大小写。
  - 二端元件：`R1 a b 1k`、`C1 a b 0.1u`、`L1 a b 10m`
  - 电源：`V1 vin 0 DC 12`、`V1 vin 0 DC 0 AC 1 SIN(0 1 1k)`、`V1 vin 0 PULSE(0 2 0 1u 1u 1m 2m)`
  - 库元件（按引脚顺序）：`XU1 inp inn vp vn out LM324AJ`（开头 X 会去掉）
  - 库元件（命名引脚，**推荐用于多引脚数字芯片**）：
    `U1 LM555CN GND=0 TRI=thr OUT=out RST=vcc CON=con THR=thr DIS=dis VCC=vcc`
  - 多单元芯片：`U1.A 74LS20D 1A=x ...` / `U1.B ...` 或 `U1A`，共享一个物理封装；布局里每节单独给坐标
  - 仪器：`XSC1 A+ B+ A- T+ B- T- OSCILLOSCOPE`、`XFG1 + COM - FGEN WAVE=SQUARE FREQ=1k AMPLITUDE=2 OFFSET=0 DUTY=50`、`XBP1 IN+ IN- OUT+ OUT- BODE`、`XMM1 + - MULTIMETER`
- **布局**：坐标单位约 1/96 英寸，栅格 9，填**引脚包围盒中心**；`[x, y]` / `[x, y, 角度]` / `[x, y, 角度, "mirror-x"]`；接地符号集中写在 `"GND": [[x,y], ...]`，每个接地脚下方约 90 放一个；相邻引脚中心距 ≥ 120，离图纸左边/上边 ≥ 100。
- **朝向**：角度顺时针；二端元件 90° 为垂直（信号在上、地在下）；电压/电流源 0° 时正极在上；多引脚元件先看 `parts show` 的 `pin_xy`。
- **文件名限制**：`output` 的 `.ms14` 文件名**只能含字母、数字、下划线、连字符**（仪器预设和探针按文件名匹配）；目录名不限。
- **其他字段**：`instruments`（示波器 timebase/a_scale/b_scale/trigger…，波特图 mode/horizontal/vertical/f_start…）、`sim_time`（交互仿真停止时间，取示波器一格时间的整数倍且长于电路建立时间）、`sheet`（图纸英寸尺寸，默认贴合电路）、`wires`（精确折线）、`colors`、`wire_width`、`net_names`。
- **`wires` 显式走线**：`{"net": [[[x,y],[x,y],...], ...]}`，每段必须水平或垂直，端点落在引脚中心或另一条折线上（共享点自动生成节点）；列出的网络不走自动布线，其余照常自动布线。

### 第 3 步：生成并自检

```powershell
python -m multisimforge build "<spec.json>" --preview "<preview.png>"
```

自动完成：放置 → 旋转/镜像 → 标注 → 障碍感知 A* 自动布线 → 由几何反推电气网络并与网表比对 → 报告重叠、穿元件、交叉数。

- `problems` 非空 = 图纸与网表不一致，**必须修**，不能交付。
- 布线失败时工具会尝试微调元件位置（最多 48 次 / 3 秒）并返回 `WARN`；仍失败则 `RouteError` 且不写文件（不会偷偷把线穿过元件）。
- 可选开关：`--no-auto-repair`（按原样失败）、`--allow-fallback`（接受降级布线，标 `degraded: true`）。
- 打开 `--preview` 图片看版面：线穿元件、元件重叠、交叉过多就调坐标重跑，通常 1～2 轮。

### 第 4 步：核对网表、取真实数据

```powershell
python -m multisimforge inspect "<design.ms14>"        # 元件、网络、仪器设置
python -m multisimforge check   "<design.ms14>"        # 离线自检
python -m multisimforge sim "<design.ms14>" --nets out --tran 20m --csv work/data
python -m multisimforge cursors work/data/tran.csv --column out --x1 1ms --x2 2ms
```

`sim` 支持 `--op`（直流工作点）、`--ac start,stop[,points]`（配 `--out` / `--in`）、`--tran duration[,rate]`、`--at`、`--csv`。注意：Multisim 14.3 重开文件会丢失示波器/波特图已保存的光标位置，所以**测数值优先用 `sim --csv` + `cursors`**，不要依赖界面光标。报告/文档里引用的仿真数字必须来自真实 `sim` 输出，不要把理论估算当仿真值。

### 第 5 步：出图与截图

```powershell
python -m multisimforge preview "<design.ms14>" "<preview.png>"   # 通过 Multisim 导出原理图
python -m multisimforge capture "<design.ms14>" "<输出目录>"       # 可选：自动截真实仪器面板
```

- `preview` 是**静态原理图**：数码管/指示灯显示全亮是未运行默认符号，不是实际输出，文档引用时要注明。
- `capture` 默认 `PrintWindow` 后台抓图，不抢前台；`--desktop-screen` 才占用前台约一分钟（期间别动鼠标键盘）；若已有同名窗口打开会拒绝执行。
- 用 Multisim 交互运行（F5）的截图，建议自己手动截：只截电路区域，保留芯片型号、引脚号、探针/开关状态。

### 第 6 步：交付与人工复核

- 生成后建议用 Multisim 打开并**另存**一份（如 `*_clean.ms14`），确认原生打开正常。
- 交付时说明哪些图是 Multisim 截图、哪些数字来自 `sim`，并列出未解决的 `warnings`（如自动布线交叉数）。

---

## 6. 常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `build` 报 `RouteError` | 给定坐标下没有无交叉通路 | 拉开坐标留通道，或用 `wires` 手工走线 |
| `Wires of different nets cross in N places` | 自动布线交叉，属 `warnings` 不是 `problems` | 电气无误；介意版面就调坐标或用 `wires` |
| 仪器预设/探针不生效 | 输出 `.ms14` 文件名含中文或空格 | 文件名只用字母、数字、下划线、连字符 |
| 库里有元件但生成后符号缺失/报错 | 该元件未被 `parts init` 收录 | `parts harvest` 从现成 `.ms14` 采集，或 `parts fetch` |
| `parts fetch` 偶发崩溃（0xC0000374） | NI 的 `ReplaceComponent` 在 Basic/3D_VIRTUAL 类别有缺陷 | 改用 `parts harvest` 从已有工程采集 |
| Multisim 报数据库加载失败 | 主库路径不对或有残留进程 | 以管理员身份运行 Multisim，检查 `Options → Global Preferences → Paths` 的主库路径（`...\database\MSComp_S.prd`），结束残留 `multisim.exe` |
| 555 单稳态用脉冲电压源触发时交互仿真卡在几十 µs | Multisim 交互引擎对 `PULSE(low high ...)` 处理异常（COM `sim` 正常） | 改用函数发生器 `FGEN` 方波：高占空比 + 偏置=幅值，产生窄低脉冲；其引脚顺序为 `+ / COM / −`（镜像后反转），COM 和 − 都接地 |
| 仿真数值与理论对不上 | 未按真实模型/参数跑 | 用 `sim` 看真实值再与理论对比；检查 `AC 1` 是否写了（AC 扫描必需） |

---

## 7. 参考

- 仓库 `docs/spec.md`：网表语法、布局、仪器预设、sim 输出完整说明
- 仓库 `docs/parts.md`：元件模板库机制与本地路径
- 仓库 `SKILL.md`：给 Agent 的技能规则（硬规则 + 工作流）
- 仓库 `examples/`：`rc_lowpass.json`、`phase_lead.json`、`explicit_wiring.json` 可运行样例
- 仓库 `CHANGELOG.md`：版本变化与已知限制
