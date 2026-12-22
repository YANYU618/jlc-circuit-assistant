# JLCPCB & EasyEDA Circuit Design Assistant (`jlc-circuit-assistant`)

一个面向嘉立创（JLCPCB）、立创 EDA（EasyEDA）与立创商城（LCSC）全流程硬件设计的跨平台 AI Agent Skill。内置纯 Python 3 标准库脚本与结构化 DFM / BOM 参考规范，零第三方依赖，可在不同 AI Agent 平台上即装即用。

## 技能介绍

### 核心能力

- **电路方案与原理图指导**：协助规划电源树、MCU 最小系统、接口保护（TVS/PTC/防反接）、引脚连接清单，并排查常见原理图坑点（如 Type-C CC1/CC2 5.1k 下拉、TX/RX 交叉、晶振负载电容、ESD 保护等）。
- **立创商城选型与标准化 BOM**：优先推荐嘉立创 SMT 基础库（Basic）器件以减少换料费，按 `Comment,Designator,Footprint,LCSC Part #` 标准格式生成 BOM，且严禁编造 `Cxxxxxx` 编号（未联网验证时标注 `TBD-Verify-On-LCSC` 并给出搜索条件）。
- **纯标准库电路计算脚本**（`scripts/circuit_calc.py`）：
  - IPC-2221 走线宽度与载流计算（自动给出嘉立创安全线宽建议）
  - 分压电阻计算与 E24 标准阻值匹配
  - LED 限流电阻与封装功率评估
  - LDO 功耗、效率与结温温升估算
  - RC 滤波器截止频率与阻容反算
- **BOM 自动校验脚本**（`scripts/bom_validator.py`）：检查必需表头、空值、重复位号、`Cxxxxxx` 编号格式，并支持一键生成空白模板。
- **PCB Layout 与 DFM 检查**：内置 2/4/6 层板安全默认值与嘉立创工艺极限对比、层叠建议、免费打样常见约束及投板前 DFM 自检清单。
- **EasyEDA 导出与下单指导**：覆盖专业版与标准版的 Gerber、BOM、坐标文件（CPL）导出流程及 3D SMT 预览极性核对要点。

### 跨平台兼容性设计

- 不绑定任何单一平台的专有工具名。
- 随附脚本仅使用 **Python 3 标准库**，无需安装任何第三方包。
- 在没有本地终端 / Python 执行环境的纯对话 Agent 中，也能自动降级按 `SKILL.md` 与 `references/` 内置公式和规则完成计算与审查。

---

## 仓库目录结构

```text
jlc-circuit-assistant/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── jlc-circuit-assistant/
        ├── SKILL.md
        ├── references/
        │   ├── jlcpcb-dfm-rules.md
        │   └── lcsc-smt-bom-guide.md
        └── scripts/
            ├── circuit_calc.py
            └── bom_validator.py
```

---

## 安装与配置说明

### 1. 通过 Skills CLI 安装（推荐）

```bash
npx skills add YANYU618/jlc-circuit-assistant --skill jlc-circuit-assistant
```

### 2. 在其他 Agent 平台手动导入

- **支持 UI 上传的平台**：下载仓库 ZIP 或将 `skills/jlc-circuit-assistant/` 目录导入技能管理界面。
- **本地 Agent 目录**：将 `skills/jlc-circuit-assistant/` 复制到对应工具的 `skills/` 目录即可自动识别。
- **纯对话 / 自定义系统提示词平台**：将 `SKILL.md` 内容粘贴为系统指令，并按需附上 `references/` 下的参考文档。

### 3. 脚本单独调用示例

```bash
# 走线载流计算（2A，1oz 外层铜，允许温升 10℃）
python3 skills/jlc-circuit-assistant/scripts/circuit_calc.py trace --current 2.0 --copper-oz 1 --temp-rise 10 --layer external

# 分压电阻计算（12V -> 3.3V，R1=10k）
python3 skills/jlc-circuit-assistant/scripts/circuit_calc.py divider --vin 12 --vout 3.3 --r1 10000

# LED 限流电阻计算
python3 skills/jlc-circuit-assistant/scripts/circuit_calc.py led --vin 5.0 --vf 2.0 --current-ma 10

# LDO 发热与效率评估
python3 skills/jlc-circuit-assistant/scripts/circuit_calc.py ldo --vin 12 --vout 3.3 --current 0.3 --rth-ja 65

# RC 滤波截止频率
python3 skills/jlc-circuit-assistant/scripts/circuit_calc.py rc --r 10000 --c-uf 0.1

# 生成并校验嘉立创 SMT BOM 模板
python3 skills/jlc-circuit-assistant/scripts/bom_validator.py --template bom.csv
python3 skills/jlc-circuit-assistant/scripts/bom_validator.py bom.csv
```

---

## 使用示例

- 「帮我设计一块基于 ESP32-S3、Type-C 供电的 2 层嘉立创免费打样开发板原理图方案，并核算 3.3V 电源走线线宽和 LDO 发热」
- 「帮我生成一份用于嘉立创 SMT 贴片的 STM32 最小系统 BOM，并给出出 Gerber 和坐标文件的自检清单」
- 「检查我的 4 层板设计是否符合嘉立创常规 DFM 规范，有哪些容易触发额外加价的地方？」

---

## License

本项目采用 [MIT License](./LICENSE) 开源协议。
