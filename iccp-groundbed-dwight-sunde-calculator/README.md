# EN 12496 / ISO 15589-1 Impressed Current (ICCP) Shallow, Horizontal & Deep-Well Groundbed Resistance, Wenner-Barnes Soil Resistivity & Transformer-Rectifier Sizing Calculator

[![Live Engineering Calculator](https://img.shields.io/badge/Live_Calculator-ICCP_Groundbed_Dwight--Sunde-0284c7)](https://dongdongddd2.github.io/iccp-groundbed-dwight-sunde-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-iccp-groundbed-calculator.hf.space/)
[![Open JSON Dataset](https://img.shields.io/badge/Dataset-MMO_%26_HSCI_Specs_.JSON-1e293b)](./iccp_mmo_hsci_specs.json)
[![Direct Package RFQ](https://img.shields.io/badge/WhatsApp_ICCP_Package_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20quote%20our%20ICCP%20groundbed%20material%20package.)

Zero-dependency, browser-native cathodic protection (CP) groundbed engineering solver and open specification dataset for **shallow vertical distributed anode banks, shallow horizontal continuous coke trenches, and `15–120 m` deep-well vertical anode boreholes**, integrating **ASTM G57 Wenner 4-pin & Barnes 3-layer soil resistivity inversion**, **H.B. Dwight (1936) & E.D. Sunde (1949) mutual interference resistance**, **coke breeze tonnage**, **IEC 60228 DC loop cable drop**, and **Transformer-Rectifier (`V` / `A`) sizing**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/iccp-groundbed-dwight-sunde-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-iccp-groundbed-calculator.hf.space/>
- **Open Machine-Readable Dataset**: [`./iccp_mmo_hsci_specs.json`](./iccp_mmo_hsci_specs.json)
- **MMO Tubular Titanium Anodes**: <https://www.cathprocp.com/mmo-tubular-titanium-anodes.html>
- **High-Silicon Cast Iron (HSCI) Anodes**: <https://www.cathprocp.com/high-silicon-cast-iron-anodes.html>
- **Cathodic Protection Transformer-Rectifiers**: <https://www.cathprocp.com/cathodic-protection-rectifiers.html>
- **CP Cables (`PVDF/HMWPE`, `XLPE/PVC`)**: <https://www.cathprocp.com/cp-cables-splice-welding-materials.html>
- **Anode Distribution & Shunt Junction Boxes**: <https://www.cathprocp.com/junction-bonding-boxes.html>

---

## 1. Governing Engineering Physics & Closed-Form Equations

### 1.1 ASTM G57 Wenner 4-Pin & Barnes Subsurface Layer Resistivity

For four equally spaced electrodes driven in line at pin spacing $a_n$ ($\text{m}$) with measured four-terminal resistance $R_n = \Delta V / I$ ($\Omega$):

$$\rho_{\text{app}}(a_n) = 2 \pi a_n R_n \quad (\Omega\cdot\text{m}) \qquad \big[1\;\Omega\cdot\text{m} = 100\;\Omega\cdot\text{cm}\big]$$

Because $\rho_{\text{app}}(a_n)$ averages all soil from grade down to depth $a_n$, **Barnes Layer Analysis (H.E. Barnes, 1952)** isolates individual stratum resistance $R_{L,n}$ across layer thickness $\Delta a_n = a_n - a_{n-1}$ by subtracting parallel hemisphere conductances:

$$\frac{1}{R_{L,n}} = \frac{1}{R_n} - \frac{1}{R_{n-1}}, \qquad \rho_{L,n} = 2 \pi (a_n - a_{n-1}) R_{L,n} \quad (\Omega\cdot\text{m})$$

- **Shallow Groundbeds (`1.5–4.0 m` depth)**: Governed by $\rho_{L,1}$ and $\rho_{L,2}$. Favorable when surface loam/clay is moist and conductive while deeper strata hit dry rock.
- **Deep-Well Anode Beds (`15–120 m` depth, NACE SP0572)**: Governed by deep stratum $\rho_{L,3}$. Essential in congested plant yards, arid/frozen upper soils overlying deep conductive water tables, or where minimal right-of-way (ROW) footprint and wide remote-earth current spread are required.

### 1.2 Three Groundbed Resistance Geometries (Internal Coke + Dwight + Sunde Crowding)

Every carbonaceous coke-backfilled groundbed comprises two series resistance zones:
1. **Internal Anode-to-Coke Radial Conduction ($R_{\text{int},1}$)** across compacted/pumped coke breeze ($\rho_{\text{coke}} \approx 0.15\text{–}0.35\;\Omega\cdot\text{m}$) from anode diameter $d_a$ (length $L_a$) to coke column diameter $D_c$:
   $$R_{\text{int},1} = \frac{\rho_{\text{coke}}}{2 \pi L_a} \ln\!\left(\frac{D_c}{d_a}\right)$$
2. **External Coke-Column-to-Remote-Earth Resistance**:
   - **Shallow Vertical Distributed Bank ($N$ columns of diameter $D_c$, length $L_c$, center spacing $S$)**:
     $$R_{v,1} = \frac{\rho_{\text{soil}}}{2 \pi L_c} \left[ \ln\!\left(\frac{8 L_c}{D_c}\right) - 1 \right], \qquad R_{\text{bed,vert}} = \frac{R_{\text{int},1} + R_{v,1}}{N} + \underbrace{\frac{\rho_{\text{soil}}}{\pi S N} \ln(0.656 \, N)}_{\text{Sunde Mutual Interference } (N \ge 2)}$$
   - **Shallow Horizontal Continuous Coke Trench (cross-section $W_t \times H_t$, length $L_t$, centerline depth $h$, perimeter-equivalent diameter $D_{\text{eq}} = \frac{2(W_t + H_t)}{\pi}$)**:
     $$R_{\text{bed,horiz}} = \frac{R_{\text{int},1}}{N} + \frac{\rho_{\text{soil}}}{2 \pi L_t} \left[ \ln\!\left(\frac{4 L_t}{D_{\text{eq}}}\right) - 1 + \ln\!\left(\frac{L_t + \sqrt{L_t^2 + 4h^2}}{2h}\right) + \frac{2h - \sqrt{L_t^2 + 4h^2}}{L_t} \right]$$
   - **Deep-Well Vertical Borehole (borehole diameter $D_w$, total depth $H_{\text{well}}$, top inactive gravel seal $H_{\text{inact}}$, active fluid petroleum coke length $L_{\text{act}} = H_{\text{well}} - H_{\text{inact}}$)**:
     $$R_{\text{bed,deep}} = \frac{R_{\text{int},1}}{N} + \frac{\rho_{\text{soil}}}{2 \pi L_{\text{act}}} \left[ \ln\!\left(\frac{4 L_{\text{act}}}{D_w}\right) - 1 + \Phi_{\text{depth}}(L_{\text{act}}, H_{\text{inact}}) \right]$$
     where $\Phi_{\text{depth}}(L, t) = \frac{(L+t)\ln(2L+2t) - (L+2t)\ln(L+2t) + t\ln(2t)}{L}$ captures exact submerged half-space image attenuation ($\Phi_{\text{depth}}(L,0) = \ln 2$, recovering Dwight's surface rod equation identically at $t=0$).

### 1.3 Coke Breeze Mass, IEC 60228 DC Cable Drop & Transformer-Rectifier Rating

- **Coke Breeze Backfill Mass & 25 kg Export Bags**:
  $$M_{\text{coke}} = \max\!\big(0,\; V_{\text{coke,active}} - V_{\text{displaced}}\big) \cdot \rho_{\text{bulk}} \quad (\rho_{\text{bulk}} \approx 1,100\;\text{kg/m}^3), \qquad N_{\text{bags}} = \left\lceil \frac{1.05 \, M_{\text{coke}}}{25} \right\rceil$$
- **DC Loop Voltage & Standardized Transformer-Rectifier Rating (`25%` Engineering Margin)**:
  $$V_{\text{req}} = I_{\text{tot}} \cdot \big(R_{\text{bed}} + R_{\text{cable}} + R_{\text{pipe}}\big) + E_{\text{back}} \quad (E_{\text{back}} = 2.0\;\text{V}), \qquad V_{\text{TR}} \ge 1.25 \, V_{\text{req}}, \quad I_{\text{TR}} \ge 1.25 \, I_{\text{tot}}$$

---

## 2. MMO Titanium Tubular vs ASTM A518 Grade 3 HSCI Reference Matrix

All public CathPro SKU tables report finished **Unit Gross Weight (`kg`)** and **Supply Role**:

| CathPro SKU | Anode Class & Standard | Nominal Dimensions | Active Area ($\text{m}^2$) | Max Coke Rating ($\text{A}$) | Unit Gross ($\text{kg}$) | Supply Role |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **`CP-MMO-T1610`** | MMO/Ti Tubular (`ASTM B338`) | $\varnothing 16 \times 1000\;\text{mm}$ | $0.0503$ | $5.03$ | $3.5$ | Supplier (Project Package) |
| **`CP-MMO-T1910`** | MMO/Ti Tubular (`ASTM B338`) | $\varnothing 19 \times 1000\;\text{mm}$ | $0.0597$ | $5.97$ | $3.5$ | Supplier (Project Package) |
| **`CP-MMO-T2510`** | MMO/Ti Tubular (`ASTM B338` EPC Std) | $\varnothing 25 \times 1000\;\text{mm}$ | $0.0785$ | $7.85$ | $3.5$ | Supplier (Project Package) |
| **`CP-MMO-T3210`** | MMO/Ti Tubular (`ASTM B338` EPC Std) | $\varnothing 32 \times 1000\;\text{mm}$ | $0.1005$ | $10.05$ | $3.5$ | Supplier (Project Package) |
| **`CP-MMO-C1515`** | Pre-Packaged MMO Coke Canister | $\varnothing 150 \times 1500\;\text{mm}$ | $0.0785$ (tube) | $7.85$ | $34.0$ | Supplier (Project Package) |
| **`CP-MMO-C2015`** | Pre-Packaged MMO Coke Canister | $\varnothing 200 \times 1500\;\text{mm}$ | $0.1005$ (tube) | $10.05$ | $58.0$ | Supplier (Project Package) |
| **`CP-HSCI-T5715`** | Cr-Bearing HSCI (`ASTM A518 Gr.3`) | $\varnothing 57 \times 1500\;\text{mm}$ | $0.2686$ | $5.37$ | $29.5$ | Supplier (Project Package) |
| **`CP-HSCI-T7021`** | Cr-Bearing HSCI (`ASTM A518 Gr.3`) | $\varnothing 67 \times 2135\;\text{mm}$ | $0.4494$ | $8.99$ | $49.3$ | Supplier (Project Package) |

---

## 3. Supply Scope & Compliance Boundaries

1. **Supply Role**: CathPro (`Jiaozuo Huayu Magnesium Co., Ltd.`, Est. 2001) supplies documented ICCP groundbed packages (MMO coated titanium tubular/canister anodes, ASTM A518 Grade 3 HSCI anodes, calcined/metallurgical coke breeze in `25 kg` export bags, `PVDF/HMWPE` & `XLPE/PVC` cables, junction boxes, permanent reference cells, and transformer-rectifiers) as **Supplier (Documented Project Package)** alongside its in-house sacrificial anode foundry.
2. **Anode Distribution & Shunt Junction Boxes (`CP-JB-SHUNT-316L`)**: Custom-fabricated strictly to buyer-approved circuit drawings with weatherproof IP66 SS316L or GRP enclosures, electrolytic copper busbars, calibrated `0.01 Ω` individual anode shunts, and standard weatherproof cable glands.
3. **Permanent Reference Electrodes (`CP-REF-CSE-PERM`)**: Shipped internationally as **dry-shipped sealed cavity assemblies** for on-site hydration in compliance with international air/sea freight safety rules.
4. **Export Packaging**: Fumigation-free plywood fumigation-free enclosed plywood crates and palletized `25 kg` coke breeze bags ($\le 1,500\;\text{kg}$ maximum gross weight per crate).

---

## 4. Direct ICCP Package Engineering & Quotation Desk

- **Direct Engineering WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20quote%20our%20ICCP%20groundbed%20material%20package.)
- **Project RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **CathPro Portal**: <https://www.cathprocp.com>
