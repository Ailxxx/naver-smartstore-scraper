# Naver SmartStore Scraper & BrandStore Inventory / Price Monitoring API — KorDataFeed

[![Portal](https://img.shields.io/badge/Live_4--Table_Terminal-kordatafeed.com-0ea5e9?style=flat-square)](https://kordatafeed.com)
[![Schema](https://img.shields.io/badge/102--Field_Schema-Option_Stock_%26_NPay-10b981?style=flat-square)](https://kordatafeed.com/schema.html)

Production alternative to building a custom **Naver SmartStore scraper** (`smartstore.naver.com`) or **Naver BrandStore crawler** (`brand.naver.com`). **[KorDataFeed](https://kordatafeed.com)** continuously indexes **250,000+ active Korean merchants** and **50,000,000+ SKUs**, delivering option-level remaining stock, 1-KRW NPay loyalty rebate net prices, search ad share, and verified purchase velocity.

---

## Core SmartStore & BrandStore Telemetry Modules (102 Standardized Columns)

1. **SKU Detail & Child-Option Inventory (`30 Columns`)** — `total_sku_stock_qty`, color/size option stock JSON (`variants_stock_breakdown_json`), 1–5★ review distributions, and Naver Arrival Guarantee (`N 도착보장`) fulfillment SLAs.
2. **4-Tier Coupon & Naver Pay (NPay) Net-Effective Price (`26 Columns`)** — Decomposes gross MSRP → store markdowns → optimal downloadable coupons → NPay base/membership/review point rebates → `buyer_net_effective_price_krw`.
3. **Coupang vs. Naver Cross-Marketplace Price Parity (`22 Columns`)** — Catalog-matched live price floors across BrandStore 1P, SmartStore 3P, Coupang (`쿠팡`), Gmarket, 11st, SSG.com, and LotteON.
4. **Search Keyword Rank, Paid Ads & Sales Velocity (`24 Columns` · Sample Included Here)** — [`sample_data/naver_smartstore_scraper_eval_250rows.csv`](sample_data/naver_smartstore_scraper_eval_250rows.csv) (250 disjoint SmartStore & BrandStore records).

---

## 한국어 안내 (스마트스토어 데이터셋 · 네이버 쇼핑 가격/재고 모니터링)

스마트스토어(`스마트스토어 크롤링`) 및 브랜드스토어 옵션별 실시간 잔여 재고, 쿠폰·네이버페이(NPay) 적립금 반영 실구매가, 키워드 광고/자연검색 순위 및 판매량 데이터를 매일 정제된 Parquet / REST API 형태로 제공합니다.

- **Interactive Data Explorer:** https://kordatafeed.com
- **Schema & API Reference:** https://kordatafeed.com/schema.html
- **Contact Engineering / Request Sample:** `data@kordatafeed.com`
