# Sacrificial Anode Export Crate & 20GP / 40GP FCL Container Payload Planner

[![Live Export Packing Planner](https://img.shields.io/badge/Live_Planner-20GP_FCL_%26_Crate_Payload-0284c7)](https://dongdongddd2.github.io/anode-export-crate-20gp-fcl-planner/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-anode-export-20gp-planner.static.hf.space/index.html)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_FOB_Qingdao_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20confirm%20export%20crate%20count%20and%20FOB%20Qingdao%20container%20freight%20for%20our%20sacrificial%20anode%20MTO.)

Zero-dependency interactive export packing calculator and maritime container payload solver for overseas EPC procurement, shipyard logistics, and cathodic protection material take-off (MTO) consolidation:

- **Live Web Planner (GitHub Pages)**: <https://dongdongddd2.github.io/anode-export-crate-20gp-fcl-planner/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-anode-export-20gp-planner.static.hf.space/index.html>
- **Open Packing Reference Dataset (JSON)**: [`./export_packing_reference_skus.json`](./export_packing_reference_skus.json)
- **LLM & Technical Search Summary**: [`./llms.txt`](./llms.txt)

---

## 1. Real Forklift & Ocean-Freight Physics Implemented

1. **Fumigation-Free Plywood Crate Cap (`<= 1,500 kg` Gross per Crate)**:
   - Uses Fumigation-free plywood exempt engineered multi-ply plywood sheets and plywood bottom skid runners (`100 mm` bottom forklift clearance), eliminating destination-port solid-wood fumigation quarantine holds.
   - Models realistic crate tare weight scaling from **`38-44 kg`** for compact marine zinc/hull/coil/bagged crates (`<= 1.2 m` external length) up to **`48-55 kg`** for `1.6-2.4 m` long offshore stand-off aluminum anode crates (`2,020-2,720 mm` external length).
   - Mounting fasteners (bolts, nuts, U-clamps) pack flat inside the product crate top void and count toward the `1,500 kg` single-crate gross cap. When any full crate exceeds `98%` of the gross cap, the planner flags a first-crate scale check before batch crate fabrication.
2. **20GP Heavy-Cargo Mass-Governing vs Floor-Bay-Governing Solver**:
   - **High-Density Cast & Extruded Metals (`7,130 kg/m³` Zinc, `2,750 kg/m³` HYAL Aluminum)**: Hit the 20GP highway/ocean cargo gross payload limit (`21,500-25,000 kg`) at `35%-55%` of internal container cube (`33.2 m³`), leaving un-stowed floor bays near the container doors that require timber blocking and sea-lashing. Multiple `20GP` containers are far more cost-effective per metric ton than `40GP` containers for heavy bare anodes.
   - **Bulky Cotton-Bagged Prepackaged Magnesium Anodes (`75% Gypsum / 20% Bentonite / 5% Na2SO4` Backfill)**: `HP-17D3` (`20.4 kg` unit gross, `35 bags/crate = 756 kg` crate gross), `HP-32D5` (`33.6 kg` unit gross, `25 bags/crate = 882 kg` crate gross), and `HP-48D5` (`45.0 kg` unit gross, `20 bags/crate = 942 kg` crate gross) fill all `10 floor bays × 2 tiers = 20 crates` on the `5,898 × 2,352 mm` 20GP floor at `15.1-18.8 MT`, shifting container planning from **Payload Tonnage Governed** to **Container Floor-Bay / Stacking-Tier Governed** (where a `40GP` container can consolidate up to ~40 crates under `26 MT`).
3. **True-Scale SVG 20GP Floor Bay & Forklift Pocket Visualizer**:
   - Dynamically lays out every crate bay across the `5,898 × 2,352 mm` 20GP floor (`2,340 mm` door clear opening) with `1T` / `2T` vertical stack indicators, forklift pocket channels, timber sea-lashing reserve zones, and container-by-container tab inspection.
4. **Port of Loading, US Magnesium Trade Rule & Hazardous-Cargo Guardrails**:
   - Standard export port: **Qingdao Port, China** (`EXW Jiaozuo`, `FCA Domestic Warehouse`, `FOB Qingdao`, `CFR`, `CIF`).
   - **US Magnesium Trade Boundary**: Shipments to the **United States** containing cast or extruded magnesium anodes automatically enforce **`FOB Qingdao` or `EXW Jiaozuo` only**, with US AD/CVD import duties and customs clearance for the buyer's (importer of record's) account.
   - **Hazardous & Companion Accessories Boundary**: Exothermic welding powder belongs to **Class 4.1 flammable solid hazardous cargo** (`EXW` / `FCA Domestic Designated Warehouse` pickup only; never mixed into air freight or CIF/CFR non-hazardous container bookings; field ignition tools and clamping hardware excluded). Reference electrodes (`Supplier - Documented Project Package`) ship in **drained dry-shipped sealed cavity state** (loose electrolyte powder packets and separate liquid refills excluded). Field hydraulic crimping tools for zinc ribbon are Not Supplied by foundry.

---

## 2. Public Gross-Weight Specification Basis & DNV Scope Notice

- All SKU figures report finished **Unit Assembly Gross Weight (`kg`)** and **Total Shipment Gross Weight (`kg` / `MT`)** only.
- **DNV Certificate Scope Notice**: `DNV Type Approval Certificate TAS0000505` (valid `2025-09-19` to `2030-09-18`) covers CathPro's **HYAL Al-Zn-In sacrificial-anode alloy material only**; finished anode geometry, export crate stowage, and offshore installation are assessed separately ([Verify on DNV Approval Finder](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)).

## 3. Official CathPro Foundry Links & Direct Freight Desk

- **Consolidated CP Material Packages**: <https://www.cathprocp.com/cathodic-protection-materials-packages.html>
- **Aluminum Anode Manufacturer China**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>
- **Magnesium Anode Manufacturer China**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>
- **Zinc Ribbon Anode Manufacturer China**: <https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html>
- **Direct Foundry WhatsApp Desk**: [+86 159 7878 1890](https://wa.me/8615978781890) | **Email**: `sales@cathprocp.com`
