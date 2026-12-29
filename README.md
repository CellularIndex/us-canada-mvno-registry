# US & Canada Mobile Carrier & MVNO Registry

Open, machine-readable reference dataset of **37 US** and **20 Canadian** mobile network operators (MNOs), carrier-owned flanker brands, cable MVNOs, and independent MVNOs, including verified **FCC Form 499 Filer IDs, FRNs, and legal entities** for all 37 US carriers.

Maintained by **[CellularIndex](https://cellularindex.com)** (last updated `2026-12-29`).

For live plan pricing, multi-line discounts, hotspot caps, throttle speeds, and ZIP-code after-tax totals, use the live interactive tools:
- **US Plan Matrix & Value Map:** [cellularindex.com](https://cellularindex.com)
- **Canada Plan Matrix:** [cellularindex.com/ca](https://cellularindex.com/ca/)
- **Carrier Ownership & Plan Infographics:** [cellularindex.com/infographics](https://cellularindex.com/infographics)
- **Free eSIM Network Trials:** [cellularindex.com/trials](https://cellularindex.com/trials)
- **Coverage Comparison (FCC BDC / ISED):** [mysignalmap.com](https://mysignalmap.com)

## Dataset Files

- [`data/carriers.json`](data/carriers.json): Structured JSON registry (`57` carriers)
- [`data/carriers.csv`](data/carriers.csv): Flat CSV table for spreadsheets, pandas, DuckDB, and SQL

### Field Schema

| Field | Description |
| :--- | :--- |
| `id` | Stable lowercase carrier identifier |
| `name` | Public carrier brand name |
| `region` | `US` or `CA` |
| `operator_tier` | CellularIndex architectural tier (`1` Major MNO, `2` Carrier-Owned Flanker, `3` Independent / Hybrid MVNO, `4` Cable-Bundled MVNO, `5` Regional MNO) |
| `ownership` | Corporate parent or ownership structure (e.g., `Wholly Owned by Verizon`, `Wholly Owned by T-Mobile`, `Independent MVNO`) |
| `category` | Operator classification label |
| `host_network` | Underlying nationwide or regional wireless host network(s) |
| `priority_tiers` | Network priority or speed tiers observed across the carrier's current plan lineup |
| `fcc_499_filer_id` | 6-digit USAC / FCC Form 499 Filer ID (US carriers only; `null` for Canada) |
| `fcc_frn` | 10-digit FCC Registration Number (US carriers only; `null` for Canada) |
| `legal_entity` | Registered legal entity name from the FCC Form 499 Filer Database (US carriers only) |
| `fcc_499_url` | Direct link to the official FCC Form 499 Filer record (`apps.fcc.gov/cgb/form499/499detail.cfm`) |
| `official_plans_url` | Official carrier plans landing page |
| `cellularindex_url` | Live CellularIndex plan comparison page |

---

## Notable Shared FCC Form 499 Parent Filings (US)

Several consumer brands share a single underlying FCC Form 499 legal entity:

| Legal Entity | Form 499 ID | FRN | Retail Brands Covered |
| :--- | :---: | :---: | :--- |
| **AT&T Enterprises, LLC** | [`806172`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=806172) | `0005937974` | AT&T Wireless, AT&T Prepaid, Cricket Wireless |
| **T-Mobile USA, Inc.** | [`822060`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822060) | `0006945950` | T-Mobile, T-Mobile Prepaid, Metro by T-Mobile *(Mint `833246` and Ultra `829369` retain separate filings)* |
| **VERIZON VALUE, INC.** | [`822144`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822144) | `0006855639` | Tracfone Wireless, Total Wireless, Straight Talk Wireless, Simple Mobile *(Visible `832850` files separately)* |
| **Puretalk Holdings, LLC** | [`828716`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828716) | `0020735312` | PureTalk, H2O Wireless |

---

## United States Carriers & MVNOs (37)

| Carrier | Ownership / Parent | Host Network | FCC Form 499 Filing (Legal Entity) | Observed Priority Tiers | Live Plans |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AirVoice Wireless** | Independent MVNO | AT&T 5G / LTE | [`828760`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828760) (AirVoice Wireless, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/airvoice) |
| **Appalachian Wireless** | Regional Facilities-Based MNO | Appalachian 5G / LRA | [`802104`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=802104) (East Kentucky Network, LLC) | Economy Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/appalachian) |
| **AT&T Prepaid** | Facilities-Based MNO (Direct) | AT&T 5G / 5G+ | [`806172`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=806172) (AT&T Enterprises, LLC) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/attprepaid) |
| **AT&T Wireless** | Facilities-Based MNO (Direct) | AT&T 5G+ | [`806172`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=806172) (AT&T Enterprises, LLC) | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/att) |
| **Boost Mobile** | EchoStar (Hybrid MNO / MVNO) | Hybrid MNO (AT&T / T-Mobile) | [`833645`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=833645) (DISH Wireless L.L.C.) | Standard Lane | [Compare](https://cellularindex.com/carriers/boost) |
| **C Spire** | Regional Facilities-Based MNO | C Spire 5G / Roaming | [`822022`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822022) (Cellular South Licenses, LLC) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/cspire) |
| **C Spire Prepaid** | Regional Facilities-Based MNO | C Spire 5G Native + Roaming | [`822022`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822022) (Cellular South Licenses, LLC) | UNL | [Compare](https://cellularindex.com/carriers/cspireprepaid) |
| **Consumer Cellular** | Independent MVNO | AT&T 5G / LTE | [`824854`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=824854) (Consumer Cellular, Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/consumercellular) |
| **Cricket Wireless** | Wholly Owned by AT&T | AT&T 5G / 5G+ | [`806172`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=806172) (AT&T Enterprises, LLC) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/cricket) |
| **Gen Mobile** | Independent MVNO | T-Mobile 5G / LTE | [`832459`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=832459) (Gen Mobile, Inc.) | Unstated / Standard | [Compare](https://cellularindex.com/carriers/genmobile) |
| **Google Fi Wireless** | Google (Independent MVNO) | T-Mobile 5G UC | [`830853`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=830853) (Google North America Inc.) | Priority Lane | [Compare](https://cellularindex.com/carriers/googlefi) |
| **H2O Wireless** | Independent MVNO | AT&T 5G / 5G+ | [`828716`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828716) (Puretalk Holdings, LLC) | Unstated / Standard | [Compare](https://cellularindex.com/carriers/h2owireless) |
| **Helium Mobile** | Independent MVNO | T-Mobile 5G / LTE | [`836037`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=836037) (Nova Labs, Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/helium) |
| **Lyca Mobile** | Independent MVNO | T-Mobile 5G / LTE | [`829772`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=829772) (Lycamobile USA Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/lycamobile) |
| **Metro by T-Mobile** | Wholly Owned by T-Mobile | T-Mobile 5G UC | [`822060`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822060) (T-Mobile USA, Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/metro) |
| **Mint Mobile** | Wholly Owned by T-Mobile | T-Mobile 5G UC | [`833246`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=833246) (Mint Mobile, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/mint) |
| **MobileX** | Independent MVNO | Verizon 5G / 5G UWB | [`834880`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=834880) (Mobile X Global, Inc.) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/mobilex) |
| **Optimum Mobile** | Altice USA (Cable MVNO) | T-Mobile 5G | [`832842`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=832842) (CSC Wireless, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/optimum) |
| **PureTalk** | Independent MVNO | AT&T 5G / 5G+ | [`828716`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828716) (Puretalk Holdings, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/puretalk) |
| **Red Pocket Mobile** | Independent MVNO | Multi-Network (VZW / ATT / TMO) | [`828261`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828261) (Red Pocket Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/redpocket) |
| **Simple Mobile** | Wholly Owned by Verizon | Verizon 5G UWB | [`822144`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822144) (VERIZON VALUE, INC.) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/simplemobile) |
| **Spectrum Mobile** | Charter Communications (Cable MVNO) | Verizon 5G UWB | [`832346`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=832346) (Charter Communications Operating, LLC (Parent)) | Express Lane, Priority Lane | [Compare](https://cellularindex.com/carriers/spectrum) |
| **Straight Talk Wireless** | Wholly Owned by Verizon | Verizon 5G UWB | [`822144`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822144) (VERIZON VALUE, INC.) | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/straighttalk) |
| **T-Mobile** | Facilities-Based MNO (Direct) | T-Mobile 5G UC | [`822060`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822060) (T-Mobile USA, Inc.) | Express Lane (Uncapped), Priority Lane (50GB) | [Compare](https://cellularindex.com/carriers/tmobile) |
| **T-Mobile Prepaid** | Facilities-Based MNO (Direct) | T-Mobile 5G UC | [`822060`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822060) (T-Mobile USA, Inc.) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/tmobileprepaid) |
| **Tello Mobile** | Independent MVNO | T-Mobile 5G | [`830873`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=830873) (Tello, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/tello) |
| **TextNow Wireless** | Independent MVNO | T-Mobile 5G / LTE | [`830109`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=830109) (Enflick, Inc.) | Standard Lane | [Compare](https://cellularindex.com/carriers/textnow) |
| **Ting Mobile** | Independent MVNO | T-Mobile 5G / LTE | [`828953`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=828953) (Ting, Inc.) | Unstated / Standard | [Compare](https://cellularindex.com/carriers/ting) |
| **Total Wireless** | Wholly Owned by Verizon | Verizon 5G UWB | [`822144`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822144) (VERIZON VALUE, INC.) | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/totalwireless) |
| **Tracfone Wireless** | Wholly Owned by Verizon | Verizon 5G | [`822144`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=822144) (VERIZON VALUE, INC.) | Standard Lane | [Compare](https://cellularindex.com/carriers/tracfone) |
| **Twigby Mobile** | Independent MVNO | Verizon 5G / LTE | [`833085`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=833085) (STX Group, LLC) | Unstated / Standard | [Compare](https://cellularindex.com/carriers/twigby) |
| **Ultra Mobile** | Wholly Owned by T-Mobile | T-Mobile 5G / 5G UC | [`829369`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=829369) (UVNV, LLC) | Standard Lane | [Compare](https://cellularindex.com/carriers/ultramobile) |
| **US Mobile** | Independent MVNO | Multi-Network (VZW / ATT / TMO) | [`830431`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=830431) (US Mobile, Inc.) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/usmobile) |
| **Verizon Prepaid** | Facilities-Based MNO (Direct) | Verizon 5G UWB | [`803807`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=803807) (Verizon Wireless fka Cellco Partnership) | Priority & Standard, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/verizonprepaid) |
| **Verizon Wireless** | Facilities-Based MNO (Direct) | Verizon 5G UWB | [`803807`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=803807) (Verizon Wireless fka Cellco Partnership) | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/verizon) |
| **Visible by Verizon** | Wholly Owned by Verizon | Verizon 5G UWB | [`832850`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=832850) (Visible Service LLC) | Priority & Standard, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/visible) |
| **Xfinity Mobile** | Comcast (Cable MVNO) | Verizon 5G UWB | [`832043`](https://apps.fcc.gov/cgb/form499/499detail.cfm?FilerNum=832043) (Comcast OTR1, LLC) | Express Lane, Priority Lane | [Compare](https://cellularindex.com/carriers/xfinity) |

---

## Canada Carriers & MVNOs (20)

| Carrier | Ownership / Parent | Host Network | Observed Speed / Priority Tiers | Live Plans |
| :--- | :--- | :--- | :--- | :--- |
| **Bell Mobility** | Facilities-Based MNO (Direct) | Bell 5G+ (Up to 2 Gbps) | 5G Fast, 5G+ Express | [Compare](https://cellularindex.com/ca/carriers/bell) |
| **Chatr Mobile** | Wholly Owned by Rogers | Rogers LTE | 4G Standard, Voice Only | [Compare](https://cellularindex.com/ca/carriers/chatr) |
| **Eastlink Mobile** | Regional Facilities-Based MNO | Eastlink 5G + Extended | 5G Fast, Voice Only | [Compare](https://cellularindex.com/ca/carriers/eastlink) |
| **Fido Solutions** | Wholly Owned by Rogers | Rogers 5G / LTE | 4G Standard, 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/fido) |
| **Fizz Mobile** | Quebecor Inc. | Fizz / Videotron / Freedom EXT | 4G Standard, 5G Fast, Voice Only | [Compare](https://cellularindex.com/ca/carriers/fizz) |
| **Freedom Mobile** | Quebecor Inc. | Freedom 5G+ + Nationwide | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/freedom) |
| **ICE Wireless** | Regional Facilities-Based MNO | ICE LTE + Extended | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/ice) |
| **Koodo Mobile** | Wholly Owned by TELUS | TELUS 5G / LTE | 4G Standard, 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/koodo) |
| **Lucky Mobile** | Wholly Owned by Bell | Bell LTE | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/luckymobile) |
| **Lüm Mobile** | Wholly Owned by SaskTel | SaskTel 5G + National | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/lum) |
| **No Name Mobile** | Loblaw Companies (Bell Network) | Bell LTE | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/nonamemobile) |
| **PC Mobile** | Loblaw Companies (Bell Network) | Bell 5G | 4G Standard, 5G Fast | [Compare](https://cellularindex.com/ca/carriers/pcmobile) |
| **PhoneBox** | Independent MVNO | TELUS / Bell 5G | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/phonebox) |
| **Public Mobile** | Wholly Owned by TELUS | TELUS 5G | 4G Standard, 5G Fast | [Compare](https://cellularindex.com/ca/carriers/publicmobile) |
| **Rogers Wireless** | Facilities-Based MNO (Direct) | Rogers 5G+ (Up to 2 Gbps) | 5G+ Express | [Compare](https://cellularindex.com/ca/carriers/rogers) |
| **SaskTel Wireless** | Regional Facilities-Based MNO | SaskTel 5G + National | 4G Standard, 5G Fast, 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/sasktel) |
| **Tbaytel Mobility** | Regional Facilities-Based MNO | Tbaytel 5G + Rogers | 4G Standard, 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/tbaytel) |
| **TELUS Mobility** | Facilities-Based MNO (Direct) | TELUS 5G+ (Up to 2 Gbps) | 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/telus) |
| **Videotron** | Regional Facilities-Based MNO | Videotron 5G+ + Partner | 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/videotron) |
| **Virgin Plus** | Wholly Owned by Bell | Bell 5G / LTE | 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/virginplus) |

---

## Attribution & License

This dataset is published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You are free to copy, share, and adapt `data/carriers.json` and `data/carriers.csv` for any purpose (including articles, research, and apps) with attribution linking back to [CellularIndex](https://cellularindex.com).
