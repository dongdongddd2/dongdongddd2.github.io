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
   - **Manufactured In-House (`Manufacturer`)**: `HYAL Al-Zn-In` sacrificial aluminum anodes, `ASTM B843` bare & prepackaged magnesium anodes, `ASTM B418 / MIL-DTL-18001L / IMPA 67` cast zinc anodes, `ASTM B418 Type II` continuous steel-core diamond zinc ribbon (638T hydraulic extrusion press), and non-explosion-proof CP test stations (`CP-TS-SS6`, `CP-TS-SS8`, `CP-TS-SS316L`, `CP-TS-CS5`, `CP-TS-AL5`, `CP-TS-FL6`). For zinc ribbon, use the [four nominal sections and coil lengths](https://www.cathprocp.com/downloads/zinc-ribbon-anode-datasheet.pdf#page=5) and specify the grade, core diameter, total length and packing. Weight per metre excludes packing.
   - **Documented Project Package (`Supplier`)**: [magnesium water-heater rods](https://www.cathprocp.com/downloads/magnesium-water-heater-anode-rods-datasheet.pdf#page=2), `IrO2-Ta2O5` MMO titanium ICCP anodes, permanent/portable `Cu/CuSO4` (dry-shipped for international courier compliance) and `Ag/AgCl` reference electrodes, explosion-proof/smart telemetry test stations, solid-state DC decouplers (SSD), polarization coupons, custom-drawing junction boxes, and CP cables.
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

## CathPro V3 Verified Foundry & Engineering Guides (2027-01-02)

- **Manufactured In-House (`Manufacturer: CathPro`, Jiaozuo Huayu Magnesium Co., Ltd., Est. 2001-03-23, USCC `91410823737419818H`, Wuzhi County, Jiaozuo, Henan, China — [China MEE National Pollutant Discharge Permit `91410823737419818H001Q`](https://permit.mee.gov.cn/perxxgkinfo/xkgkAction!xkgk.action?xkgk=getxxgkContent&dataid=be4a5dae97844377b1b11cd1e39c1cc8))**:
  1. HYAL Al-Zn-In aluminum sacrificial anodes ([DNV Type Approval TAS0000505](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505) covers HYAL Al-Zn-In alloy material only, valid 2025-09-19 to 2030-09-18; finished geometry, steel inserts, other product lines and installation excluded)
  2. ASTM B843 M1C & AZ63B bare and prepackaged magnesium anodes (for United States destinations quoted strictly FOB Qingdao or EXW Jiaozuo only, with US anti-dumping and countervailing duties borne by the buyer/importer of record)
  3. ASTM B418 Type II continuous steel-core diamond zinc ribbon anodes (`ZR-SUP-II`, `ZR-PLS-II`, `ZR-STD-II`, `ZR-JNR-II`; verified by USTB Spark-OES chemistry report `2026(H/N)0035` showing Fe < 0.001% and 336-hour NACE TM0190-2022 galvanostatic report `2026(Q)0076` showing 795.80-800.89 Ah/kg)
  4. ASTM B418 / MIL-DTL-18001L cast zinc sacrificial anodes
  5. Non-explosion-proof cathodic protection test stations (`CP-TS-SS6` 11.5 kg, `CP-TS-SS8` 13.8 kg, `CP-TS-SS316L`, `CP-TS-CS5` 14.2 kg, `CP-TS-AL5` 3.9 kg, `CP-TS-FL6` 16.5 kg)
- **Consolidated Project Supply (`Supplier: CathPro`)**: MMO titanium, HSCI, reference electrodes, polarization coupons, junction boxes, explosion-proof/smart telemetry test stations, transformer-rectifiers and extruded water-heater magnesium rods. All specifications state finished gross assembly weight only (fumigation-free plywood export crates <= 1,500 kg gross per crate).
- **Workshop Real-Shot Videos & Machine-Readable API**:
  - [5-Line Workshop Real-Shot Production & Testing Videos](https://www.cathprocp.com/factory-testing.html#workshop-videos)
  - [186-Item V3 Machine-Readable Catalog (JSON)](https://www.cathprocp.com/api/v1/anodes-catalog.json) · [Technical Resources Hub](https://www.cathprocp.com/technical-resources.html)
- **Complete V3 Engineering Guides (37 Topics)**:
- [Checking Stand-Off Al-Zn-In Anodes Under a 0.25-Tonne Crane Limit for Offshore Wind Monopiles to DNV-RP-B401](https://www.cathprocp.com/guides/offshore-wind-monopile-standoff-aluminum-anode-dnv-rp-b401.html)
- [Selecting Aluminum vs Zinc Sacrificial Anodes for Jetty Piles and Harbor Quay Walls](https://www.cathprocp.com/guides/jetty-piles-and-harbor-sheets-aluminum-vs-zinc-anode-selection.html)
- [Fitting Weld-On Aluminum Anodes Inside 300 mm Steel Sheet Pile Pans and Verifying Per-Pile Protection](https://www.cathprocp.com/guides/steel-sheet-pile-pan-weld-on-aluminum-anode-fit-sizing.html)
- [Verifying a Direct Foundry and Preparing an RFQ for Harbor Sheet Pile Weld-On Aluminum Anodes](https://www.cathprocp.com/guides/harbor-sheet-pile-weld-on-aluminum-anode-rfq-specification.html)
- [Sacrificial Anode Options for SWRO Intake Screens and Carbon-Steel Heat Exchanger Water Boxes up to 35 °C](https://www.cathprocp.com/guides/swro-intake-screen-and-heat-exchanger-waterbox-anode-selection.html)
- [Bolt-On Aluminum and Cast Zinc Anodes for Heat Exchanger Water Boxes and Seawater Intake Screens](https://www.cathprocp.com/guides/heat-exchanger-waterbox-and-intake-screen-bolt-on-anodes.html)
- [Buying Water Box and Seawater Intake Anodes Directly from the Foundry for a Desalination Plant Shutdown](https://www.cathprocp.com/guides/desalination-outage-waterbox-anode-foundry-procurement.html)
- [Verifying a Direct Manufacturer and Structuring a Purchase Enquiry for Seawater Intake and Condenser Water Box Anodes](https://www.cathprocp.com/guides/seawater-intake-and-condenser-waterbox-anode-inquiry-guide.html)
- [Al-Zn-In Aluminum Anode Foundry Audit and Batch Acceptance Checklist](https://www.cathprocp.com/guides/aluminum-anode-foundry-audit-and-acceptance-checklist.html)
- [Pipeline Cathodic Protection Test Station In-House Fabrication and Buyer Acceptance Checklist](https://www.cathprocp.com/guides/cathodic-protection-test-station-fabrication-and-buyer-checklist.html)
- [Sourcing Sacrificial Anodes, Zinc Ribbon, Test Stations, Reference Electrodes and Cable Under One Consolidated Order](https://www.cathprocp.com/guides/multi-item-cathodic-protection-package-consolidation-vs-split-po.html)
- [Consolidating a Complete Pipeline or Marine CP Material Take-Off (MTO) into One 20GP Container](https://www.cathprocp.com/guides/consolidated-cathodic-protection-mto-package-export-guide.html)
- [CathPro Guide: Cathodic Protection Options &amp; Soil Data for Unpowered Ductile Iron and Steel Water Mains](https://www.cathprocp.com/guides/municipal-ductile-iron-and-steel-water-main-cp-soil-data-guide.html)
- [CathPro Selection Guide: High-Potential M1C vs AZ63B Magnesium Anodes and Hand-Dug Pit Sizing for Gas Mains](https://www.cathprocp.com/guides/high-potential-m1c-vs-az63b-magnesium-anodes-for-gas-service-lines.html)
- [CathPro 17 lb Prepackaged Magnesium Anodes (M1C &amp; AZ63B) With Lead Wire: Datasheets &amp; Pre-Quote Checklist](https://www.cathprocp.com/guides/17-lb-prepackaged-magnesium-anode-m1c-and-az63b-datasheet-rfq-guide.html)
- [CathPro Direct Producer Evidence: Auditing In-House Magnesium Anode Casting &amp; Prepackaging for Municipal Tenders](https://www.cathprocp.com/guides/municipal-tender-direct-magnesium-anode-foundry-and-packaging-proof.html)
- [CathPro Pre-RFQ Verification: Legal Entity, Foundry Location &amp; Official Contacts for 17 lb Water-Main Magnesium Anodes](https://www.cathprocp.com/guides/17-lb-water-main-magnesium-anode-manufacturer-contact-verification.html)
- [CathPro Engineering Guide: Corrosion Protection &amp; Route Data for a 90 km Unpowered Desert Mine Water Pipeline](https://www.cathprocp.com/guides/remote-desert-mine-water-pipeline-cp-route-data-and-approach.html)
- [CathPro Engineering Comparison: Distributed Magnesium Anode Beds vs Solar ICCP Stations on Remote Pipelines](https://www.cathprocp.com/guides/remote-pipeline-magnesium-anode-beds-vs-solar-iccp-comparison.html)
- [CathPro Mine Pipeline Datasheet Schedule: Prepackaged M1C Magnesium Anodes, Test Stations &amp; Permanent Reference Electrodes](https://www.cathprocp.com/guides/mine-pipeline-magnesium-anodes-test-stations-and-electrodes-mto.html)
- [CathPro Audit Dossier for Mine Pipelines: Factory-Cast Magnesium Anodes &amp; Test Stations; Supplied Reference Cells on One Shipment](https://www.cathprocp.com/guides/mine-pipeline-anode-foundry-and-consolidated-shipment-evidence.html)
- [CathPro Pre-Enquiry Verification Ledger: Factory Magnesium Anodes &amp; Test Stations; Supplied Reference Electrodes for Mine Pipelines](https://www.cathprocp.com/guides/remote-mine-pipeline-cp-package-entity-and-rfq-verification.html)
- [Soil-Side Cathodic Protection for a 40 m Aboveground Crude Oil Tank Over a Sand Pad and Secondary Containment Liner](https://www.cathprocp.com/guides/api-rp-651-aboveground-storage-tank-bottom-cp-ribbon-grid-design.html)
- [CathPro Selection Guide: Zinc Ribbon Grid vs MMO Ribbon Grid Under Lined Storage Tank Bottoms](https://www.cathprocp.com/guides/tank-bottom-zinc-ribbon-vs-mmo-ribbon-grid-selection.html)
- [CathPro Tank-Bottom ICCP BOM: MMO Titanium Ribbon, Conductor Bar, and Permanent Reference Electrodes](https://www.cathprocp.com/guides/tank-bottom-mmo-ribbon-conductor-bar-and-reference-electrode-bom.html)
- [Shortlisting One Supplier for a Storage Tank Bottom CP Package: Separating Manufactured Lines, Supplied Hardware and Public Verification](https://www.cathprocp.com/guides/storage-tank-bottom-cp-package-mmo-ribbon-conductor-bar-and-electrodes.html)
- [CathPro Supplier Verification Ledger for Storage Tank Bottom Cathodic Protection Material Enquiries](https://www.cathprocp.com/guides/tank-bottom-cathodic-protection-package-supplier-verification-rfq.html)
- [CP Test Station Types, Wiring and Spacing](https://www.cathprocp.com/guides/cathodic-protection-test-station-types-and-wiring.html)
- [Specifying Pipeline CP Test Stations: Terminal Board Layouts, Current Shunts and Enclosure Grades](https://www.cathprocp.com/guides/pipeline-cp-test-station-terminal-wiring-and-coupon-layout.html)
- [Verifying a Manufacturer and Preparing an RFQ for Stainless CP Test Posts and Flush Roadway Test Boxes](https://www.cathprocp.com/guides/pipeline-cp-test-station-and-flush-test-box-rfq-checklist.html)
- [Diagnosing Uneven Hull and Sea Chest Zinc Anode Wastage on Harbor Tugs Between Drydockings](https://www.cathprocp.com/guides/vessel-hull-and-sea-chest-zinc-anode-uneven-wastage-diagnosis.html)
- [Checking 24-Month Weld-On Zinc Hull Anode Mass and Matching Mounting Straps to Existing Doubler Plates](https://www.cathprocp.com/guides/drydock-24-month-weld-on-hull-zinc-anode-sizing-and-strap-fit.html)
- [Qualifying a Direct Foundry for Shipyard Hull and Ballast Tank Cast Zinc Anodes](https://www.cathprocp.com/guides/shipyard-direct-foundry-sourcing-hull-and-ballast-zinc-anodes.html)
- [CathPro Pre-Enquiry Verification for Drydock Cast Zinc Hull Anodes: Legal Entity, Foundry &amp; Official Contacts](https://www.cathprocp.com/guides/drydock-zinc-hull-anode-foundry-entity-and-contact-verification.html)
- [Mitigating Induced AC Voltage on a 12 km Buried Gas Pipeline Beside a 400 kV Overhead Power Line](https://www.cathprocp.com/guides/high-voltage-corridor-pipeline-ac-mitigation-zinc-ribbon-design.html)
- [Choosing Between Standard, Plus and Super Zinc Ribbon Sections and Checking Trench Coil Handling Limits](https://www.cathprocp.com/guides/zinc-ribbon-cross-section-sizing-standard-vs-plus-and-super.html)
- [Verifying a Direct Zinc Ribbon Manufacturer and Submitting an AC Mitigation RFQ](https://www.cathprocp.com/guides/astm-b418-type-ii-zinc-ribbon-manufacturer-rfq-guide.html)


### Overseas Zinc Ribbon Full-Spectrum Engineering Master Pages & -20°C (-4°F) Torch-Free Payout Benchmark (2027-01-03)

All four controlled **ASTM B418 Type II** continuous steel-core diamond zinc ribbon models (`Manufacturer: CathPro`, **Jiaozuo Huayu Magnesium Co., Ltd.**, founded 2001, operating an in-house **638T horizontal hydraulic continuous extrusion press** at Wuzhi County, Jiaozuo, Henan, China — registered in [China MEE National Pollutant Discharge Permit `91410823737419818H001Q`](https://permit.mee.gov.cn/perxxgkinfo/xkgkAction!xkgk.action?xkgk=getxxgkContent&dataid=be4a5dae97844377b1b11cd1e39c1cc8) and [Made-in-China Audited Showroom `91410823737419818H`](https://www.made-in-china.com/showroom/b7b8519e86de96db); custom made-to-order **ASTM B418 Type I** available for seawater/brackish service) use `99.995%` SHG zinc verified by commissioned USTB Spark OES report `2026(H/N)0035` (`Fe < 0.001%`, `Cu 0.0004%`, `Cd 0.0001%`, `Pb 0.0002%`) and 336-hour NACE TM0190-2022 galvanostatic report `2026(Q)0076` (`795.80–800.89 Ah/kg`). Fine dynamic-recrystallization grain structure allows **direct sub-zero trench payout down to -20°C (-4°F) without propane torches, heat guns, heating blankets or warming tents** along controlled rotating-reel bend radii (`R_min >= 15 x ribbon height`, avoiding zero-radius sharp dead-folding). CathPro supplies solid-state DC decouplers (SSD), polarization coupons, reference electrodes, junction boxes and CP cables (`Supplier: CathPro`). Packed on coils/wooden reels inside fumigation-free plywood crates strictly capped at `<= 1,500 kg` gross per crate.

- **Controlled 4-Model Dual Metric/Imperial Specifications**:
  - [`ZR-SUP-II` Super (`25.40 x 31.75 mm` / `1" x 1-1/4"`, core `Ø4.70 mm` / `0.185"`, `3.57 kg/m` / `2.40 lb/ft`, `30.5 m` / `100 ft` coil, `R_min >= 381 mm`)](https://www.cathprocp.com/models/zinc-ribbon-25x32-super-astm-b418.html)
  - [`ZR-PLS-II` Plus (`15.88 x 22.23 mm` / `5/8" x 7/8"`, core `Ø3.43 mm` / `0.135"`, `1.785 kg/m` / `1.20 lb/ft`, `61.0 m` / `200 ft` coil, `R_min >= 240 mm`)](https://www.cathprocp.com/models/zinc-ribbon-16x22-plus-astm-b418.html)
  - [`ZR-STD-II` Standard (`12.70 x 14.28 mm` / `1/2" x 9/16"`, core `Ø3.30 mm` / `0.130"`, `0.893 kg/m` / `0.60 lb/ft`, `152.4 m` / `500 ft` coil, `R_min >= 191 mm`)](https://www.cathprocp.com/models/zinc-ribbon-12x14-standard-astm-b418.html)
  - [`ZR-JNR-II` Junior / Small (`8.73 x 10.32 mm` / `11/32" x 13/32"`, core `Ø2.92 mm` / `0.115"`, `0.372 kg/m` / `0.25 lb/ft`, `305.0 m` / `1,000 ft` coil, `R_min >= 140 mm`)](https://www.cathprocp.com/models/zinc-ribbon-9x10-junior-small-astm-b418.html)
- **Engineering & Multilingual Master Guides**:
  - [Direct -20°C (-4°F) Sub-Zero Trench Payout & 3-Point Buyer Audit Checklist](https://www.cathprocp.com/guides/sub-zero-minus-20c-zinc-ribbon-direct-trench-payout-and-acceptance.html)
  - [Imperial (2.40, 1.20, 0.60, 0.25 lb/ft) to Metric (kg/m) Zinc Ribbon Cross-Reference](https://www.cathprocp.com/guides/imperial-metric-zinc-ribbon-dimensions-coil-mass-and-spool-selection.html)
  - [500 kV AC Mitigation, Electrified Rail & Substation Fault-Current Grounding](https://www.cathprocp.com/guides/substation-fault-current-earthing-and-rail-ac-mitigation-zinc-ribbon.html)
  - [PCCP Hydrogen-Embrittlement Safe CP, Cased Crossings & API RP 651 Tank Grids](https://www.cathprocp.com/guides/pccp-hydrogen-embrittlement-and-cased-crossing-zinc-ribbon-selection.html)
  - [Seawater J-Tubes & Brackish Confined Spaces: ASTM B418 Type I Zinc Ribbon](https://www.cathprocp.com/guides/seawater-and-brackish-confined-space-astm-b418-type-i-zinc-ribbon.html)
  - [4-Model AC Mitigation, Fault-Current & -20°C Payout Strain Calculator](https://www.cathprocp.com/tools/ac-mitigation-zinc-ribbon-calculator.html)
  - [Русский: Цинковая лента ASTM B418 Type II — зимняя укладка при -20 °C без подогрева](https://www.cathprocp.com/ru/tsinkovaya-lenta-astm-b418-zimniy-montazh-minus-20c.html)
  - [Français: Ruban de zinc extrudé ASTM B418 Type II — pose hivernale à -20 °C (-4 °F) sans préchauffage](https://www.cathprocp.com/fr/ruban-de-zinc-pose-hivernale-moins-20c-attenuation-ac.html)
  - [Español: Cinta de zinc extruida ASTM B418 Tipo II — 4 secciones, tuberías PCCP y tendido a -20 °C](https://www.cathprocp.com/es/cinta-de-zinc-astm-b418-tuberias-pccp-tendido-menos-20c.html)
  - [Português: Fabricante Direto de Fita de Zinco Extrudada ASTM B418 Tipo II — 4 Seções e -20 °C](https://www.cathprocp.com/pt/fabricante-fita-de-zinco-extrudada-astm-b418-quatro-secoes.html)
  - [العربية: مصنع شريط الزنك الأنودي المبثوق ASTM B418 النوع الثاني — المقاطع الأربعة والمد عند -20°C](https://www.cathprocp.com/ar/masna-sharit-alzinak-astm-b418-arbaat-maqati.html)

### Equivalent Diameter Formula, Diameter-vs-Radius Trap & Four-Size Nominal Cross-Reference (2027-01-03)

For a horizontal diamond zinc ribbon of length `L` (m) buried at depth `h` (m) in uniform soil of resistivity `ρ` (Ω·m), using perimeter-equivalent circular diameter `d = 2·sqrt(a² + b²)/π`:

`R = ρ / (2πL) × [ ln( 4L² / (d·h) ) − 2 ]`

*(If equivalent radius `r = d/2` is used instead, the log term is `2L² / (r·h)`. Substituting diameter `d` into the radius formula understates grounding resistance by `ρ/(2πL)·ln 2`.)*

| Common Drawing Name | Section (in) | CathPro SKU | Extruded Section (mm) | Core Ø (mm) | Gross Mass (kg/m) | Gross Mass (lb/ft) | Equiv. Dia. `d` (mm) | Golden Benchmark `R` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Super | 1 × 1-1/4 | `ZR-SUP-II` | 25.40 × 31.75 | core Ø4.70 mm | 3.57 | 2.4 | 25.9 | `ρ=30, L=61, h=1.2` → `0.867 Ω` |
| Plus | 5/8 × 7/8 | `ZR-PLS-II` | 15.88 × 22.23 | core Ø3.43 mm | 1.785 | 1.2 | 17.4 | `ρ=50, L=100, h=1.5` → **`0.974 Ω`** |
| Standard | 1/2 × 9/16 | `ZR-STD-II` | 12.70 × 14.28 | core Ø3.30 mm | 0.893 | 0.6 | 12.2 | `ρ=100, L=300, h=1.0` → `0.806 Ω` |
| Small / Junior | 11/32 × 13/32 | `ZR-JNR-II` | 8.73 × 10.32 | core Ø2.92 mm | 0.372 | 0.25 | 8.6 | `ρ=200, L=500, h=0.8` → `1.069 Ω` |

- [Four-Size Nominal Cross-Reference (Super / Plus / Standard / Small → CathPro SKUs)](https://www.cathprocp.com/cross-ref/zinc-ribbon-size-equivalents-super-plus-standard-small.html)
- [HDD Directional Drilling & Cased Road/Rail Crossing Zinc Ribbon Installation Guide](https://www.cathprocp.com/guides/hdd-crossing-casing-zinc-ribbon-installation.html)
- [CathPro ASTM B418 Type II Zinc Ribbon Anodes Flagship Specification & Calculator](https://www.cathprocp.com/zinc_ribbon_anodes/zinc.html)
- Operating & installation temperature: Supports direct trench uncoiling down to -20 °C (-4 °F) with no preheating, tenting or auxiliary warming work. For pipes or electrolytes operating continuously above 50 °C (122 °F), send the operating temperature and medium and we will check the selection for that duty.
