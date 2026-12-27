# Underground Fuel & LPG Bullet Storage Tank (UST / STI-P3 / AMPP SP0285) Magnesium Anode Calculator

Zero-dependency browser engineering calculator for sizing prepackaged **ASTM B843 M1C High-Potential (`-1.72 V` vs CSE)** and **AZ63B Standard-Potential (`-1.52 V` vs CSE)** magnesium sacrificial anodes on buried fuel underground storage tanks (USTs) and mounded LPG storage bullets per **STI-P3**, **AMPP SP0285**, and **ISO 15589-1**.

- **Direct Foundry Magnesium Portal**: <https://www.cathprocp.com/prepackaged-magnesium-anodes.html>
- **Full Product Catalog**: <https://www.cathprocp.com/products.html>
- **Magnesium Anode Specifications**: <https://www.cathprocp.com/magnesium-anode-specifications.html>
- **Storage Tank CP Applications**: <https://www.cathprocp.com/applications/storage-tank-cathodic-protection.html>

---

## 1. Engineering Methodology

### 1.1 Dished-Head Cylindrical Surface Area

Given tank outer diameter $D$ ($\text{m}$) and cylindrical tangent-to-tangent length $L_{\text{tan}}$ ($\text{m}$):

$$A_{\text{tank}} = \pi \cdot D \cdot L_{\text{tan}} + A_{\text{2 heads}}$$

- **ASME 2:1 Semi-Ellipsoidal Heads (LPG Bullets)**: $A_{\text{2 heads}} = 2.168 \cdot D^2$
- **Hemispherical Heads (High-Pressure Bullets)**: $A_{\text{2 heads}} = \pi \cdot D^2$
- **ASME F&D Torispherical Heads (STI-P3 USTs)**: $A_{\text{2 heads}} = 2.00 \cdot D^2$
- **Flat End-Cap Cylinders**: $A_{\text{2 heads}} = \frac{\pi}{2} \cdot D^2$

### 1.2 Coating Efficiency & Dielectric Isolation Verification

End-of-life current demand per tank accounts for coating breakdown factor $f_c = 1 - \eta_{\text{coat}}$ and riser dielectric isolation status:

$$I_{\text{tank}} = A_{\text{tank}} \cdot f_c \cdot i_{\text{bare}} + I_{\text{isolation\_drain}}$$

Unisolated risers, pump conduits, or metallic bonds to station grounding grids drain sacrificial current away from the tank shell and must be resolved via dielectric bushings or monolithic insulating joints per **STI-P3** and **AMPP SP0285**.

### 1.3 Prepackaged 75/20/5 Magnesium Anode Sizing (`HP-17D3`, `HP-20D2`, `HP-32D3`, `HP-32D5`, `HP-48D5`, `AZ63B-17D3`, `AZ63B-32D5`)

Each prepackaged anode ships in a cotton bag filled with **75% gypsum + 20% bentonite + 5% sodium sulfate** ($\rho_{\text{bf}} = 50\;\Omega\cdot\text{cm}$) with a $3.0\;\text{m}$ `#12 AWG` copper lead. Resistance-limited output is evaluated via H.B. Dwight and E.D. Sunde parallel crowding equations, governing bilateral anode count $N_{\text{per\_tank}} = \max(2, N_{\text{charge}}, N_{\text{current}})$ rounded to an even pair for symmetric flank distribution.

---

## 2. Supply Role, Gross Weight Basis & US Trade Rules

- **Manufacturer (Direct Foundry)**: CathPro (Jiaozuo Huayu Magnesium Co., Ltd.) manufactures cast/prepackaged magnesium, aluminum, and zinc sacrificial anodes plus extruded zinc ribbon. All MTO tables report **Unit Assembly Gross Weight (`kg`)** and **Total Shipment Gross Weight (`kg`)** in **fumigation-free plywood crates (`<= 1,500 kg` gross/crate)**.
- **Supplier (Documented Project Package)**: Non-hazardous standard-location CP test stations (calibrated shunt terminals, no explosion-proof certification, no wireless telemetry), dry-shipped permanent $\text{Cu/CuSO}_4$ reference electrodes (shipped empty without electrolyte; prepared on site), and polarization coupons are supplied as documented project packages.
- **United States Destination Compliance**: US shipments of magnesium anodes are supplied strictly on **`FOB Qingdao`** or **`EXW Jiaozuo`** terms (US import AD/CVD duties for importer's account). Non-US international destinations support `EXW Jiaozuo`, `FOB Qingdao`, `CFR`, and `CIF`.

---

## 3. Direct Foundry Engineering & Quotation Desk

- **WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **Official Site**: <https://www.cathprocp.com/prepackaged-magnesium-anodes.html>
