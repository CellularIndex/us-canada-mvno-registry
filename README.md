# US & Canada Mobile Carrier & MVNO Registry

Open, machine-readable reference dataset of **37 US** and **20 Canadian** mobile network operators (MNOs), flanker brands, cable MVNOs, and independent MVNOs.

Maintained by **[CellularIndex](https://cellularindex.com)** (last updated `2026-12-29`).

For live plan pricing, multi-line discounts, hotspot caps, throttle speeds, and ZIP-code after-tax totals, use the live interactive tools:
- **US Plan Matrix & Value Map:** [cellularindex.com](https://cellularindex.com)
- **Canada Plan Matrix:** [cellularindex.com/ca](https://cellularindex.com/ca/)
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
| `category` | Operator classification (Postpaid MNO, Flanker Brand, Cable MVNO, Independent MVNO, Regional MNO, etc.) |
| `host_network` | Underlying nationwide or regional wireless host network(s) |
| `priority_tiers` | Network priority or speed tiers observed across the carrier's current plan lineup |
| `official_plans_url` | Official carrier plans landing page |
| `cellularindex_url` | Live CellularIndex plan comparison page |

---

## United States Carriers & MVNOs (37)

| Carrier | Category / Type | Host Network | Observed Priority / Speed Tiers | Live Plans |
| :--- | :--- | :--- | :--- | :--- |
| **AirVoice Wireless** | Independent Budget MVNO | AT&T 5G / LTE | Standard Lane | [Compare](https://cellularindex.com/carriers/airvoice) |
| **Appalachian Wireless** | Regional MNO (Postpaid & Prepaid) | Appalachian 5G / LRA | Economy Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/appalachian) |
| **AT&T Prepaid** | Direct Carrier Brand | AT&T 5G / 5G+ | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/attprepaid) |
| **AT&T Wireless** | Postpaid MNO | AT&T 5G+ | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/att) |
| **Boost Mobile** | Hybrid MNO / MVNO | Hybrid MNO (AT&T / T-Mobile) | Standard Lane | [Compare](https://cellularindex.com/carriers/boost) |
| **C Spire** | Postpaid RNO | C Spire 5G / Roaming | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/cspire) |
| **C Spire Prepaid** | Prepaid RNO | C Spire 5G Native + Roaming | UNL | [Compare](https://cellularindex.com/carriers/cspireprepaid) |
| **Consumer Cellular** | Senior-Focused Postpaid MVNO | AT&T 5G / LTE | Standard Lane | [Compare](https://cellularindex.com/carriers/consumercellular) |
| **Cricket Wireless** | AT&T Prepaid MVNO | AT&T 5G / 5G+ | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/cricket) |
| **Gen Mobile** | Independent Budget MVNO | T-Mobile 5G / LTE | Unstated / Standard | [Compare](https://cellularindex.com/carriers/genmobile) |
| **Google Fi Wireless** | Technology MVNO | T-Mobile 5G UC | Priority Lane | [Compare](https://cellularindex.com/carriers/googlefi) |
| **H2O Wireless** | Independent Budget MVNO | AT&T 5G / 5G+ | Unstated / Standard | [Compare](https://cellularindex.com/carriers/h2owireless) |
| **Helium Mobile** | Decentralized & Digital MVNO | T-Mobile Native (5G/LTE) + Helium CBRS | Standard Lane | [Compare](https://cellularindex.com/carriers/helium) |
| **Lyca Mobile** | Prepaid MVNO | T-Mobile 5G | Standard Lane | [Compare](https://cellularindex.com/carriers/lycamobile) |
| **Metro by T-Mobile** | Prepaid MVNO | T-Mobile 5G UC | Standard Lane | [Compare](https://cellularindex.com/carriers/metro) |
| **Mint Mobile** | Prepaid MVNO | T-Mobile 5G UC | Standard Lane | [Compare](https://cellularindex.com/carriers/mint) |
| **MobileX** | Digital & Retail MVNO | Verizon 5G / 5G UWB | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/mobilex) |
| **Optimum Mobile** | Cable MVNO (Optimum Broadband Required) | T-Mobile 5G | Standard Lane | [Compare](https://cellularindex.com/carriers/optimum) |
| **PureTalk** | Senior & Military AT&T MVNO | AT&T 5G / 5G+ | Standard Lane | [Compare](https://cellularindex.com/carriers/puretalk) |
| **Red Pocket Mobile** | Multi-Network Prepaid MVNO | Multi-Network (VZW / ATT / TMO) | Standard Lane | [Compare](https://cellularindex.com/carriers/redpocket) |
| **Simple Mobile** | Verizon Prepaid Flanker | Verizon 5G UWB | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/simplemobile) |
| **Spectrum Mobile** | Cable MVNO (Spectrum Internet Required) | Verizon 5G UWB | Express Lane, Priority Lane | [Compare](https://cellularindex.com/carriers/spectrum) |
| **Straight Talk Wireless** | Prepaid MVNO / Retail Flanker | Verizon 5G UWB | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/straighttalk) |
| **T-Mobile** | Postpaid MNO | T-Mobile 5G UC | Express Lane (Uncapped), Priority Lane (50GB) | [Compare](https://cellularindex.com/carriers/tmobile) |
| **T-Mobile Prepaid** | Direct Carrier Brand | T-Mobile 5G UC | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/tmobileprepaid) |
| **Tello Mobile** | Prepaid MVNO / Custom Plans | T-Mobile 5G | Standard Lane | [Compare](https://cellularindex.com/carriers/tello) |
| **TextNow Wireless** | Independent Digital MVNO | T-Mobile 5G | Standard Lane | [Compare](https://cellularindex.com/carriers/textnow) |
| **Ting Mobile** | Independent Budget MVNO | T-Mobile 5G / LTE | Unstated / Standard | [Compare](https://cellularindex.com/carriers/ting) |
| **Total Wireless** | Prepaid MVNO / Flanker | Verizon 5G UWB | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/totalwireless) |
| **Tracfone Wireless** | Direct Carrier Brand | Verizon 5G | Standard Lane | [Compare](https://cellularindex.com/carriers/tracfone) |
| **Twigby Mobile** | Independent Budget MVNO | Verizon 5G / LTE | Unstated / Standard | [Compare](https://cellularindex.com/carriers/twigby) |
| **Ultra Mobile** | Multi-Month / Prepaid MVNO | T-Mobile 5G / 5G UC | Standard Lane | [Compare](https://cellularindex.com/carriers/ultramobile) |
| **US Mobile** | Prepaid MVNO | Multi-Network (VZW / ATT / TMO) | Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/usmobile) |
| **Verizon Prepaid** | Direct MNO | Verizon 5G UWB | Priority & Standard, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/verizonprepaid) |
| **Verizon Wireless** | Postpaid MNO | Verizon 5G UWB | Express Lane, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/verizon) |
| **Visible by Verizon** | Prepaid MVNO | Verizon 5G UWB | Priority & Standard, Priority Lane, Standard Lane | [Compare](https://cellularindex.com/carriers/visible) |
| **Xfinity Mobile** | Cable MVNO (Xfinity Internet Required) | Verizon 5G UWB | Express Lane, Priority Lane | [Compare](https://cellularindex.com/carriers/xfinity) |

---

## Canada Carriers & MVNOs (20)

| Carrier | Category / Type | Host Network | Observed Priority / Speed Tiers | Live Plans |
| :--- | :--- | :--- | :--- | :--- |
| **Bell Mobility** | Postpaid MNO (CA) | Bell 5G+ (Up to 2 Gbps) | 5G Fast, 5G+ Express | [Compare](https://cellularindex.com/ca/carriers/bell) |
| **Chatr Mobile** | Rogers Value Prepaid (CA) | Rogers 4G LTE | 4G Standard, Voice Only | [Compare](https://cellularindex.com/ca/carriers/chatr) |
| **Eastlink Mobile** | Regional MNO (Atlantic & ON) | Eastlink 5G + Extended Coverage | 5G Fast, Voice Only | [Compare](https://cellularindex.com/ca/carriers/eastlink) |
| **Fido Solutions** | Rogers Flanker Brand (CA) | Rogers 5G & 4G LTE (Up to 1 Gbps) | 4G Standard, 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/fido) |
| **Fizz Mobile** | Digital Challenger (Quebecor) | Fizz / Videotron / Freedom EXT | 4G Standard, 5G Fast, Voice Only | [Compare](https://cellularindex.com/ca/carriers/fizz) |
| **Freedom Mobile** | Hybrid MNO (CA) | Freedom 5G+ & Nationwide | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/freedom) |
| **ICE Wireless** | Northern MNO (YT, NT, NU, Northern QC) | ICE LTE + Extended | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/ice) |
| **Koodo Mobile** | TELUS Flanker Brand (CA) | TELUS 5G / 4G LTE | 4G Standard, 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/koodo) |
| **Lucky Mobile** | Bell Value Prepaid (CA) | Bell 4G LTE (Up to 150 Mbps) | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/luckymobile) |
| **Lüm Mobile** | Digital Prepaid (SaskTel) | SaskTel 5G + National Roaming | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/lum) |
| **No Name Mobile** | Ultra-Budget Prepaid (Bell Network) | Bell LTE | 4G Standard | [Compare](https://cellularindex.com/ca/carriers/nonamemobile) |
| **PC Mobile** | Retail MVNO (Bell Network) | Bell 5G | 4G Standard, 5G Fast | [Compare](https://cellularindex.com/ca/carriers/pcmobile) |
| **PhoneBox** | Student / Newcomer MVNO (TELUS / Bell) | TELUS / Bell 5G | 5G Fast | [Compare](https://cellularindex.com/ca/carriers/phonebox) |
| **Public Mobile** | TELUS Digital Brand (CA) | TELUS 5G & 4G LTE | 4G Standard, 5G Fast | [Compare](https://cellularindex.com/ca/carriers/publicmobile) |
| **Rogers Wireless** | Postpaid MNO (CA) | Rogers 5G+ (Up to 2 Gbps) | 5G+ Express | [Compare](https://cellularindex.com/ca/carriers/rogers) |
| **SaskTel Wireless** | Provincial Crown MNO (SK) | SaskTel 5G+ & National Roaming | 4G Standard, 5G Fast, 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/sasktel) |
| **Tbaytel Mobility** | Regional MNO (Northern ON) | Tbaytel 5G + Rogers | 4G Standard, 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/tbaytel) |
| **TELUS Mobility** | Postpaid MNO (CA) | TELUS 5G+ (Up to 2 Gbps) | 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/telus) |
| **Videotron Mobile** | Quebecor Regional MNO (CA) | Videotron 5G+ & Partner Networks | 5G+ Express, Voice Only | [Compare](https://cellularindex.com/ca/carriers/videotron) |
| **Virgin Plus** | Bell Flanker Brand (CA) | Bell 5G & 4G LTE (Up to 1 Gbps) | 5G Fast, Economy (3 Mbps), Voice Only | [Compare](https://cellularindex.com/ca/carriers/virginplus) |

---

## Attribution & License

This dataset is published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You are free to copy, share, and adapt `data/carriers.json` and `data/carriers.csv` for any purpose (including articles, research, and apps) with attribution linking back to [CellularIndex](https://cellularindex.com).
