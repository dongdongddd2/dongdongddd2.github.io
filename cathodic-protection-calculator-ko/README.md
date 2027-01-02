# 음극방식(CP) 및 희생양극 엔지니어링 설계 계산기 — 해양플랜트·해상풍력(DNV-RP-B401), 선박·밸러스트(IMPA 67), 매설배관(ASTM B843) & 저장탱크(API 651) | CathPro

한국 조선·해양(LNG 운반선, FPSO, 컨테이너선 신조 및 입거수리 Drydock MTO) 및 해외 플랜트 EPC(중동·동남아 정유, 담수화, 해저·육상 송유관, 가스배관, 해상풍력 하부구조물) 부식방식 엔지니어를 위한 한국어 웹 기반 **음극방식 설계 계산기** 및 **희생양극 소요량 계산(MTO) 워크벤치**입니다. **CathPro** (`Jiaozuo Huayu Magnesium Co., Ltd.`, 2001년 설립 주조·압출 전문 제조사)에서 공개 기술 자료로 제공합니다.

- **온라인 설계 계산기 (GitHub Pages)**: <https://dongdongddd2.github.io/cathodic-protection-calculator-ko/>
- **정적 미러 워크벤치 (Static Space)**: <https://cathpro-cathodic-protection-calculator-ko.static.hf.space/index.html>
- **로컬 엔트리 포인트**: [`./index.html`](./index.html)
- **기계 판독용 규격 카탈로그 (JSON, 단일 조립체 총중량 기준)**: [`./ko_cp_catalog_specs.json`](./ko_cp_catalog_specs.json)
- **기술 검색 색인 요약**: [`./llms.txt`](./llms.txt)

---

## 1. 핵심 엔지니어링 계산 모듈 및 적용 국제 표준

### 모듈 1 · 패러데이(Faraday) 전하용량 + H.B. Dwight / McCoy 분극 전류 이중 검증 MTO 계산기
다음 6대 조선·해양 및 해외 EPC 현장 시나리오를 지원합니다.

1. **해양 알루미늄 양극 DNV-RP-B401** — 해양플랜트 자켓, FPSO, 해상풍력 모노파일·자켓, 항만 강관파일용 스탠드오프(Stand-Off) 무카드뮴 `HYAL Al-Zn-In` 알루미늄 희생양극 (`DNV-RP-B401 / ISO 15589-2`, H.B. Dwight 세장형 저항식 적용).
2. **선박 선체 밸러스트 탱크 희생양극 IMPA 67 & 무카드뮴 알루미늄 양극 IMO IHM** — 신조 및 입거수리(Drydocking) 외판, 러더, 씨체스트, 밸러스트 탱크, 열교환기용 플러시(Flush) 알루미늄 및 아연 희생양극 (`ASTM B418 / MIL-DTL-18001L / ISO 9351 / IMPA 67`, McCoy 노출면적 저항식 $R_a = 0.315 \rho / \sqrt{A_a}$ 적용).
3. **해저 배관 반원형 브레이슬릿 양극 (Subsea Bracelet)** — 해저 송유관·가스배관용 2분할 원통형 `HYAL Al-Zn-In` 브레이슬릿 양극 (`DNV-RP-B401 / ISO 15589-2`, 배관 외경별 전용 금형 곡률 $R_{\text{saddle}} = \text{OD}_{\text{pipe}} / 2$ 적용, 타 관경 간 공용 곡률 미사용).
4. **매설 배관 마그네슘 양극 ASTM B843** — 육상 송유관·가스관·플랜트 지하배관용 `75% 석고 / 20% 벤토나이트 / 5% 황산나트륨` 백필 충진 프리패키지 고전위 마그네슘 양극 `M1C` (`-1.70 ~ -1.75 V vs Cu/CuSO4`) 및 표준전위 `AZ63B` (`ASTM B843 / ASTM G97 / ISO 15589-1 / AMPP SP0169`, H.B. Dwight 수직 접지 저항식 적용).
5. **아연 리본 양극 교류부식 저감** — 고압 송전선로 병행 매설배관 유도 교류전압 완화 및 플랜트 접지 매트용 공압출 다이아몬드 아연 리본 양극 `ZR-SUP-II ~ ZR-STD-II` (`ASTM B418 Type II`, `99.995% SHG Zn`, `ISO 18086 / AMPP SP0177`, H.B. Dwight 수평 스트립 저항식 적용).
6. **저장탱크 바닥 MMO 티타늄 리본 API RP 651** — 지상 원유·석유화학 저장탱크(AST) 하부 모래 패드 그리드용 `IrO2-Ta2O5` 코팅 티타늄 리본 양극 (`6.35 × 0.635 mm` / `12.7 × 0.635 mm`, `ASTM B265 Gr.1 / API RP 651 / NACE TM0108`) 및 직교 티타늄 컨덕터 바 소요량 산출.

산출 지표:
- 평균 방식전류 $I_{\text{mean}} = A \cdot f_{c,\text{mean}} \cdot i_c$ ($\text{A}$), 설계 말기 분극 전류 $I_{\text{final}} = A \cdot f_{c,\text{final}} \cdot i_c$ ($\text{A}$), 총 필요 전하량 $Q = I_{\text{mean}} \cdot T \cdot 8.76$ ($\text{kAh}$);
- 단일 양극 접지·분산저항 $R_a$ ($\Omega$, H.B. Dwight 또는 McCoy 공식 자동 분기) 및 단위 양극 전류 출력 $I_a = \Delta E / R_a$;
- 지배 소요 수량 $N_{\text{gov}} = \max(N_{\text{cap}}, N_{\text{cur}})$, **단위 총중량 (Unit Assembly Gross Weight, kg)**, **총 출하 총중량 (Total Shipment Gross Weight, kg)** 및 **비훈증 합판 수출용 크레이트 수량 (크레이트당 최대 총중량 $\le 1,500\;\text{kg gross}$)**.

