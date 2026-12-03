# Four-Bay Warren Truss Bridge — Structural Analysis & Cost Optimization

**Institution:** LaGuardia Community College (CUNY) — MEC Department  
**Course:** MAE 101 – Engineering Laboratory I  
**Author(s):** Ronish Bk, `[Insert Group Member Names]`  
**Tools:** SAP2000 v25.3.1, Microsoft Excel  

---

## Overview

This repository contains the structural modeling, finite-element analysis, section optimization, material cost evaluation, and physical prototype testing for a **63-foot-long, 26-foot-wide, four-bay steel Warren truss bridge**.

Starting from a uniform baseline design (`W10x68` for all 39 steel members), each member was resized based on combined dead and impact-amplified live loads (`DSTL4`) using ASTM A36 structural steel ($\sigma_{\max} = 36,000\text{ psi}$, $S.F. = 1.5$, $\sigma_{\text{all}} = 24,000\text{ psi}$). Optimizing the steel sections reduced total steel weight by **51.4%** and cut total bridge material cost by **44.7%** (from **$15,485.00** down to **$8,565.68**) while maintaining safe design ratios across all members.

---

## Key Project Specifications

| Parameter | Value |
| :--- | :--- |
| **Bridge Type** | Four-Bay Equilateral Warren Truss (2 parallel trusses) |
| **Total Span / Width / Height** | $63\text{ ft}$ / $26\text{ ft}$ / $13.64\text{ ft}$ |
| **Panel / Member Length** | $15.75\text{ ft}$ (truss members), $26\text{ ft}$ (transverse bracing & floor beams) |
| **Total Steel Frame Members** | 39 (30 truss members + 4 top struts + 5 bottom floor beams) |
| **Steel Material** | ASTM A36 ($\sigma_{\max} = 36,000\text{ psi}$, $\gamma = 490\text{ lb/ft}^3$, $E = 29,000\text{ ksi}$) |
| **Concrete Roadway Deck** | $63\text{ ft} \times 26\text{ ft} \times 8\text{ in}$ (`4000Psi`, $\gamma = 150\text{ lb/ft}^3$, `f11 = f22 = 0`) |
| **Dynamic Impact Factor** | $27\%$ ($1.27 \times$ static axle loads) |

---

## Engineering Equations

- **Static Equilibrium (Method of Joints):**
  $$\sum F_x = 0, \qquad \sum F_y = 0$$

- **Allowable Stress & Minimum Required Area:**
  $$\sigma_{\text{all}} = \frac{\sigma_{\max}}{S.F.} = \frac{36,000\text{ psi}}{1.5} = 24,000\text{ psi}$$
  $$A_{\min} = \frac{|F|}{\sigma_{\text{all}}}, \qquad A_{\text{required}} = A_{\min} + i$$

- **Euler Buckling (Compression Members):**
  $$P_{\text{cr}} = \frac{\pi^2 E I}{L^2}$$

- **Material Volume, Weight, and Cost:**
  $$V_{\text{steel}} = \left(\frac{A}{144}\right) \times L \ (\text{ft}^3), \qquad W_{\text{steel}} = V_{\text{steel}} \times 490\text{ lb/ft}^3, \qquad \text{Cost}_{\text{steel}} = \frac{\sum W_{\text{steel}}}{2,000} \times \$560$$
  $$V_{\text{concrete}} = \frac{63 \times 26 \times (8/12)}{27} = 40.44\text{ yd}^3, \qquad \text{Cost}_{\text{concrete}} = 40.44 \times \$50 = \$2,022.22$$

---

## Impact-Factored Live Loads (Cases 1–7)

| Wheel Position | Static Load (lb) | Impact Factor (+27%) | SAP2000 Global Z Load (lb) |
| :--- | :---: | :---: | :---: |
| **Front Wheel** | 8,000 | +2,160 | -10,160 |
| **Middle Wheel** | 32,000 | +8,640 | -40,640 |
| **Back Wheel** | 32,000 | +8,640 | -40,640 |

---

## SAP2000 Results & Member Optimization (`DSTL4`)

![DSTL4 Axial Force Diagram](images/dstl4_2d_forces.png)
*Figure: Combined `DSTL4` (Dead Load + All 7 Live Load Cases) 2D axial force values in SAP2000.*

