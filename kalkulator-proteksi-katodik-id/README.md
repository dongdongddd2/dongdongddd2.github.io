# Kalkulator Proteksi Katodik & Pemilihan Anoda Korban (DNV-RP-B401 / ASTM B843 / ASTM B418 / API RP 651)

Meja kerja perhitungan teknik proteksi katodik berbahasa Indonesia (`lang="id"`) untuk kontraktor EPC, konsultan struktur kelautan, galangan kapal (Batam, Surabaya, Jakarta, Kalimantan), operator dermaga pelabuhan & terminal curah batubara/nikel, jaringan pipa migas bawah tanah, serta fasilitas pembangkit listrik pesisir.

## Fitur Utama Rekayasa

1. **Verifikasi Ganda Kapasitas Muatan Faraday & Tahanan Anoda H.B. Dwight / McCoy**:
   - Menghitung kebutuhan arus rata-rata ($I_{\text{mean}}$), arus terpolarisasi akhir umur desain ($I_{\text{final}}$), dan total muatan elektrokimia ($Q_{\text{total}}$ dalam `kAh`).
   - Membandingkan jumlah anoda berdasarkan kapasitas massa Faraday ($N_{\text{Faraday}}$) terhadap jumlah anoda berdasarkan keluaran arus tahanan H.B. Dwight / McCoy ($N_{\text{Dwight}}$) pada kondisi awal maupun terdeplesi akhir umur desain, lalu menetapkan jumlah kebutuhan governan ($N_{\text{gov}} = \max(N_{\text{Faraday}}, N_{\text{Dwight}})$).
   - Mendukung faktor derating kapasitas elektrokimia `HYAL Al-Zn-In` dari `2.000 Ah/kg` (air laut terbuka $\le 30\ ^\circ\text{C}$) menjadi `1.500 Ah/kg` pada zona pancang sedimen lumpur dasar laut sesuai **DNV-RP-B401**.
2. **Konverter Potensial Elektroda Referensi (`Cu/CuSO4` vs `Ag/AgCl` Air Laut vs `Seng` vs `KCl` vs `SHE`)**:
   - Dilengkapi kompensasi suhu lapangan tropis Indonesia ($+0,90\ \text{mV}/^\circ\text{C}$ untuk `Cu/CuSO4` jenuh relatif terhadap $25\ ^\circ\text{C}$) dan evaluasi otomatis kriteria proteksi baja karbon menurut **AMPP / NACE SP0169**, **ISO 15589-1**, dan **DNV-RP-B401**.
3. **Skema Teknis SVG Interaktif, Ekspor MTO CSV & Cetak Lembar Perhitungan (`@media print`)**:
   - Menghasilkan daftar material (MTO) berdasarkan **Berat Kotor Unit (`kg`)** dan **Total Berat Kotor Pengiriman (`kg`)** dalam **peti kayu lapis bebas fumigasi ($\le 1.500\ \text{kg}$ per peti)**.

## Tautan Resmi CathPro (`Jiaozuo Huayu Magnesium Co., Ltd.`, Berdiri 2001)

- **Kalkulator Proteksi Katodik Online**: [https://dongdongddd2.github.io/kalkulator-proteksi-katodik-id/](https://dongdongddd2.github.io/kalkulator-proteksi-katodik-id/)
- **Portal Resmi CathPro Bahasa Indonesia**: [https://www.cathprocp.com/id/](https://www.cathprocp.com/id/)
- **Elektroda Referensi Tembaga Sulfat (`Cu/CuSO4`)**: [https://www.cathprocp.com/id/cu-cuso4-reference-electrodes.html](https://www.cathprocp.com/id/cu-cuso4-reference-electrodes.html)
- **Anoda Korban Aluminium `HYAL Al-Zn-In`**: [https://www.cathprocp.com/aluminum-anode-manufacturer-china.html](https://www.cathprocp.com/aluminum-anode-manufacturer-china.html)
- **Anoda Korban Magnesium `ASTM B843`**: [https://www.cathprocp.com/magnesium-anode-manufacturer-china.html](https://www.cathprocp.com/magnesium-anode-manufacturer-china.html)
- **Anoda Korban Seng Kapal `IMPA 67 / ASTM B418`**: [https://www.cathprocp.com/zinc-sacrificial-anodes.html](https://www.cathprocp.com/zinc-sacrificial-anodes.html)
- **Pita Seng (`Zinc Ribbon`) `ASTM B418 Type II`**: [https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html](https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html)
- **Penawaran Pabrik Langsung (CIF Jakarta / Surabaya / Batam atau FOB Qingdao)**: [WhatsApp +86 159 7878 1890](https://wa.me/8615978781890?text=Halo%20CathPro%2C%20mohon%20penawaran%20harga%20pabrik%20langsung%20%28CIF%20Jakarta%20%2F%20Surabaya%20%2F%20Batam%20atau%20FOB%20Qingdao%29%20untuk%20kebutuhan%20MTO%20proteksi%20katodik%20kami.) | `sales@cathprocp.com`

> **Cakupan Sertifikat DNV**: Sertifikat Persetujuan Tipe DNV `TAS0000505` mencakup hanya material paduan anoda korban aluminium HYAL Al-Zn-In (covers HYAL alloy material only); geometri akhir pengecoran dan instalasi dinilai secara terpisah ([Verifikasi di DNV Approval Finder](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)).