### 모듈 2 · 기준전극 전위 환산기 (`Cu/CuSO4` ↔ `Ag/AgCl 해수` ↔ `고순도 아연`) 및 `IR-Free` 분극 쿠폰 판정
- 전해질 온도 보정을 포함하여 통전 전위($E_{\text{on}}$)와 순시 차단 전위($E_{\text{off}}$)를 **`Cu/CuSO4` 포화 황산구리**, **`Ag/AgCl 해수` (3.5% NaCl)**, **`Ag/AgCl 포화 KCl`**, **`고순도 아연 (ASTM B418 Type II)`**, **`표준수소전극 (SHE)`** 5개 스케일로 동시 변환합니다.
- 토양·해수 전압강하 오차 $\Delta E_{\text{IR}} = E_{\text{on}} - E_{\text{off}}$ 분리 및 `ISO 15589-1 / AMPP SP0169 / DNV-RP-B401` 방식 기준(`-850 mV vs Cu/CuSO4`, 혐기성 SRB 토양 `-950 mV vs Cu/CuSO4`, 해수 `-800 mV vs Ag/AgCl`, SRB 해저 퇴적층 `-900 mV vs Ag/AgCl`, `100 mV` 분극 이동 및 과방식 박리 한계) 충족 여부를 즉시 판정합니다.

### 모듈 3 · 실시간 SVG 음극방식 계통도, CSV(UTF-8 BOM) 내보내기, 인쇄용 계산서 및 원클릭 공장 직수출 견적
- 실시간 수치 연동 인라인 SVG 계통도, 한글 엑셀 호환 CSV MTO 다운로드, `@media print` A4 설계 계산서 출력 및 **WhatsApp (`+86 159 7878 1890`) / 이메일 (`sales@cathprocp.com`) 원클릭 공장 직수출 견적 요청**을 지원합니다.

---

## 2. CathPro 공식 제품 기술 문서 링크

- **해양·선박 알루미늄 희생양극 (`HYAL Al-Zn-In`)**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>
- **해저 배관 반원형 브레이슬릿 양극**: <https://www.cathprocp.com/offshore-pipeline-bracelet-anodes.html>
- **선박·해수 아연 희생양극 (`ASTM B418 / MIL-DTL-18001L`)**: <https://www.cathprocp.com/zinc-sacrificial-anodes.html>
- **매설 배관 마그네슘 희생양극 (`ASTM B843`)**: <https://www.cathprocp.com/magnesium-anode-manufacturer-china.html>
- **교류부식 저감용 공압출 아연 리본 양극 (`ASTM B418 Type II`)**: <https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html>
- **저장탱크 바닥판 MMO 티타늄 리본 양극 (`API RP 651`)**: <https://www.cathprocp.com/mmo-titanium-ribbon-anode.html>

---

## 3. 제조·공급 범위 구분, DNV 인증 적용 범위 및 수출 물류 기준

1. **직접 주조·압출 제조사(`Manufacturer`) vs 프로젝트 패키지 공급사(`Supplier`)**:
   - **직접 주조·압출 제조사 (`Manufacturer — Direct Foundry`)**: 알루미늄(`HYAL Al-Zn-In`), 마그네슘(`ASTM B843 M1C / AZ63B` 나양극 및 `75/20/5` 백필 패키지), 아연(`ASTM B418 / IMPA 67`) 주조 희생양극 및 공압출 다이아몬드 아연 리본 양극(`ZR-SUP-II ~ ZR-JNR-II`; 현장 시공용 유압 압착 공구는 미공급).
   - **프로젝트 패키지 공급사 (`Supplier — Documented Project Package`)**: `MMO` 코팅 티타늄 리본·선형·관형 양극, 영구매설·휴대용 기준전극(`Cu/CuSO4` 기준전극은 국제 항공·특송 규정에 따라 **전해액이 없는 건조 본체 상태(dry-shipped)**로 출하되어 현장에서 수화·충진하며, 별도 황산구리 분말 포대나 액체 전해액 용기는 동봉하지 않음), `IR-Free` 분극 쿠폰, 비방폭 일반 산업용 테스트 스테이션(`SS316L / 탄소강 / GRP`, 방폭 사양 및 원격 무선 단말기 미공급), 구매자 승인 회로도 기준 양극 정션 박스.
2. **DNV `TAS0000505` 인증 범위**: DNV 형식승인 인증서 `TAS0000505`(유효기간 `2025-09-19` ~ `2030-09-18`, [DNV Approval Finder 원문 조회](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505))는 **HYAL Al-Zn-In 희생양극 합금 소재 자체만을 대상으로 하며(covers HYAL alloy material only), 완제품 주조 형상 및 현장 설치는 별도로 평가됩니다.**
3. **단일 총중량 및 수출 인도 조건**: 모든 기술 자료 및 MTO는 완제품 조립체 **단위 총중량(kg)** 및 **총 출하 총중량(kg)** 단일 기준으로 산출되며, **비훈증 합판 수출용 크레이트($\le 1,500\;\text{kg gross}$)** 단위로 포장됩니다. 한국 항만 직수입(`CIF 부산 / 울산 / 인천 / 광양`), 한국 EPC 해외 현장 직납(`CIF 중동·동남아 주요 항만`) 및 `FOB 칭다오` / `EXW Jiaozuo` 조건을 지원합니다(미국 목적지 마그네슘 양극은 `FOB 칭다오` 또는 `EXW Jiaozuo` 조건 한정, 미국 수입 반덤핑·상계관세는 수입자 부담).
