# Vietnam Customs Trade, Agricultural Exports & FTA Reference Open Dataset (2009–2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25617814.svg)](https://doi.org/10.5281/zenodo.25617814)  
[![Interactive Portal](https://img.shields.io/badge/Portal-trade.vncommex.com-1B5E20.svg)](https://trade.vncommex.com/)
[![HS & FTA Lookup](https://img.shields.io/badge/Tool-HS_Code_%26_FTA_Lookup-0D47A1.svg)](https://vncommex.com/hs-code-fta-lookup/)

Curated multi-year structured datasets on Vietnam's merchandise exports, imports, bilateral partner flows, provincial trade balances, transport mode splits, and agricultural 6-digit HS Code / Free Trade Agreement (FTA) tariff schedules, compiled and maintained by **VNCOMMEX Trade Intelligence**.

- **Interactive Customs Data Explorer:** [https://trade.vncommex.com/](https://trade.vncommex.com/)
- **Interactive HS Code & FTA Tariff Lookup (EN / VI / ZH):** [https://vncommex.com/hs-code-fta-lookup/](https://vncommex.com/hs-code-fta-lookup/)
- **Sector Research & Market Reports:** [https://vncommex.com/publication/](https://vncommex.com/publication/)

---

## Files Included (`data/`)

| File | Rows | Temporal Coverage | Primary Keys & Grain |
|---|---:|---|---|
| `data/vietnam_bilateral_trade_by_country_year.csv` | 1,416 | 2009–2026 (2026 YTD Nov) | `(year, partner_country)` — Annual bilateral export, import, total trade & balance (USD) |
| `data/vietnam_export_commodities_by_year.csv` | 1,229 | 2009–2026 (2026 YTD Nov) | `(year, commodity_vi)` — Annual export & import turnover by official Vietnam Customs product group (USD) |
| `data/vietnam_provincial_trade_summary_by_year.csv` | 824 | 2013–2026 (2026 YTD Nov) | `(year, province)` — Provincial export, import & trade balance (USD), paired with `months_reported` |
| `data/vietnam_trade_by_transport_mode_quarter.csv` | 208 | 2018-Q1 – 2026-Q2 | `(quarter, trade_flow, transport_mode_vi)` — Quarterly trade value by transport mode (sea, air, road, rail, other) |
| `data/vietnam_agri_hs_codes_fta_reference.csv` | 27 | Current 2026 Schedules | `(hs_code_6digit, category)` — Agricultural, spice, wood & textile 6-digit HS codes, EVFTA/ACFTA/CPTPP/RCEP/US tariffs & quarantine rules |

---

## Methodology & Coverage Notes

1. **Source Data:** Aggregated from official Vietnam Customs (*Tổng cục Hải quan*) monthly statistical bulletins ingested via the VNCOMMEX automated ETL pipeline.
2. **Annual Completeness (`months_covered`):** In the country and commodity series derived from `overview.csv`, `2009–2010` and `2012–2025` reflect full 12-month coverage; `2011` covers 10 reported months and `2026` covers 11 months (Jan–Nov). Always check `months_covered` before computing YoY growth rates for partial years.
3. **Provincial Reporting (`months_reported`):** Provincial bulletins omit occasional monthly tables in certain years; the `months_reported` column records the exact count of monthly bulletins summed for that `(year, province)` observation.
4. **Commodity Naming:** Official customs group labels in `vietnam_export_commodities_by_year.csv` preserve original Vietnamese taxonomy (`Cà phê`, `Hạt điều`, `Hàng rau quả`, `Hàng thủy sản`, `Gỗ và sản phẩm gỗ`, etc.) for exact reproducibility against source bulletins. Use `vietnam_agri_hs_codes_fta_reference.csv` or the online [HS Code & FTA Lookup](https://vncommex.com/hs-code-fta-lookup/) for trilingual (EN / VI / ZH) HS-6 mapping and FTA compliance rules.

---

## Quick Start (Python / Pandas)

```python
import pandas as pd

bilateral = pd.read_csv("data/vietnam_bilateral_trade_by_country_year.csv")
top_2025 = bilateral[bilateral["year"] == 2025].nlargest(10, "export_usd")
print(top_2025[["partner_country", "export_usd", "import_usd", "trade_balance_usd"]])

hs_ref = pd.read_csv("data/vietnam_agri_hs_codes_fta_reference.csv")
print(hs_ref[["hs_code_6digit", "commodity_en", "evfta_eu_rate", "acfta_form_e_china_rate"]].head())
```

---

## Citation

If you use these datasets in academic papers, market reports, or software applications, please cite:

```bibtex
@dataset{vncommex_customs_open_data_2026,
  author       = {{VNCOMMEX Trade Intelligence}},
  title        = {Vietnam Customs Trade, Agricultural Exports \& FTA Reference Open Dataset (2009--2026)},
  year         = {2026},
  publisher    = {VNCOMMEX},
  url          = {https://vncommex.com/},
  note         = {Data Explorer: https://trade.vncommex.com/ | HS/FTA Tool: https://vncommex.com/hs-code-fta-lookup/}
}
```

---

## Publisher & License

- **Publisher:** VNCOMMEX Co., Ltd.
- **Address:** 127B Le Van Duyet, Binh Thanh District, Ho Chi Minh City, Vietnam
- **Contact:** [info@vncommex.com](mailto:info@vncommex.com) · [https://vncommex.com/](https://vncommex.com/)
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](LICENSE)). Attribution with link to `https://vncommex.com/` is required for commercial and non-commercial reuse.
