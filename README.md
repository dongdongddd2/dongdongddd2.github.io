# Open Cathodic Protection Engineering Portal: Alloy Selection Matrix & Faraday Anode Sizing Workbench

**Live Interactive Engineering Workbench:** [https://dongdongddd2.github.io/](https://dongdongddd2.github.io/)

An open, standards-referenced corrosion engineering portal and open-data repository for comparing **Aluminum (`HYAL Al-Zn-In`) vs. Magnesium (`ASTM B843 M1C / AZ63B`) vs. Zinc (`ASTM B418 Type I / Type II & Diamond Ribbon`) vs. `IrO2-Ta2O5` MMO Titanium ICCP**, computing Faraday anode mass and consumption rates, and preparing a **preliminary bill of materials (BOM)** across offshore, marine, pipeline, storage tank, and AC-mitigation applications.

---

## 1. International Standards & Alloy Selection Cross-Walk

| Alloy / CP System | Governing International Standards | Screening Potential (Seawater / Soil Scale) | Design Capacity (`Ah/kg`) | Density (`kg/m³`) | Valid Service Electrolyte & Temperature Window | Critical Engineering Mismatch Hazards |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HYAL Al-Zn-In Aluminum** (`Manufacturer · In-House Foundry`) | `DNV-RP-B401`, `ISO 15589-2`, `EN 12496`, `ISO 9351` *(HYAL alloy material certified under `DNV TAS0000505`)* | `-1.05 to -1.10 V` (seawater reference scale) (`-1.10 to -1.15 V` vs `CSE`) | `2,000` (seawater `<=30°C`) / `1,500` (seabed mud `<=30°C`) | `2,750` | Seawater, seabed mud, ship hulls & ballast tanks (`15-500 ohm·cm`, derate `>30°C`) | Passivates (`Al2O3` film) in onshore buried soil or chloride-poor freshwater; prohibited in potable water tanks. |
| **ASTM B843 M1C High-Potential Mg** (`Manufacturer · In-House Foundry`) | `ASTM B843 M1C`, `ASTM G97`, `ISO 15589-1`, `NACE SP0169` | Request the M1C test report with measurement conditions | `1,100` (at 50% efficiency in 75/20/5 backfill) | `1,740` | Medium-to-high resistivity buried soil (`1,500-10,000 ohm·cm`), freshwater vessels | Hydrogen embrittlement, coating disbondment & rapid depletion in open seawater; incendive impact sparking hazard in hydrocarbon tanker ballast tanks. |
| **ASTM B843 AZ63B (H1C) Standard Mg** (`Manufacturer · In-House Foundry`) | `ASTM B843 AZ63B`, `ASTM G97`, `EN 12438`, `ISO 15589-1` | Request the AZ63B test report with measurement conditions | `1,100` | `1,770` | Low-to-medium resistivity soil (`600-3,000 ohm·cm`) & freshwater structures | Over-protection in open seawater; prohibited in oil/chemical tanker cargo-adjacent ballast tanks. |
| **ASTM B418 Cast Marine Zinc (Type I & Type II)** (`Manufacturer · In-House Foundry`) | `ASTM B418`, `MIL-DTL-18001L`, `DNV-RP-B401`, `EN 12496`, `ISO 9351`, `IMPA 67` | `-1.00 to -1.05 V` (seawater reference scale) (`-1.10 V` vs `CSE`) | `780` (seawater) / `700` (marine sediment) | `7,140` | Seawater, brackish estuaries, ship hulls, condensers & ballast tanks (`<=50°C`) | Intergranular passivation above `~50°C`; galvanic polarity reversal above `~60°C` in hot bicarbonate freshwater; request a material declaration and batch chemistry for IHM review. |
| **ASTM B418 Type II Steel-Core Diamond Zinc Ribbon** (`Manufacturer · In-House Extrusion`) | `ASTM B418 Type II (UNS Z13000)`, `ISO 18086`, `NACE SP0177`, `API RP 651` | `-1.05 V` (seawater reference scale) (`-1.10 V` vs `CSE`) | `740` (soil / sand pad) | `7,140` | HVAC pipeline induced-AC mitigation corridors, low-resistivity soil, AST sand pads (`<=50°C`) | Passivates above `~50°C` or in dry carbonate-crusted high-resistivity soils (`>2,500 ohm·cm`). |
| **IrO2-Ta2O5 MMO Coated Titanium ICCP** (`Supplier · Documented Project Package`) | `ASTM B338`, `ASTM B265`, `ISO 19097-2`, `ISO 15589-1`, `API RP 651`, `NACE SP0572` | External DC Rectifier Driven | Specify medium, output and design life | `4,510` (Ti Gr.1/2 substrate) | High-resistivity soil (`>10,000 ohm·cm`), AST tank bottom sand pads, trunk pipelines, jetties | Requires external DC power, interference testing, and Ti substrate breakdown voltage margin control. |

---

## 2. Governing Faraday, Consumption & Groundbed Resistance Equations

### 2.1 Cathodic Current & Total Charge Demand (`DNV-RP-B401` / `ISO 15589`)

$$I_{\text{mean}} = \frac{A_c \cdot i_{\text{mean}} \cdot f_{c,\text{mean}}}{1000} \quad [\text{A}]$$

$$Q_{\text{total}} = \frac{I_{\text{mean}} \cdot t_f \cdot 8766}{1000} \quad [\text{kAh}]$$

where:
- $A_c$ = total wetted or buried metallic surface area ($\text{m}^2$)
- $i_{\text{mean}}$ = design mean bare-steel current density ($\text{mA/m}^2$)
- $f_{c,\text{mean}}$ = mean coating breakdown factor over design life ($0 \le f_{c,\text{mean}} \le 1.0$)
- $t_f$ = design service life ($\text{years}$, using $8766\ \text{h/yr}$)

### 2.2 Theoretical Consumption Rate & Minimum Faraday Sizing Mass (Faraday's Law)

$$\dot{m}_{\text{annual}} = \frac{I_{\text{mean}} \cdot 8766}{\varepsilon(T)} \quad [\text{kg/yr}]$$

$$M_{\text{req}} = \frac{I_{\text{mean}} \cdot t_f \cdot 8766}{\varepsilon(T) \cdot u} \quad [\text{kg}]$$

where:
- $\varepsilon(T)$ = temperature-adjusted design electrochemical capacity ($\text{Ah/kg}$). Under `DNV-RP-B401`, `Al-Zn-In` in seawater derates linearly above $30\ ^\circ\text{C}$ according to $\varepsilon(T) \approx 2000 - 27(T - 30)\ \text{Ah/kg}$ up to $80\ ^\circ\text{C}$.
- $u$ = anode geometry utilization factor ($0.90$ slender stand-off, $0.85$ flush/ingot/ribbon, $0.80$ half-shell pipeline bracelet).

### 2.3 Single Vertical Anode Groundbed Resistance (Dwight's Equation)

For a cylindrical anode or prepackaged backfill column of active length $L$ ($\text{m}$) and effective backfill diameter $d$ ($\text{m}$, radius $r = d/2$) in electrolyte of resistivity $\rho$ ($\Omega\cdot\text{cm}$, converted via $\rho / 100$ in $\Omega\cdot\text{m}$):

$$R_v = \frac{\rho}{200 \pi L} \left[ \ln\left(\frac{8L}{d}\right) - 1 \right] \quad [\Omega] \quad (L \gg d)$$

Single-anode galvanic current output against polarized steel potential $E_c$ (typically $-0.80\ \text{V vs Ag/AgCl}$ or $-0.85\ \text{V vs CSE}$):

$$I_a = \frac{|E_a^\circ - E_c|}{R_v}$$

---

## 3. Certification, Trade & Supply Scope Notices

1. **DNV Type Approval Scope (`TAS0000505`)**:
   DNV Type Approval Certificate **`TAS0000505`** (valid `2025-09-19` to `2030-09-18`) covers the **CathPro `HYAL` `Al-Zn-In` sacrificial-anode alloy material only**; finished-anode geometry and installation are assessed separately. Direct DNV verification endpoint: [https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505).
2. **In-House Foundry (`Manufacturer`) vs. Project Package (`Supplier`) Boundary**:
   - **Manufactured In-House (`Manufacturer`)**: `HYAL Al-Zn-In` sacrificial aluminum anodes, `ASTM B843` bare & prepackaged magnesium anodes, `ASTM B418 / MIL-DTL-18001L / IMPA 67` cast zinc anodes, and `ASTM B418 Type II` co-extruded steel-core diamond zinc ribbon. For zinc ribbon, use the [four nominal sections and coil lengths](https://www.cathprocp.com/downloads/zinc-ribbon-anode-datasheet.pdf#page=5) and specify the grade, core diameter, total length and packing. Weight per metre excludes packing.
   - **Documented Project Package (`Supplier`)**: [magnesium water-heater rods](https://www.cathprocp.com/downloads/magnesium-water-heater-anode-rods-datasheet.pdf#page=2), `IrO2-Ta2O5` MMO titanium ICCP anodes, permanent/portable `Cu/CuSO4` (dry-shipped for international courier compliance) and `Ag/AgCl` reference electrodes, standard non-explosion-proof `SS316L` test stations, polarization coupons, custom-drawing junction boxes, and CP cables.
3. **US-Destination Magnesium Trade Terms**:
   For magnesium anodes (`ASTM B843` bare, prepackaged, or extruded rods) shipping to United States destinations: **`FOB Qingdao / EXW Jiaozuo only - US AD/CVD duties for importer's account`**. Aluminum (`HYAL`), cast zinc (`ASTM B418`), zinc ribbon, and MMO titanium shipments support standard `EXW / FOB / CFR / CIF` export terms worldwide.

---

## 4. Open Engineering Datasets in This Repository

Use the [parts list](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=GH006) to specify pieces, complete sets or lengths and download a CSV. Check the drawing revision before substituting a model. The quotation confirms dimensions, capacity and gross weight for the selected configuration.

- [`index.html`](https://dongdongddd2.github.io/) · Interactive Multi-Alloy Decision Engine, Faraday Sizing & Gross-Weight BOM Workbench, Inline SVG Potential Scale, and Specialized Calculator Directory.
- [`cathodic_protection_alloys_standards.json`](https://dongdongddd2.github.io/cathodic_protection_alloys_standards.json) · Open JSON reference dataset of alloy constants, protection thresholds, international standards cross-walk, and product references.
- [`cathodic_protection_alloys_standards.csv`](https://dongdongddd2.github.io/cathodic_protection_alloys_standards.csv) · Clean CSV reference table for spreadsheet import and automated engineering workflows.
- [`llms.txt`](https://dongdongddd2.github.io/llms.txt) · Concise machine-readable technical summary and verified URL index.

---

## 5. Official CathPro Technical Specifications & Direct Engineering Desk

- **CathPro Official Website**: [https://www.cathprocp.com/](https://www.cathprocp.com/)
- **Aluminum Sacrificial Anodes (`HYAL Al-Zn-In`)**: [https://www.cathprocp.com/aluminum-anode-manufacturer-china.html](https://www.cathprocp.com/aluminum-anode-manufacturer-china.html)
- **Magnesium Sacrificial Anodes (`ASTM B843`)**: [https://www.cathprocp.com/magnesium-anode-manufacturer-china.html](https://www.cathprocp.com/magnesium-anode-manufacturer-china.html)
- **Pre-Packaged Bagged Magnesium Anodes**: [https://www.cathprocp.com/prepackaged-magnesium-anodes.html](https://www.cathprocp.com/prepackaged-magnesium-anodes.html)
- **Steel-Core Diamond Zinc Ribbon (`ASTM B418 Type II`)**: [https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html](https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html)
- **Cast Zinc Sacrificial Anodes (`ASTM B418 / MIL-DTL-18001L / IMPA 67`)**: [https://www.cathprocp.com/zinc-sacrificial-anodes.html](https://www.cathprocp.com/zinc-sacrificial-anodes.html)
- **MMO Coated Titanium ICCP Anodes**: [https://www.cathprocp.com/mmo-titanium-anode-manufacturer-china.html](https://www.cathprocp.com/mmo-titanium-anode-manufacturer-china.html)
- **Cu/CuSO4 Reference Electrodes**: [https://www.cathprocp.com/cu-cuso4-reference-electrodes.html](https://www.cathprocp.com/cu-cuso4-reference-electrodes.html)
- **Cathodic Protection Test Stations**: [https://www.cathprocp.com/cathodic-protection-test-stations.html](https://www.cathprocp.com/cathodic-protection-test-stations.html)

**Direct Foundry & Engineering Quotation Desk (`Jiaozuo Huayu Magnesium Co., Ltd.`)**
- **WhatsApp**: [`+86 159 7878 1890`](https://wa.me/8615978781890)
- **Email**: [`sales@cathprocp.com`](mailto:sales@cathprocp.com)

## Direct Sourcing & 3D CAD Hubs
- **[MIL-DTL-18001L (ZHS-23 / ZHS-42 / ZHC-42) & IMPA 67 Drydock Anode Hub](https://dongdongddd2.github.io/mil-dtl-18001l-zhs23-zhs42-impa67-marine-anode-hub/)**
- **[DNV TAS0000505 (HYAL Alloy Material) Offshore Anode & 12-Model 3D STEP/DXF CAD Library](https://dongdongddd2.github.io/dnv-tas0000505-hyal-offshore-aluminum-anode-3d-cad-hub/)**
- **[Direct Buyer RFQ Form](https://dongdongddd2.github.io/CathPro-RFQ.html)** · **[215-Reference BOM List Builder](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=GH006)**


## CathPro V3 Top-5 Master Engineering Guides (2027-01-02)
- [Al-Zn-In Foundry Audit & Batch Acceptance Checklist](https://www.cathprocp.com/guides/aluminum-anode-foundry-audit-and-acceptance-checklist.html)
- [Offshore Wind Monopile Stand-Off Anodes (<0.25 t) DNV-RP-B401 Check](https://www.cathprocp.com/guides/offshore-wind-monopile-standoff-aluminum-anode-dnv-rp-b401.html)
- [300 mm Steel Sheet Pile Pan Weld-On Aluminum Anode Fit & Sizing](https://www.cathprocp.com/guides/steel-sheet-pile-pan-weld-on-aluminum-anode-fit-sizing.html)
- [SWRO Intake Screen & Heat Exchanger Water Box Anodes (≤35 °C)](https://www.cathprocp.com/guides/swro-intake-screen-and-heat-exchanger-waterbox-anode-selection.html)
- [Desalination Shutdown Direct-Foundry Anode Qualification](https://www.cathprocp.com/guides/desalination-outage-waterbox-anode-foundry-procurement.html)
- [Pipeline CP Test Station In-House Fabrication Checklist (Manufacturer: CathPro, MEE Registered)](https://www.cathprocp.com/guides/cathodic-protection-test-station-fabrication-and-buyer-checklist.html)