| Member # (T1 / T2) | Role | Length (ft) | DSTL4 Force (lb) | State | $A_{\min}$ ($\text{in}^2$) | Margin $i$ ($\text{in}^2$) | Selected Section | $A_{\text{sel}}$ ($\text{in}^2$) | Wt / Member (lb) |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| 1 / 16 | Bottom Chord | 15.75 | +101,448.89 | Tension | 4.23 | 1.03 | **W8x18** | 5.26 | 281.9 |
| 2 / 17 | Bottom Chord | 15.75 | +235,486.98 | Tension | 9.81 | 1.89 | **W8x40** | 11.70 | 627.0 |
| 3 / 18 | Bottom Chord | 15.75 | +235,486.98 | Tension | 9.81 | 1.89 | **W8x40** | 11.70 | 627.0 |
| 4 / 19 | Bottom Chord | 15.75 | +101,448.89 | Tension | 4.23 | 1.03 | **W8x18** | 5.26 | 281.9 |
| 5 / 20 | Top Chord | 15.75 | -201,196.74 | Compression | 8.38 | 6.02 | **W10x49** | 14.40 | 771.8 |
| 6 / 21 | Top Chord | 15.75 | -268,290.75 | Compression | 11.18 | 6.42 | **W10x60** | 17.60 | 943.3 |
| 7 / 22 | Top Chord | 15.75 | -201,196.73 | Compression | 8.38 | 6.02 | **W10x49** | 14.40 | 771.8 |
| 8 / 23 | End Diagonal | 15.75 | -203,363.06 | Compression | 8.47 | 5.93 | **W10x49** | 14.40 | 771.8 |
| 9 / 24 | Inner Diagonal | 15.75 | -69,045.00 | Compression | 2.88 | 4.20 | **W8x24** | 7.08 | 379.4 |
| 10 / 25 | Inner Diagonal | 15.75 | +66,072.05 | Tension | 2.75 | 0.79 | **W10x12** | 3.54 | 189.7 |
| 11 / 26 | Outer Diagonal | 15.75 | +199,960.90 | Tension | 8.33 | 1.38 | **W10x33** | 9.71 | 520.4 |
| 12 / 27 | Outer Diagonal | 15.75 | +199,960.90 | Tension | 8.33 | 1.38 | **W10x33** | 9.71 | 520.4 |
| 13 / 28 | Inner Diagonal | 15.75 | +66,072.05 | Tension | 2.75 | 0.79 | **W10x12** | 3.54 | 189.7 |
| 14 / 29 | Inner Diagonal | 15.75 | -69,045.02 | Compression | 2.88 | 4.20 | **W8x24** | 7.08 | 379.4 |
| 15 / 30 | End Diagonal | 15.75 | -203,363.05 | Compression | 8.47 | 5.93 | **W10x49** | 14.40 | 771.8 |

> **Transverse 26-ft Cross-Members:** 4 top bracing struts (Frames 34–37) = `W8x24`; 2 end floor beams (Frames 38, 42) = `W16x26`; 3 interior floor beams (Frames 39–41) = `W21x44`.

---

## Material Cost Analysis

| Material Component | Baseline (All W10x68) | Optimized W-Beam Design | Savings |
| :--- | :---: | :---: | :---: |
| **Total Steel Volume ($\text{ft}^3$)** | 98.13 | 47.69 | -50.44 $\text{ft}^3$ |
| **Total Steel Weight (lb / tons)** | 48,081.36 lb (24.04 tons) | 23,369.47 lb (11.68 tons) | -12.36 tons (-51.4%) |
| **Steel Cost ($560/ton)** | $13,462.78 | $6,543.45 | -$6,919.33 |
| **Concrete Deck Volume ($\text{yd}^3$)** | 40.44 | 40.44 | 0.00 |
| **Concrete Cost ($50/$\text{yd}^3$)** | $2,022.22 | $2,022.22 | $0.00 |
| **Total Bridge Material Cost** | **$15,485.00** | **$8,565.68** | **-$6,919.33 (-44.7%)** |

---

## Physical Prototype Load Test

A scale-model four-bay Warren truss bridge was constructed using wooden craft sticks and metal bolt-and-nut pin joints, then tested under stacked cast-iron calibration weights in the MAE 101 laboratory.

![Physical Prototype Load Test](images/Truss_Bridge_Test.jpg)

- **Dry Prototype Weight:** `[Insert weight]`
- **Maximum Load Held:** `[Insert load]`
- **Failure Mode:** `[Insert observed failure mode]`

---

## Repository Structure

```text
warren-truss-bridge/
├── README.md
├── report/
│   └── MAE101_Warren_Truss_Bridge_Lab_Report.docx
├── sap2000/
│   ├── Truss Bridge.sdb
│   └── Truss Bridge.$2k
├── excel/
│   ├── truss analysis.xlsx
│   ├── case 1 to 8.xlsx
│   └── DSTL 1 frame length data.xlsx
└── images/
    ├── dstl4_2d_forces.png
    ├── baseline_safety_check.png
    └── Truss_Bridge_Test.jpg
```

---

## References

1. Ait Elmouden, Abdellah. *Application of SAP2000: Analysis of a Warren Truss Bridge*. LaGuardia Community College, MEC Department.
2. Ait Elmouden, Abdellah, and Gabriella Sampaio. *Analysis of Trusses using SAP2000: Introduction Manual*. LaGuardia Community College, MEC Department.
3. Beer, F. P., Johnston, E. R., and DeWolf, J. T. *Mechanics of Materials*, 3rd Edition. McGraw-Hill.