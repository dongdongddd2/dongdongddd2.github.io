# OEM Water Heater, Solar Thermal Storage & Industrial Hot-Water Vessel Sacrificial Anode Rod Engineering Selector

[![Live Engineering Selector](https://img.shields.io/badge/Live_Selector-OEM_Water_Heater_Anode_Rods-0369a1)](https://dongdongddd2.github.io/water-heater-magnesium-anode-rod-selector/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-water-heater-anode-rod-oem.static.hf.space/index.html)
[![Open Dataset](https://img.shields.io/badge/Open_Dataset-11_OEM_Rod_SKUs_JSON-0284c7)](./oem_water_heater_rod_specs.json)
[![Direct OEM Foundry](https://img.shields.io/badge/WhatsApp_OEM_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

Zero-dependency, browser-native **Water Heater, Solar Thermal Storage & Commercial Hot-Water Calorifier Sacrificial Anode Rod Engineering Selector & OEM Bulk Lot Calculator** comparing **Extruded AZ31B (`-1.55 V` vs CSE)**, **High-Potential M1C (`-1.72 V` vs CSE)**, and **Cast AZ63B (`-1.52 V` vs CSE)** magnesium anode rods against Aluminum/Al-Zn-Sn and Pure Zinc across potable water chemistries (`45 to 85 deg C`).

- **Live Web Selector (GitHub Pages)**: <https://dongdongddd2.github.io/water-heater-magnesium-anode-rod-selector/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-water-heater-anode-rod-oem.static.hf.space/index.html>
- **Machine-Readable 11-SKU OEM Rod Dataset**: [`./oem_water_heater_rod_specs.json`](./oem_water_heater_rod_specs.json)
- **LLM Technical Summary**: [`./llms.txt`](./llms.txt)
- **Official OEM Water-Heater Anode Rods Hub**: <https://www.cathprocp.com/magnesium-water-heater-anode-rods.html>
- **Extruded AZ31B `3/4-14 NPT` Model Spec**: <https://www.cathprocp.com/models/az31b-npt-extruded-water-heater-magnesium-rod.html>
- **CathPro Magnesium Extrusion & Casting Foundry**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>

---

## 1. Potable Hot-Water Electrochemistry: Why Alloy & Water Softening Govern Tank Life

| Anode Alloy System | Potential vs $\text{Cu/CuSO}_4$ (CSE) | Driving $\Delta E$ vs Steel ($-0.85\;\text{V}$) | Potable Hot-Water Behavior ($45\text{–}85\;^\circ\text{C}$) |
| :--- | :---: | :---: | :--- |
| **Extruded AZ31B (`ASTM B843` / `EN 12438`)** | $-1.55\;\text{V}$ | **$0.70\;\text{V}$** | **Global OEM Standard (`150–1,500 uS/cm`)**. Fine wrought grain dissolves evenly into benign $\text{Mg}^{2+}$ hardness ions with zero gelatinous floc sludge. |
| **High-Potential M1C (`ASTM B843 M1C` Mg-Mn)** | $-1.72\;\text{V}$ | **$0.87\;\text{V}$** | **Low-Conductivity / Soft Water (`< 150 uS/cm`, $\rho_w > 6,600\;\Omega\cdot\text{cm}$)**. Extra $+170\text{ to }+200\;\text{mV}$ throw polarizes recessed flue seams and tank knuckles. |
| **Cast AZ63B / H1C (`ASTM B843` / `EN 12438`)** | $-1.52\;\text{V}$ | **$0.67\;\text{V}$** | **Heavy Commercial Boilers (`500–5,000 L`)**. Thick permanent-mold sections ($\varnothing 26\text{ to }60+\;\text{mm}$, `G1"`/`G1-1/4"` or flanged mounts) for multi-year industrial vessel turnarounds. |
| **Aluminum / Al-Zn-Sn (Reference Comparison)** | $-1.08\;\text{V}$ | $0.23\;\text{V}$ | Lower $\text{H}_2$ evolution in anaerobic SRB well water, **but** risks oxide passivation in low-chloride potable water, drops voluminous $\text{Al(OH)}_3$ jelly sediment onto heating elements, and leaches $\text{Al}^{3+}$. |
| **Pure Zinc (`ASTM B418` Warning $> 60\;^\circ\text{C}$)** | Reverses $> -0.55\;\text{V}$ | **Polarity Reversal** | **Prohibited in hot bicarbonate potable tanks $> 60\;^\circ\text{C}$ ($140\;^\circ\text{F}$)**: semiconducting $\text{ZnO/ZnCO}_3$ film shifts zinc noble to carbon steel, turning zinc **cathodic** and pitting the steel vessel wall. |

---

## 2. Governing Tank Resistance, Temperature Conductivity & Faraday Life Equations

1. **Water Resistivity & Hot Operating Temperature Correction ($45\text{–}85\;^\circ\text{C}$)**:
   $$\rho_{w,25} = \frac{1,000,000}{\sigma_{25\;(\mu\text{S/cm})}} \quad (\Omega\cdot\text{cm}), \qquad \rho_w(T) = \frac{\rho_{w,25}}{1 + 0.020\,(T - 25)} \quad (\Omega\cdot\text{cm})$$

2. **Internal Glass-Lined Tank Area & Enamel Holiday Exposure ($f_h = 1\text{–}3\%$)**:
   $$A_{\text{tank}} = \pi D_t H_t + \frac{\pi}{2} D_t^2 + A_{\text{coil}} \quad (\text{m}^2), \qquad A_{\text{bare}} = A_{\text{tank}} \cdot f_h \quad (\text{m}^2)$$

3. **Bounded Vertical Cylinder Dwight Resistance Inside Tank Diameter $D_t$**:
   $$R_{\text{dwight}} = \frac{\rho_w(T)}{200\,\pi\,L_a} \left[ \ln\!\left(\frac{4\,\min(2 L_a,\, D_t)}{d_a}\right) - 1 \right] \quad (\Omega)$$

4. **Galvanic Driving Current & Expected Faraday Service Life**:
   $$I_{\text{rod}} = \frac{|E_c - E_a|}{R_{\text{dwight}} + R_{\text{holiday}} + R_{\text{limit}}} \quad (\text{A}), \qquad t_{\text{life}} = \frac{u \cdot Q_{\text{unit,Ah}}}{I_{\text{rod}} \cdot 8760} \quad (\text{years})$$

---

## 3. Verified CathPro OEM Water-Heater Magnesium Rod Catalog (`cathpro_public_skus.json`)

| CathPro SKU | Product Family | Reference Dimensions & Mounting Interface | Ref. Unit Gross (`kg`) | Ref. Capacity (`kAh`) |
| :--- | :--- | :--- | :---: | :---: |
| **`AZ31B-NPT-ROD`** | Extruded AZ31B `3/4-14 NPT` Rod | $\varnothing 19.05 / 21.3 \times 1118\;\text{mm}$ ($44\;\text{in}$), `3/4-14 NPT` hex plug | $1.15$ | $1.04$ |
| **`WH-NA-S075S`** | Straight North American Rod | $\varnothing 0.750\;\text{in}$ ($19.1\;\text{mm}$) $\times 44\;\text{in}$, `3/4-14 NPT`, `304SS` core ($\ge 250\;\text{kgf}$) | $1.15$ | $1.04$ |
| **`WH-NA-S084S`** | Heavy Straight North American Rod | $\varnothing 0.840\;\text{in}$ ($21.3\;\text{mm}$) $\times 9, 16, 32, 44\;\text{in}$, `3/4-14 NPT` | $1.15$ | $1.04$ |
| **`WH-NA-S090S`** | Extra-Life Straight OEM Rod | $\varnothing 0.900\;\text{in}$ ($22.9\;\text{mm}$) $\times$ OEM length, `3/4-14 NPT` | $1.15$ | $1.04$ |
| **`WH-NA-F084F`** | Flexible Segmented Chain Rod | $\varnothing 0.840\;\text{in}$ ($21.3\;\text{mm}$) $\times 44 / 48\;\text{in}$ articulated links, `3/4-14 NPT` | $1.15$ | $1.04$ |
| **`WH-NA-CUSTOMC`** | Custom OEM Combination Rod | $\varnothing 0.500\text{–}1.050\;\text{in}$ ($12.7\text{–}26.7\;\text{mm}$) per OEM drawing, NPT/outlet nipple | $1.15$ | $1.04$ |
| **`WH-EU-MM`** | European Metric-Stud Rod | $\varnothing 18 / 21.3 / 26 / 33\;\text{mm}$, `M6` or `M8` exposed stud (`DIN 4753`) | $1.15$ | $1.04$ |
| **`WH-EU-GP`** | ISO 228-1 Parallel BSPP Plug Rod | $\varnothing 21.3 / 26 / 33\;\text{mm}$, `G3/4"`, `G1"`, or `G1-1/4"` plug | $1.15$ | $1.04$ |
| **`WH-EU-RT`** | ISO 7-1 Tapered BSPT / Metric Plug | Custom OEM diameter & length, `R3/4"` / `M24x2` / `M27x2` sealing plug | $1.15$ | $1.04$ |
| **`WH-EU-FF`** | European Flexible Chain Rod | $\varnothing 22 / 33\;\text{mm}$ articulated segments, `M8` stud or BSPP plug | $1.15$ | $1.04$ |
| **`WH-EU-XL`** | Commercial Vessel Long Extruded Rod | $\varnothing 21.3 / 26.7 / 33.0\;\text{mm}$ up to $1500\;\text{mm}$, socket/stud/extended core | $1.15$ | $1.04$ |

---

## 4. Public Weight Basis & US Destination Trade Compliance

1. **Gross Weight Basis**: All specifications, interactive calculations, and CSV OEM schedules report finished **Unit Assembly Gross Weight (`kg`)** and **Total Lot Gross Weight (`kg`)** only, packed in master cartons on **Fumigation-free plywood** fumigation-free export pallets/crates ($\le 1,500\;\text{kg}$ max gross per crate).
2. **United States Destination Compliance**: Magnesium anodes exported to the United States are supplied strictly on **`FOB Qingdao`** or **`EXW Jiaozuo`** terms (US AD/CVD import duties are for the importer's account). Non-US international destinations support `EXW Jiaozuo`, `FOB Qingdao`, `CFR`, and `CIF`.

---

## 5. Direct OEM Foundry Quotation Desk

- **Direct Factory WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **OEM Engineering Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **OEM Water-Heater Anode Rods**: <https://www.cathprocp.com/magnesium-water-heater-anode-rods.html>
- **Extruded AZ31B `3/4-14 NPT` Rod**: <https://www.cathprocp.com/models/az31b-npt-extruded-water-heater-magnesium-rod.html>
- **Magnesium Anode Foundry China**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>
