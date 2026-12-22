# LCSC Component Selection, SMT BOM & EasyEDA Export Guide

## 1. JLCPCB SMT BOM CSV Format

JLCPCB SMT assembly accepts `.csv`, `.xls`, or `.xlsx` BOM files with four standard columns:

```csv
Comment,Designator,Footprint,LCSC Part #
10k,R1 R2 R5,0603,C25804
100nF,C1 C2 C3,0603,C14663
```

- **Comment**: Component value or part model (for example `10k 1%`, `100nF 50V X7R`, `AMS1117-3.3`).
- **Designator**: Reference designators separated by commas or spaces (`R1, R2` or `R1 R2`). Never duplicate a designator across two rows.
- **Footprint**: Package name matching the PCB footprint (`0603`, `0402`, `SOT-23-5`, `QFN-32`).
- **LCSC Part #** (or `JLCPCB Part #`): Exact LCSC catalog number starting with `C` followed by digits (for example `C25804`). If unverified, mark `TBD-Verify-On-LCSC` and verify stock on LCSC before ordering.

## 2. CPL / Pick-and-Place File Format

JLCPCB expects coordinates in millimeters with these exact headers:

```csv
Designator,Mid X,Mid Y,Rotation,Layer
R1,12.50mm,24.10mm,90,Top
```

- Always verify component rotation in JLCPCB's online **3D SMT Preview** after uploading BOM + CPL.
- Pay special attention to polarized parts: diodes, LEDs, tantalum/electrolytic capacitors, MOSFETs, and IC pin-1 orientation.

## 3. LCSC Basic vs. Extended Library Strategy

- **Basic Library (基础库)**: No feeder change fee per unique part. Always select Basic parts for resistors, capacitors, common LEDs, diodes, transistors, and standard regulators whenever possible.
- **Extended Library (扩展库)**: Incurs a per-unique-part feeder setup fee (and sometimes minimum order or pre-order lead time). Minimize the count of distinct Extended parts.
- **Value consolidation tips**:
  - Standardize passive package size (0603 is easy to hand-rework and widely available in Basic; 0402 saves space for dense 4-layer boards).
  - Reuse common resistor values (e.g., 1k, 4.7k, 5.1k, 10k, 100k) and capacitor values (100nF, 1uF, 10uF, 22uF) instead of introducing near-duplicate values.
  - Check voltage derating: use >= 2x working voltage for MLCC capacitors (for example, 16V or 25V X5R/X7R rated caps on a 5V rail to avoid DC bias capacitance loss).
  - For single-side SMT cost savings, place all SMD components on the Top layer and avoid double-sided SMD assembly unless board size demands it.

## 4. EasyEDA (嘉立创 EDA) Export Steps

### EasyEDA Pro (专业版)

1. Run **Design -> Check DRC** (设计 -> 检查 DRC) and resolve all errors.
2. **Gerber**: Click **Export -> PCB Fabrication File (Gerber)** (导出 -> PCB 制板文件 Gerber), run DRC check if prompted, and save the `.zip` archive.
3. **BOM**: Click **Export -> BOM** (导出 -> 物料清单 BOM), ensure `Supplier Part` / `LCSC Part #` is included, and export as `.csv` or `.xlsx`.
4. **Pick & Place (CPL)**: Click **Export -> Pick and Place File** (导出 -> 坐标文件), select millimeter units, and export `.csv`.
5. **One-click JLCPCB Order**: Alternatively, use **Order -> Order PCB / SMT** directly inside EasyEDA Pro to push Gerber, BOM, and CPL to the JLCPCB order page automatically.

### EasyEDA Standard (标准版)

1. Run **Design -> Check DRC** from the PCB canvas.
2. **Gerber**: **File -> Generate PCB Fabrication File (Gerber)**.
3. **BOM**: **File -> Export BOM** (verify LCSC C-numbers are mapped to every SMT part).
4. **CPL**: **File -> Export Pick and Place File**.
5. Upload Gerber `.zip`, BOM `.csv`, and CPL `.csv` on the JLCPCB PCB + SMT order page, then inspect every part in the online 3D assembly preview before checkout.
