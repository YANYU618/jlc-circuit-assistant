---
name: jlc-circuit-assistant
description: Assist with JLCPCB and EasyEDA (嘉立创 / 立创EDA / 立创商城) circuit design across the full hardware workflow, including schematic architecture, LCSC SMT component selection and BOM generation, circuit calculations, PCB layout DFM checks, and Gerber/CPL/BOM export guidance. Portable across different AI agents with pure-Python stdlib scripts and structured references. Use whenever the user asks about 嘉立创, 立创EDA, EasyEDA, JLCPCB, LCSC, SMT贴片, 免费打样, PCB设计, 原理图检查, DFM规范, or generating a JLCPCB BOM.
---

# JLCPCB & EasyEDA Circuit Design Assistant

Provide end-to-end hardware engineering assistance tailored to the JLCPCB, LCSC, and EasyEDA (嘉立创 / 立创商城 / 立创 EDA) ecosystem, designed to run cleanly across any AI agent environment without platform-specific tool dependencies.

## When to Use

- Designing schematics, power trees, MCU minimum systems, or peripheral interfaces intended for EasyEDA and JLCPCB fabrication.
- Selecting components from LCSC (立创商城) with priority on JLCPCB SMT Basic library parts to minimize extended-part feeder fees.
- Generating or validating JLCPCB SMT-ready BOM files (`Comment`, `Designator`, `Footprint`, `LCSC Part #`).
- Running routine hardware calculations (trace width vs. current, voltage dividers, LED current-limiting resistors, LDO thermal dissipation, RC filters).
- Reviewing PCB layout rules, impedance/stackup basics, free prototyping constraints, and DFM checklists before ordering.
- Guiding EasyEDA Pro/Standard export workflows for Gerber, BOM, and Pick-and-Place (CPL) files.

## Cross-Agent Portability Rules

- Rely only on universal capabilities (reasoning, Markdown/CSV output, optional Python 3 standard library execution, and optional web search if available).
- Do not assume platform-specific tool names. If a local shell or Python runtime is available, run the bundled scripts in `scripts/`. If running in a chat-only agent without shell access, perform the same formulas and validation checks inline using the documented rules.
- Never fabricate LCSC part numbers (`Cxxxxxx`), stock counts, or datasheet pinouts. When live web search is unavailable or a part number is unverified, mark the `LCSC Part #` cell as `TBD-Verify-On-LCSC` and give exact search keywords (value, package, voltage/tolerance, Basic library filter).

## Workflow

### 1. Scope the Design and Clarify Missing Constraints

Identify the target board constraints before proposing a circuit or BOM:

- Input power rail(s), required output voltages, and peak current budget.
- Core MCU or IC family, communication interfaces (USB, UART, I2C, SPI, CAN, RS485, RF), and target layer count (2-layer vs. 4-layer).
- Assembly plan: hand-soldered prototype vs. JLCPCB SMT assembly (affects package choice such as 0603/0402 and Basic library prioritization).

If critical specs (such as supply voltage or load current) are missing, state clear engineering assumptions and proceed with a complete first pass, then list the assumptions for confirmation.

### 2. Schematic Architecture and Interface Checklist

Deliver a structured design document in Markdown covering:

- **System block diagram and power tree**: input protection (TVS, fuse/PTC, reverse-polarity protection), buck/LDO stages, power-on sequence, and decoupling strategy.
- **Pinout and net connection table**: explicit signal-to-pin mapping, pull-up/pull-down resistors (I2C pull-ups, boot/reset pins, USB CC 5.1k resistors for Type-C sink), and level-shifting needs.
- **Common schematic pitfall check**: USB-C CC1/CC2 5.1k pull-downs, TX/RX crossover verification, crystal load capacitor matching, ESD protection on external ports, test points and SWD/UART debug headers.

### 3. Run Engineering Calculations

When a Python shell is available, run `scripts/circuit_calc.py` (pure Python 3 standard library, zero external packages) to avoid arithmetic errors:

- Trace width and current (IPC-2221): `python3 scripts/circuit_calc.py trace --current 2.0 --copper-oz 1 --temp-rise 10 --layer external`
- Voltage divider with E24 resistor matching: `python3 scripts/circuit_calc.py divider --vin 12 --vout 3.3 --r1 10000`
- LED current-limiting resistor: `python3 scripts/circuit_calc.py led --vin 5.0 --vf 2.0 --current-ma 10`
- LDO thermal dissipation: `python3 scripts/circuit_calc.py ldo --vin 12 --vout 3.3 --current 0.3 --rth-ja 65`
- RC filter cutoff frequency: `python3 scripts/circuit_calc.py rc --r 10000 --c-uf 0.1`

Show the key assumptions (ambient temperature, copper weight, voltage margin) alongside every calculated value.

### 4. LCSC Component Selection and SMT BOM Generation

Consult `references/lcsc-smt-bom-guide.md` when designing or formatting a BOM:

- Prefer JLCPCB SMT **Basic** library parts (基础库) over **Extended** parts (扩展库) to avoid per-part feeder setup fees.
- Consolidate passive values and footprints (for example, standardize on 0603 or 0402 for general resistors/capacitors, and reuse 10k / 4.7k / 100nF / 10uF where possible).
- Output BOMs using JLCPCB's required columns: `Comment,Designator,Footprint,LCSC Part #`.
- Validate any generated or user-provided BOM CSV with `python3 scripts/bom_validator.py path/to/bom.csv` when a shell is available.

### 5. PCB Layout and JLCPCB DFM Review

Consult `references/jlcpcb-dfm-rules.md` to review or guide layout parameters:

- Provide safe engineering defaults (not just bare factory minimums) for trace width/spacing, via drill/pad size, copper-to-edge clearance, and silkscreen legibility.
- Flag free-prototyping constraints (such as 10cm x 10cm board size and standard FR-4 / copper thickness limits) and paid-option triggers (via-in-pad on 2/4-layer boards, castellated holes, special solder mask or impedance control) before the user places an order.
- Provide a concise pre-fabrication DFM checklist tailored to the user's board.

### 6. EasyEDA Export and Ordering Guidance

When the user is ready to manufacture, provide exact export steps from `references/lcsc-smt-bom-guide.md` covering Gerber generation, DRC verification, BOM and CPL (Pick-and-Place) export, 3D/SMT preview orientation check (especially diodes, LEDs, polarized caps, and IC pin-1 markers), and JLCPCB order placement.

## Gotchas

- Never invent or guess LCSC `Cxxxxxx` part numbers from memory without verifying them. Use `TBD-Verify-On-LCSC` and provide exact filter criteria when live lookup is not available.
- Do not design right at JLCPCB's absolute minimum capability (such as 3.5mil trace or 0.15mm drill) unless high-density BGA routing requires it; safe defaults (6mil+ trace/space, 0.3mm/0.6mm vias) improve yield and avoid extra fees.
- Remind users to check component rotation and pin-1 orientation in JLCPCB's online 3D SMT preview before paying, as CPL rotation offsets between EasyEDA, KiCad, and JLCPCB libraries are a top cause of assembly defects.
- Promotional rules (such as monthly free PCB/FPC coupon eligibility, layer limits, or surface-finish coverage) can change over time; always remind users to verify current coupon terms in the JLCPCB ordering assistant.
