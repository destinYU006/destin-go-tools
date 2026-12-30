<div align="center">

# Destin Go Tools

### Free engineering calculators that run entirely in your browser
### 免费工程计算工具 · 纯浏览器运行 · 无需安装

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-tools.destin--go.com-0e7c86?style=for-the-badge)](https://tools.destin-go.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![No Install](https://img.shields.io/badge/No_Install-Pure_HTML%2FJS-orange?style=for-the-badge)](#)

**[English](#english) · [中文](#中文) · [🎨 Interactive showcase / 动态展示页](https://tools.destin-go.com/readme.html)**

</div>

---

<a id="english"></a>
## English

A free, open-source collection of engineering calculators for **fluid mechanics, thermodynamics, heat transfer**, cardiovascular CFD and bench verification. Every tool shows its formula and applicability range; nothing you type leaves your browser.

### 🚀 Use it now (free, no sign-up)

| Tool | Link | What it does |
|---|---|---|
| **Engineering Formula Calculators** | [tools.destin-go.com/formulas.html](https://tools.destin-go.com/formulas.html) | 39 calculators: Reynolds number, pipe pressure drop (Darcy–Weisbach/Haaland), pump affinity laws, cavitation/NPSH, blood viscosity (Carreau–Yasuda), unsteady inertia `L·dQ/dt`, ideal gas, isentropic relations, humid air, conduction/convection (Dittus–Boelter/Gnielinski)/radiation, LMTD, property lookup, motor torque–current, and more |
| **Unit Converter (all fields)** | [tools.destin-go.com/units.html](https://tools.destin-go.com/units.html) | 34 quantities, 300+ units — pressure (mmHg/cmH₂O/psi), flow, rotational speed, viscosity (incl. lbf·s/ft²), catheter French size, radiation dose, data, fuel economy… Search by quantity name, unit, or pinyin |
| **CFD & Verification Toolbox** | [tools.destin-go.com](https://tools.destin-go.com) | y⁺ first-cell height, uncertainty & credibility toolbox, ranking audit, V&V 40 self-assessment, sample-size selection |

### ✨ Features

- **Zero install** — single HTML files, works offline after first load
- **Private** — all computation is client-side; no data is uploaded
- **Transparent** — every formula and its validity range is shown next to the inputs
- **Bilingual UI** — Chinese labels with English terms; search works in both languages
- **Sensible defaults** — blood properties (ρ = 1060 kg/m³, μ = 3.5 mPa·s), 46,000 rpm, 3.5 L/min for catheter-pump work

### 🛠️ Run locally / self-host

```bash
git clone https://github.com/destinYU006/destin-go-tools.git
cd destin-go-tools
# open index.html / formulas.html / units.html in any browser — that's it
```

Or deploy the folder to any static host (GitHub Pages, Netlify, Vercel…).

### 📚 Categories

- **Fluid mechanics** — Re, pipe & minor losses, Bernoulli, pump power & affinity, water hammer, cavitation, boundary layer, orifice/Venturi, Stokes settling, capillarity, dimensionless numbers, weirs
- **Thermodynamics** — ideal gas, isentropic, Mach & stagnation, Carnot/COP, humid air, saturation, polytropic, entropy, exergy
- **Heat transfer** — conduction, convection correlations, radiation, LMTD, lumped capacitance, fins, Fo/Bi, properties, CHF, solar gain
- **Cross-disciplinary** — thin-wall hoop stress, motor torque–power–current, battery runtime, sound levels, lens/NA

### 🤝 Contributing

Issues and pull requests are welcome — new calculators, corrected correlations, and translations especially.

### 📄 License

[MIT](LICENSE) — free to use, modify, and redistribute.

---

<a id="中文"></a>
## 中文

一套免费开源的工程计算工具集，覆盖**工程流体力学、热力学、传热学**，以及心血管 CFD 与台架验证。每个工具都标注公式与适用范围；所有计算都在浏览器本地完成，数据不上传。

### 🚀 立即免费使用（无需注册）

| 工具 | 链接 | 功能 |
|---|---|---|
| **工程公式计算** | [tools.destin-go.com/formulas.html](https://tools.destin-go.com/formulas.html) | 39 个计算器：雷诺数、管流压降（Darcy–Weisbach/Haaland）、泵相似律、空化/NPSH、血液黏度（Carreau–Yasuda）、非定常惯性压降 `L·dQ/dt`、理想气体、等熵关系、湿空气焓湿、导热/对流（Dittus–Boelter/Gnielinski）/辐射、LMTD、物性速查、电机转矩-电流等 |
| **全领域单位转换** | [tools.destin-go.com/units.html](https://tools.destin-go.com/units.html) | 34 个物理量、300+ 单位——压力（mmHg/cmH₂O/psi）、流量、转速、黏度（含 lbf·s/ft²）、导管 Fr 号、辐射剂量、数据、油耗等；可按物理量、单位名、拼音搜索 |
| **CFD 与验证工具箱** | [tools.destin-go.com](https://tools.destin-go.com) | y⁺ 第一层网格、不确定度与可信度工具箱、排序审计、V&V 40 自评、样本量选择 |

### ✨ 特点

- **零安装**——单文件 HTML，首次打开后可离线使用
- **隐私**——纯前端计算，不上传任何数据
- **透明**——每个公式及适用范围都写在输入框旁
- **中英双语**——中文标签+英文术语，搜索双语可用
- **贴合实务的默认值**——血液物性（ρ=1060 kg/m³、μ=3.5 mPa·s）、46000 rpm、3.5 L/min

### 🛠️ 本地运行 / 自行部署

```bash
git clone https://github.com/destinYU006/destin-go-tools.git
cd destin-go-tools
# 用浏览器打开 index.html / formulas.html / units.html 即可
```

也可部署到任意静态托管（GitHub Pages、Netlify、Vercel 等）。

### 📚 工具分类

- **流体力学**——Re、沿程/局部损失、伯努利、泵功率与相似律、水锤、空化、边界层、孔板/文丘里、斯托克斯沉降、毛细、无量纲数、堰流
- **热力学**——理想气体、等熵、马赫与滞止参数、卡诺/COP、湿空气、饱和压力、多变过程、熵变、㶲
- **传热学**——导热、对流关联式、辐射、LMTD、集总参数、翅片、Fo/Bi、物性速查、CHF、太阳得热
- **跨学科**——薄壁圆筒应力、电机转矩-功率-电流、电池续航、声压级、透镜/NA

### 🤝 参与贡献

欢迎提 Issue 和 PR——新计算器、关联式修正、翻译都欢迎。

### 📄 开源协议

[MIT](LICENSE)——可自由使用、修改与分发。

---

<div align="center">

Made by [Destin Go](https://destin-go.com) · Computational cardiovascular engineering
<br>由 [Destin Go](https://destin-go.com) 制作 · 计算心血管工程

</div>
