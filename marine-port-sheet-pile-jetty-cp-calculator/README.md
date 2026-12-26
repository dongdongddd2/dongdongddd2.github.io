# EN 12496 / BS 6349-1 / DNV-RP-B401 Port Steel Sheet-Pile Quay Wall, Combi-Wall & Tubular Jetty Aluminum Sacrificial Anode Sizing Calculator & Open Dataset

[![Live Port CP Calculator](https://img.shields.io/badge/Live_Calculator-Port_Sheet--Pile_%26_Jetty_CP-0284c7)](https://dongdongddd2.github.io/marine-port-sheet-pile-jetty-cp-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-port-sheet-pile-cp-calculator.hf.space/)
[![DNV Alloy Certificate](https://img.shields.io/badge/DNV_TAS0000505-HYAL_Alloy_Material_Only-0369a1)](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_Foundry_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

Zero-dependency, browser-native marine civil and port cathodic protection (CP) sizing instrument and open 33-SKU specification dataset for **U-type Larssen & Z-type AZ steel sheet-pile quay walls, tubular king-pile combi-walls, open-piled marine tubular jetties, Ro-Ro ferry berths, and mooring dolphins**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/marine-port-sheet-pile-jetty-cp-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-port-sheet-pile-cp-calculator.hf.space/>
- **Machine-Readable 33-SKU Port Dataset**: [`./port_jetty_aluminum_skus.json`](./port_jetty_aluminum_skus.json)
- **Foundry Engineering & Specifications**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>

---

## 1. DNV Type Approval Scope Notice (`TAS0000505`)

> **Mandatory Scope Statement**: DNV Type Approval Certificate **`TAS0000505`** (valid `2025-09-19` to `2030-09-18`, verifiable directly via DNV Approval Finder at <https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505>) covers the **CathPro HYAL Al-Zn-In sacrificial-anode alloy material only**. Finished-anode geometry, pan-recess mounting brackets, and port structural installation are assessed separately per **EN 12496**, **BS 6349-1-4**, **DNV-RP-B401 (2021)**, or **ISO 15589-2**.

---

## 2. Governing Port & Marine Piling Equations

### 2.1 Developed Steel Perimeter Factor ($k_{\text{dev}}$ vs. $\pi \cdot \text{OD}$)

Unlike flat bulkhead approximations, corrugated steel sheet piles and combi-walls expose `25%–85%` more wetted steel per linear meter of berth than their planar quay length $L_{\text{wall}}$:

$$P_{\text{eff}} = \begin{cases} L_{\text{wall}} \cdot k_{\text{dev}} & \text{(U-Section Larssen, Z-Section AZ, or King-Pile Combi-Wall)} \\[4pt] N_{\text{piles}} \cdot \pi \cdot \left(\dfrac{\text{OD}_{\text{pile}}}{1000}\right) & \text{(Open-Piled Tubular Steel Jetty / Berthing Dolphin)} \end{cases}$$

| Port Piling Profile Family | Typical Section Examples | Development Factor $k_{\text{dev}}$ ($\text{m}^2/\text{m}^2$) | Typical Bay / Pan Pitch $p_{\text{bay}}$ ($\text{m}$) | Clear Pan Recess Width $w_{\text{pan}}$ ($\text{mm}$) |
| :--- | :--- | :---: | :---: | :---: |
| **Shallow Z-Section Sheet Pile** | `AZ 13-770`, `AZ 18-700` | `1.26` | `1.40` (double-Z pan) | `360–410` |
| **Medium Z-Section Sheet Pile** | `AZ 26-700`, `AZ 36-700N` | `1.35` | `1.40` (double-Z pan) | `350–390` |
| **Deep-Water Heavy Z-Section** | `AZ 42-700N`, `AZ 46-700N`, `AZ 50` | `1.46` | `1.40` (double-Z pan) | `340–380` |
| **Standard U-Section Larssen** | `PU 18`, `PU 22`, `Larssen 603–605` | `1.38` | `1.20` (U-trough cycle) | `310–350` |
| **Deep U-Section Larssen** | `PU 28`, `PU 32`, `Larssen 606–607` | `1.52` | `1.20` (U-trough cycle) | `300–340` |
| **Tubular King-Pile + AZ Combi-Wall** | `Ø1219–Ø2000 King Piles + Double AZ Infill` | `1.68` (`1.55–1.85`) | `2.80–3.10` (module c/c) | `440–550` (infill pocket) |

### 2.2 Multi-Zone Vertical Elevation Profile (Chart Datum $\text{LAT} = 0.00\;\text{m}$)

1. **Zone 0 — Atmospheric & Upper Splash (`Coping` $z_{\text{cope}}$ to `HAT` $z_{\text{hat}}$)**:
   - $\Delta z_0 = z_{\text{cope}} - z_{\text{hat}}$, $A_0 = P_{\text{eff}} \cdot \Delta z_0$. Galvanic CP cannot polarize steel above `HAT` ($0\;\text{A}$ galvanic demand; protected by concrete cope cap, high-build marine coating, or sacrificial steel thickness allowance per BS 6349-1-4).
2. **Zone 1 — Upper Intertidal (`HAT` $z_{\text{hat}}$ to `MWL` $z_{\text{mwl}}$)**:
   - $\Delta z_1 = z_{\text{hat}} - z_{\text{mwl}}$, $A_1 = P_{\text{eff}} \cdot \Delta z_1$. Immersed during the upper half of the tidal cycle ($\eta_{\text{tidal}} \approx 0.50$):
     $$I_{c,1}(t) = A_1 \cdot i_{\text{water}} \cdot f_{c,1}(t) \cdot \eta_{\text{tidal}}$$
3. **Zone 2 — Lower Tidal & Fully Submerged Water Column (`MWL` $z_{\text{mwl}}$ through `LAT` $0.00\;\text{m}$ to `Dredged Mudline` $z_{\text{mud}}$)**:
   - $\Delta z_2 = z_{\text{mwl}} - z_{\text{mud}}$, $A_2 = P_{\text{eff}} \cdot \Delta z_2$. Receives $100\%$ continuous galvanic protection (covering the critical sub-LAT **Accelerated Low-Water Corrosion [ALWC]** microbial zone between `+0.5 m` and `-1.5 m LAT`):
     $$I_{c,2}(t) = A_2 \cdot i_{\text{water}} \cdot f_{c,2}(t)$$
4. **Zone 3 — Seabed Driven Mud / Embedded Soil (`Mudline` $z_{\text{mud}}$ to `Driven Pile Toe` $z_{\text{toe}}$)**:
   - $\Delta z_3 = z_{\text{mud}} - z_{\text{toe}}$, $A_3 = P_{\text{eff}} \cdot \Delta z_3$. Bare steel mud current density $i_{\text{mud}} = 15\text{–}25\;\text{mA/m}^2$ (`0.015–0.025 A/m²` per EN 12496 / DNV-RP-B401 Table A-2):
     $$I_{c,3}(t) = A_3 \cdot i_{\text{mud}} \cdot f_{c,3}(t)$$
5. **Landside Saturated Backfill Leakage Factor ($k_{\text{land}} = 1 + \alpha_{\text{land}}/100$)**:
   - Accounts for current drain into saturated fill behind sheet-pile interlocks and under the pile toe (`15%` typical for earth-retaining sheet-pile walls; `0%` for open-piled tubular jetties).

### 2.3 Dual Governing Verification: Faraday Charge (`kAh`) vs. Brackish End-of-Life Output (`I_a,f`)

- **Charge Conservation (`15`, `25`, `30`, or `50` Years)**:
  With seawater electrochemical efficiency $\varepsilon_{\text{water}} = 2,000\;\text{Ah/kg}$ and saline mud / silted basin efficiency $\varepsilon_{\text{mud}} = 1,500\;\text{Ah/kg}$ (EN 12496 / DNV-RP-B401), using each verified CathPro SKU's rated **Nominal Unit Capacity** $C_{\text{nom,kAh}}$ (specified at $2,000\;\text{Ah/kg}$):

  $$Q_{\text{eq,2000,kAh}} = Q_{\text{water,kAh}} \cdot \left(\frac{2000}{\varepsilon_{\text{water}}}\right) + Q_{\text{mud,kAh}} \cdot \left(\frac{2000}{\varepsilon_{\text{mud}}}\right)$$

  $$N_{\text{mass}} = \left\lceil \frac{Q_{\text{eq,2000,kAh}}}{u \cdot C_{\text{nom,kAh}}} \right\rceil$$

- **End-of-Life Modified Dwight & Pan-Recess Proximity Resistance (`R_a,f`)**:
  For slender stand-off / harbor pier anodes ($u = 0.90$, depleted length $L_f = 0.90\,L_i$ and depleted equivalent radius $r_f$):

  $$R_{a,f} = k_{\text{prox}} \cdot \frac{\rho}{2 \pi L_f} \left( \ln\!\left(\frac{4 L_f}{r_f}\right) - 1 \right)$$

  where $k_{\text{prox}} = 1.00$ for open stand-off traps ($\ge 300\;\text{mm}$ clearance between tubular jetty piles) and $k_{\text{prox}} = 1.30$ for close stand-off brackets ($150\text{–}250\;\text{mm}$ clearance recessed inside U/Z sheet-pile pans per DNV-RP-B401 Table A-7 Note 2). For direct flush-mounted anodes ($u = 0.85$), McCoy's equation $R_{a,f} = 0.315\,\rho / \sqrt{A_f}$ applies.

  $$I_{a,f} = \frac{\Delta E}{R_{a,f}} \quad (\Delta E = 0.25\;\text{V vs Ag/AgCl}), \qquad N_{\text{current},f} = \left\lceil \frac{I_{cf,\text{tot}}}{I_{a,f}} \right\rceil, \qquad \mathbf{N_{\text{final}} = \max\!\big(N_{\text{mass}},\; N_{\text{current},f}\big)}$$

---

## 3. Why Brackish River-Mouth Estuary Ports (`0.8–2.0 Ω·m`) Require Dual Verification

Consider **Preset 2 — 220 m Larssen U-Pile Brackish Estuary Berth** ($k_{\text{dev}} = 1.38 \implies P_{\text{eff}} = 303.60\;\text{m}^2/\text{m}$, pan pitch $1.20\;\text{m} \Rightarrow 183\;\text{pans}$, clear pan width $340\;\text{mm}$, `HAT +3.2 m`, `MWL +1.6 m`, `Mudline -11.5 m`, `Driven Toe -19.0 m LAT`, Category III high-build marine epoxy to mudline + abraded driven toe, `25-year` life, brackish estuary water $\rho = 1.10\;\Omega\cdot\text{m}$, $i_{cm} = 70\;\text{mA/m}^2$, $i_{cf} = 95\;\text{mA/m}^2$, $i_{\text{mud}} = 20\;\text{mA/m}^2$, `15%` landside backfill allowance):
- Total active steel area across Zones 1–3 = **$6,739.92\;\text{m}^2$** (`485.76 m²` upper intertidal + `3,977.16 m²` lower tidal/submerged + `2,277.00 m²` driven seabed mud).
- Including `15%` landside backfill current drain:
  - Mean current demand $I_{cm,\text{tot}} = \mathbf{76.24\;\text{A}} \implies Q_{\text{tot}} = \mathbf{16,696.17\;\text{kAh}}$ ($Q_{\text{eq,2000}} = 17,938.67\;\text{kAh}$ with `1,500 Ah/kg` mud-charge derating).
  - End-of-life polarized current demand $I_{cf,\text{tot}} = \mathbf{175.08\;\text{A}}$.
- **Trap of Mass-Only Sizing**: Selecting heavy `CP-AE-112` ($1200 \times (200+280) \times 150\;\text{mm}$, $120.0\;\text{kg}$ unit gross, $224.0\;\text{kAh}$, recessed pan $1.30\times$ proximity) requires only $N_{\text{mass}} = 89\;\text{pcs}$ by Faraday capacity—**but** in $\rho = 1.10\;\Omega\cdot\text{m}$ brackish water, each depleted anode has $R_{a,f} = 0.7035\;\Omega$ ($I_{a,f} = 0.355\;\text{A}$), delivering only $89 \times 0.355 = 31.6\;\text{A}$ at Year 25 (`82%` short of polarization!). Satisfying $175.08\;\text{A}$ requires $N_{\text{current},f} = \mathbf{493\;\text{pcs}}$ (**$59,160.0\;\text{kg}$** total shipment gross, `40` crates).
- **Slender Pan-Recess Optimization**: Switching to slender `CP-AS-52` ($1250 \times (115+135) \times 130\;\text{mm}$, $55.0\;\text{kg}$ unit gross, $104.0\;\text{kAh}$) lowers anode resistance per kilogram of gross mass ($R_{a,f} = 0.7719\;\Omega$, $I_{a,f} = 0.324\;\text{A}$, $N_{\text{final}} = \mathbf{541\;\text{pcs}} = \mathbf{29,755.0\;\text{kg}}$ total shipment gross, `20` crates)—saving **$29,405.0\;\text{kg}$ (`29.41 metric tons`, `-49.7%`)** of shipment gross weight while fitting cleanly inside the `340 mm` Larssen U-pile pan trough!

---

## 4. Public Weight, Packaging & Direct Foundry Desk

- **Weight & Crate Basis**: All public specifications report finished **Unit Assembly Gross Weight (`kg`)**, **Nominal Unit Capacity (`kAh`)**, **Dimensions (`mm`)**, and **Total Shipment Gross Weight (`kg`)** packed in Fumigation-free plywood fumigation-free export plywood crates ($\le 1,500\;\text{kg}$ gross per crate).
- **Direct Foundry WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **CathPro Aluminum Anode Foundry**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>
- **Full Aluminum Anode Specifications**: <https://www.cathprocp.com/aluminum-anode-specifications.html>
- **Marine & Offshore Cathodic Protection**: <https://www.cathprocp.com/applications/marine-offshore-cathodic-protection.html>
- **Permanent Seawater Ag/AgCl Reference Electrode (`CP-REF-AGAGCL-SW`, Supplier)**: <https://www.cathprocp.com/models/permanent-ag-agcl-seawater-reference-electrode.html>
