# Cyprus vs. Greece/EU Landed Parapharmacy & Wellness Price Index

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25443047.svg)](https://doi.org/10.5281/zenodo.25443047)

**Canonical live index & methodology:** [https://pricewatch.cy/en/price-index](https://pricewatch.cy/en/price-index) (also available in [Ελληνικά](https://pricewatch.cy/el/price-index) and [Русский](https://pricewatch.cy/ru/price-index)).

**Mirrors & Archival:** [Zenodo (Concept DOI `10.5281/zenodo.25443047`)](https://doi.org/10.5281/zenodo.25443047) · [Kaggle Dataset](https://www.kaggle.com/datasets/pricewatchcy/cyprus-vs-greeceeu-landed-price-index)

This repository publishes monthly, neutral, **cohort-level** open-data snapshots produced by **Pricewatch (`pricewatch.cy`)**, measuring EUR landed-cost differences between Cyprus domestic online stores and Greece / intra-EU retailers shipping to Cyprus.

## Scope & Neutrality
- **Aggregated regional cohorts only:** Zero individual merchant names, zero raw SKU price lists, and zero personal data.
- **Exact product matching:** Computed across GS1 EAN-13 matched, in-stock non-prescription parapharmacy, dermocosmetics, sunscreens, vitamins/supplements, sports nutrition, fragrances, baby care, and salon haircare products (`methodology_version: v1.0`).
- **True Cyprus landed cost:** Includes verified Cyprus delivery rates (BOX NOW lockers, local pickup, and courier shipping, plus applicable dangerous-goods/air restrictions).

## Files in Each Monthly Snapshot (`snapshots/YYYY-MM/`)

### 1. `cyprus-eu-landed-price-index-YYYY-MM.csv`
Category-level and overall Cyprus vs. Greece/EU landed spread metrics:
`month`, `category`, `matched_skus`, `active_stores_cy`, `active_stores_greu`, `median_cy_vs_greu_shelf_gap_pct`, `median_cy_vs_greu_landed_spread_1item_pct`, `mean_cy_vs_greu_landed_spread_1item_pct`, `median_cy_vs_greu_landed_spread_3item_pct`, `mean_cy_vs_greu_landed_spread_3item_pct`, `pct_cheaper_greu_after_shipping_1item`, `pct_cheaper_greu_after_shipping_3item`, `mom_landed_price_change_jevons_pct`, `methodology_version`.

### 2. `reference-baskets-YYYY-MM.csv`
Standardized 4-item reference basket totals comparing best single Cyprus store, best single Greece/EU store, and optimal multi-store split-cart total:
`month`, `basket_profile`, `item_count`, `local_cy_best_total_eur`, `single_greu_best_total_eur`, `split_cart_optimal_total_eur`, `savings_vs_local_cy_eur`, `savings_vs_local_cy_pct`, `split_cart_bonus_vs_single_store_eur`.

## License & Citation
Released under **CC BY 4.0** (`LICENSE`). Attribution:
> Pricewatch Cyprus (2026). *Cyprus vs. Greece/EU Landed Parapharmacy & Wellness Price Index*. https://pricewatch.cy/en/price-index

Contact: `hello@pricewatch.cy`
