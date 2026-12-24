# LNG Academy: Data Sources, Assumptions and Corrections

This file lists where the figures in LNG Academy come from, which numbers are classroom assumptions, and what was corrected in December 2026.

Each figure has one of four labels:

- **Published figure**: checked against the source named.
- **Conversion factor**: a standard industry factor. Factors differ slightly between publishers because they assume different gas compositions and reference conditions.
- **Teaching estimate**: a rounded industry rule of thumb used for discussion. It has not been checked against a single published source and should not be used for project decisions.
- **Illustrative scenario**: an invented classroom case (for example "You are the Energy Minister").

## 1. Conversion factors

| Quantity | Value used | Source |
|---|---|---|
| Energy in 1 m³ of LNG | 24.02 MMBtu | GIIGNL / IGU LNG conversion table, as reproduced in [Floating LNG Terminal Finland, Annex 13](https://gasgrid.fi/wp-content/uploads/Annex-13-Conversion-table-2.pdf) |
| 1 tonne of LNG | 2.222 m³ LNG; 1,300 Nm³ gas; 53.38 MMBtu | Same GIIGNL / IGU table |
| 1 tonne of LNG (price conversions) | 52 MMBtu | [S&P Global Platts conversion note](https://www.spglobal.com/commodity-insights/en/pricing-benchmarks/our-methodology/subscriber-notes/022924-platts-clarifies-conversion-factor-of-japan-customs-cleared-lng-value) |
| 1 tonne of LNG (India) | 1,314 SCM of gas, so 1 MMT = 1,314 MMSCM; 1 MMTPA = 3.60 MMSCMD | PPAC factors, reprinted by [Bharat Petroleum](https://www.bharatpetroleum.in/images/files/Natural%20Gas%20onversions.pdf) |
| 1 MMTPA of LNG | about 48 BCF of gas a year (0.13 BCF/day) | ESMAP / World Bank, [Harnessing African Natural Gas](https://www.gsb.uct.ac.za/files/HarnessingAfricanGasFINAL.pdf), conversion table |
| Liquid to gas volume | about 1:600 | GIIGNL / IGU table gives 585 Nm³ gas per m³ LNG at 0 °C; about 600 at 15 °C |
| Methane boiling point | −161.5 °C at 1 atm | [NIST Chemistry WebBook, methane](https://webbook.nist.gov/cgi/cbook.cgi?ID=C74828) |

## 2. Published figures used in the modules

| Module | Figure | Source |
|---|---|---|
| 2 | Ras Laffan: 14 trains, 77 MTPA, mega trains of 7.8 MTPA | [QatarEnergy LNG](https://www.qatarenergylng.qa/english/aboutus) |
| 2 | Freeport LNG uses Air Products' AP-C3MR process | [Hydrocarbon Engineering, 2015](https://www.hydrocarbonengineering.com/gas-processing/25062015/Freeport-LNG-selects-Air-Products-technology-988) |
| 3 | West African Gas Pipeline: 678 km, estimated cost US$590 million | [World Bank progress report](https://documents1.worldbank.org/curated/en/486431468002989070/pdf/891640INVR0P08080Box385271B00OUO090.pdf) |
| 4 | Q-Max 266,000 m³; Q-Flex about 210,000–216,000 m³ | [Panama Canal Authority, 2019](https://pancanal.com/en/panama-canal-welcomes-first-q-flex-lng-tanker/) |
| 4 | Q-Flex (50 m beam) can transit the expanded Panama Canal (beam limit 51.25 m since 2018); Q-Max cannot | Panama Canal Authority, same release |
| 4 | Ghana's Tema LNG terminal: floating regasification unit (Torman) and separate floating storage vessel (Vasant), about 1.7 MTPA | [Enerdata](https://www.enerdata.net/publications/daily-energy-news/tema-lng-receives-fru-its-17-mtyear-lng-import-project-ghana.html); [S&P Global, 2021](https://www.spglobal.com/energy/en/news-research/latest-news/lng/081121-first-lng-cargo-to-ghana-set-for-october-after-covid-related-delay) |
| 5 | US export pricing: 115% of Henry Hub plus a liquefaction fee of about $2.80–3.50/MMBtu | [EIA](https://www.eia.gov/todayinenergy/detail.php?id=67224); [Cheniere SPA filing](https://lngir.cheniere.com/sec-filings/all-sec-filings/content/0000003570-14-000153/0000003570-14-000153.pdf); [Argus Media](https://www.argusmedia.com/en/news-and-insights/latest-market-news/2762492-us-lng-margins-tighten-on-higher-henry-hub-prices) |
| 7 | Israel: about 60% of gas reserved for domestic use, exports capped at about 40% (2013 cabinet decision) | [Jerusalem Post, 2013](https://www.jpost.com/jerusalem-report/israel/whose-gas-is-it-319396) |
| 7 | Western Australia: LNG exporters reserve gas equal to 15% of LNG production | [Government of Western Australia](https://www.wa.gov.au/government/wa-domestic-gas-policy) |
| 8 | Mozambique about 148 TCF and Tanzania about 57 TCF of discovered gas | [S&P Global](https://www.spglobal.com/energy/en/research-analytics/is-floating-lng-the-key-to-unlocking-the-rovuma-basin-potential); [Club of Mozambique, citing Tanzania's regulator](https://clubofmozambique.com/news/tanzania-announces-first-gas-discovery-in-more-than-10-years/) |
| 8 | Power Africa Gas Roadmap: up to 16,000 MW of additional gas-fired generation by 2030 | [USAID Power Africa Gas Roadmap](https://www.usaid.gov/sites/default/files/2022-05/Power_Africa_Gas_Roadmap_2030.pdf) |

## 3. Simulation models and assumptions

### Pipeline flow (Module 3)

Flow is calculated with the **Weymouth equation** (US field units):

Q = 433.5 × E × (Tb / Pb) × [(P1² − P2²) / (G × Tf × L × Z)]^0.5 × D^2.667

Assumptions: compressor stations every 120 km, each restoring a pressure ratio of 1.4 (so P2 = P1 / 1.4); gas specific gravity 0.6; flowing temperature 60 °F; Z = 0.9; pipeline efficiency 0.92; inside diameter = nominal size minus 1 inch. Velocity is the actual gas velocity at inlet pressure.
Reference: E. Shashi Menon, *Gas Pipeline Hydraulics*, CRC Press, 2005.
These outputs are for teaching. They are not a pipeline design.

### Shipping charter cost (Module 4)

- Cargo energy = carrier capacity (m³) × 24.02 MMBtu/m³.
- Ship speed about 17.5 knots (420 nautical miles a day).
- Round trip = laden leg + ballast leg + about 2 days in port.
- Charter cost per MMBtu = day rate × round-trip days ÷ cargo energy. Fuel, canal fees, port charges and boil-off are **not** included.
- Newbuild breakeven of $80,000–100,000/day and the 2016–2018 low spot rates: **teaching estimates**.

### Oil-indexed price and netback (Module 5)

- Price formula: P = α × JCC + β. Slope (α), JCC and β are classroom inputs.
- The formula price is treated as a **DES (delivered ex-ship)** price. Wellhead netback = DES price − shipping − liquefaction − processing ($0.25/MMBtu, a teaching estimate). Regasification is paid by the buyer after delivery, so it is not deducted.
- Ceiling ($18) and floor ($4) are a simplified S-curve. Real S-curves reduce the slope beyond a threshold; they do not fix the price.
- Slope question: 3 MTPA × 52 MMBtu/t = about 156 million MMBtu a year.

### Gas supply and power demand (Module 8)

- LNG imports: 1 MTPA = 48 BCF a year (ESMAP / World Bank).
- Power demand: 1 GW of combined-cycle gas generation at full load uses about 0.16 BCF/day (heat rate about 7,000 Btu/kWh; 1,037 Btu per cubic foot). An open-cycle plant would use more, about 0.24 BCF/day.

## 4. Teaching estimates

These are rounded industry rules of thumb used for discussion:

- Liquefaction train sizes of 3.5–7.8 MTPA; 2–7 trains per plant.
- Liquefaction plant cost of $10–30 billion; EPC cost of $1,500–2,500 per tonne of annual capacity.
- FEED of 12–18 months and $40–80 million; cost estimate accuracy of ±15–25% at FEED.
- FSRU deployment in 12–18 months at $150–300 million, against 4–5 years and $500 million–$1 billion+ for an onshore terminal.
- Take-or-pay at 80–90% of ACQ; price reviews every 3–5 years.
- Boil-off of about 0.05–0.15% of cargo a day.
- Reserves of about 8 TCF to support one 5 MTPA train for 20 years. Arithmetic: 5 MTPA × 20 years × 48 BCF = 4.8 TCF of feed gas, plus plant fuel and shrinkage, plus a margin for reserve uncertainty and field decline.

## 5. Illustrative scenarios

The decision games (the Energy Minister case, the 8 BCF/day field, Ghana's blackout cost of $2 million a day and the $300 million budget) are invented classroom cases. They use realistic orders of magnitude but are not reported figures.

## 6. Corrections made in December 2026

| Where | Before | After |
|---|---|---|
| Module 2 | Freeport LNG listed as using the Cascade process | Freeport uses AP-C3MR; Corpus Christi named as a Cascade example |
| Module 4 | Q-Max and Q-Flex both "too large for the Panama Canal" | Only Q-Max is too wide; Q-Flex has transited since 2019 |
| Module 4 | Ghana's FSRU named as "Golar Spirit" | Tema LNG: floating regasification unit (Torman) plus floating storage (Vasant) |
| Module 4 simulation | Cargo energy overstated by about 45%; one-way voyage only | Cargo from 24.02 MMBtu/m³; round trip counted |
| Module 3 simulation | Flow and velocity from arbitrary multipliers; velocity rose with pressure | Weymouth equation with stated assumptions |
| Module 5 | US contracts "Henry Hub + $2.50–3.50" | 115% of Henry Hub plus a fee of about $2.80–3.50 |
| Module 5 simulation | Regasification deducted from the seller's netback; price labelled "FOB destination" | Price labelled DES; regasification not deducted |
| Module 5 question | 3 MTPA taken as 148 million MMBtu | 156 million MMBtu (52 MMBtu/t) |
| Module 7 | "Egypt mandates 30% domestic allocation" | Removed; no published source found |
| Module 8 | Mozambique and Tanzania "over 250 TCF … enough for the EU for 15 years" | About 200 TCF, with sources |
| Module 8 | 1 GW of gas power needs 0.5 BCF/day | About 0.16 BCF/day |
| Module 8 simulation | 1 MTPA of LNG counted as 1 BCF/day | 1 MTPA = 0.13 BCF/day |
| Module 8 | Power Africa "30,000 MW needs 5.5 BCF/day" | Gas Roadmap target of up to 16,000 MW gas-fired generation |
| Final assessment | Q-Max cargo "9.4 billion cubic feet" of gas | About 5.5 billion cubic feet |

## Report an error

If you find a figure that does not match its source, open an issue in this repository or email rahulsharma.rs1988@gmail.com.
