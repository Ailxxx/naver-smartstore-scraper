# Naver SmartStore Scraper & BrandStore Real-Time API — KorDataFeed

[![Live API Console](https://img.shields.io/badge/Live_API_Console-30_Free_Trial_Credits-0284c7?style=flat-square)](https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en)
[![OpenAPI Docs](https://img.shields.io/badge/OpenAPI_Docs-5_Naver_Endpoints-10b981?style=flat-square)](https://api.kordatafeed.com/docs)
[![Portal](https://img.shields.io/badge/Portal-kordatafeed.com-0ea5e9?style=flat-square)](https://kordatafeed.com)
[![Compliance](https://img.shields.io/badge/Compliance-Zero_PII_%C2%B7_Non--MNPI-22c55e?style=flat-square)](https://kordatafeed.com/compliance.html)
[![Apify Store](https://img.shields.io/badge/Apify_Store-5_Naver_Actors-ff9013?style=flat-square)](https://apify.com/kordatafeed)
[![Telegram Bot](https://img.shields.io/badge/Telegram_Bot-Naver_API_Guide-26A5E4?style=flat-square)](https://t.me/navershoppingbot)

Real-time **Naver SmartStore API** (`smartstore.naver.com`) and **Naver BrandStore API** (`brand.naver.com`) plus daily Parquet feeds across **250,000+ active Korean merchants** and **50,000,000+ SKUs**. Query exact child-option inventory, regular + hidden mega coupons, 7-tier NPay point rebates, and cross-marketplace price parity without running your own **Naver SmartStore scraper**.

---

<!-- KDF_LIVE_BENCHMARK_START -->
## Live Benchmark & Quick Try (2026-07-31 Naver API Sunset Ready)

> **2026-07-31 Naver Official Shopping Open API (`shop.json`) Sunset Notice:** Naver's legacy Shopping Search Open API shuts down permanently on **July 31, 2026**. **KorDataFeed** is unaffected and provides a zero-downtime drop-in replacement (organic vs. `is_ad` ranking, no 1,000-item cap, plus full SmartStore/BrandStore depth).

### Live Blind Benchmark (`brand.naver.com` Production SKUs)

Tested head-to-head on identical live BrandStore SKUs ([`dailylike/5304266139`](https://brand.naver.com/dailylike/products/5304266139) & [`popofancy/11314548029`](https://brand.naver.com/popofancy/products/11314548029)):

| Production Capability | KorDataFeed (Live Verified) | Common Naver Scrapers (Blind-Tested) |
| :--- | :--- | :--- |
| **210-Option Variant Stock (`dailylike`)** | **210 / 210 exact child SKUs** (`177` in stock, per-option `stock_quantity` & `addon_price_krw`) | **0 / 5 returned variants** (`options: null`, coarse total only, or `HTTP 404` on `brand.naver.com`) |
| **Hidden `알림받기` Voucher (`popofancy`)** | **Captured** (`TALK_FRIEND` 3% downloadable coupon, `20,000 KRW` min spend, `policy_no`, expiry) | **4 / 5 missed** hidden follower coupons (empty store data, missing fields, or `HTTP 404`) |
| **7-Tier NPay Net Price & Raw JSON** | **Full 7-tier NPay waterfall** (`12,900 -> 10,815 KRW` net) + **`include_raw=true`** unmodified JSON (`0` surcharge) | Missing NPay tiers / sticker price only; no unmodified raw upstream JSON passthrough |
| **Billing & Reliability** | **Charge only on `HTTP 200`** (auto-refund on failure · `180s` cache `0` cost · `$0` Direct API start fee) | High start fees (`$0.005/run`), `$4.99-$10/1K` stacked surcharges, or `65.6%` 30-day success / timeouts |

### Quick Try & Instant Onboarding

- 🚀 **Direct REST API (30 Free Trial Credits · Zero Start Fee):** [https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en](https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en)
- 💳 **Pay-Per-Event on Apify (`$2.99–$3.99/1K`, `$0.0005` flat start — 10x lower than `$0.005/GB` actors):** [https://apify.com/kordatafeed](https://apify.com/kordatafeed)
- 💬 **100K–1M+ QPD Volume Pricing / 5-Sec Raw JSON Proof (Send 1 SKU URL):** Telegram [`@shopee_naver_api`](https://t.me/shopee_naver_api) | Email [`data@kordatafeed.com`](mailto:data@kordatafeed.com)
<!-- KDF_LIVE_BENCHMARK_END -->

---

## Live Real-Time API Console (`api.kordatafeed.com`)

Need live JSON instead of static snapshots? **[KorDataFeed Real-Time Naver API Console](https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en)** exposes **5 independent HTTP endpoints** for production Naver Shopping, SmartStore (3P), BrandStore (1P), and cross-marketplace pricing workflows:

| Endpoint | Module | Key Structured Output |
| :--- | :--- | :--- |
| `POST /api/v1/naver/search` | **Keyword Search & Ads** | Organic SERP ranks, paid sponsored ad flags (`is_sponsored_ad`), card prices, review & order counts |
| `POST /api/v1/naver/parity` | **Cross-Marketplace Parity** | Catalog-matched live prices & seller offers across Naver, Coupang, Gmarket, 11st, SSG & LotteON |
| `POST /api/v1/naver/detail` | **Variant Stock Detail** | SmartStore & BrandStore SKU details, full child-option (color/size) exact stock quantities & shipping |
| `POST /api/v1/naver/benefits` | **Regular Coupons & 7-Tier NPay** | Downloadable coupons, 7-tier Naver Pay (NPay) point breakdown, card promos & buyer net effective price |
| `POST /api/v1/naver/mega-coupon` | **Hidden Mega Coupons** | Store-follow / brand event mega coupons, spend thresholds & validity windows |

- **Free Trial Console:** Register with email verification at **https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en** to receive **30 free trial credits** and test all 5 endpoints directly in the browser or via API key.
- **Interactive OpenAPI / Swagger Docs:** **https://api.kordatafeed.com/docs**
- **Apify Official Store (5 Managed Actors):** Run no-code or scheduled extractions directly at **https://apify.com/kordatafeed**
- **Telegram Self-Serve Bots & Live Channel:** English Bot **https://t.me/navershoppingbot** · Chinese Bot **https://t.me/naverdatabot** · Live Channel **https://t.me/naver_api_data**
- **Billing & Cache Rules:** **Charge only on `200 OK`** — failed upstream calls trigger automatic instant credit refund. Repeated calls with identical parameters within **180s** hit cache at **0 credits** (`X-Cache-Status: HIT`).
- **Quick Python Example (`requests.post`):**

```python
import requests

resp = requests.post(
    "https://api.kordatafeed.com/api/v1/naver/detail",
    headers={"X-API-Key": "kdf_live_YOUR_API_KEY"},
    json={"url": "https://brand.naver.com/dailylike/products/5304266139"},
    timeout=30,
).json()
print(resp["data"]["sale_price_krw"], resp["data"]["total_stock"], resp["credits_charged"])
```

---

## Core SmartStore & BrandStore Data Modules (102 Standardized Columns)

1. **SKU Detail & Child-Option Inventory (`30 Columns`)** — `total_sku_stock_qty`, color/size option stock JSON (`variants_stock_breakdown_json`), 1–5★ review distributions, and Naver Arrival Guarantee (`N 도착보장`) fulfillment SLAs.
2. **4-Tier Coupon & 6-Tier Naver Pay (NPay) Net Price (`26 Columns`)** — Decomposes gross MSRP → store markdowns → downloadable & hidden mega coupons → NPay point rebates → `buyer_net_effective_price_krw`.
3. **Coupang vs. Naver Cross-Marketplace Price Parity (`22 Columns`)** — Catalog-matched live price floors across BrandStore 1P, SmartStore 3P, Coupang (`쿠팡`), Gmarket, 11st, SSG.com, and LotteON.
4. **Search Keyword Rank, Paid Ads & Sales Velocity (`24 Columns` · Sample Included Here)** — [`sample_data/naver_smartstore_scraper_eval_250rows.csv`](sample_data/naver_smartstore_scraper_eval_250rows.csv) (250 disjoint SmartStore & BrandStore records).

---

## 한국어 안내 (스마트스토어 크롤링 API · 재고/실구매가 모니터링)

스마트스토어 및 브랜드스토어의 **옵션별 실시간 잔여 재고**, **일반 쿠폰 + 히든 대액 쿠폰 + 7단계 네이버페이(NPay) 적립금 반영 실구매가**, 키워드 광고/자연검색 순위 데이터를 실시간 HTTP API(`https://api.kordatafeed.com/app/`)와 정제된 Parquet 피드로 제공합니다.

## 中文说明（Naver SmartStore / BrandStore 规格库存与底价 API）

面向需要监控韩国 **Naver SmartStore / BrandStore** 单品子规格精确库存、常规券、隐藏大额券及 7 档 NPay 返点实付净价的开发者与电商团队。前往 **https://api.kordatafeed.com/app/?mode=register&tab=api&lang=en** 邮箱验证领取 **30 试用点**即可直接调通 5 大接口；批量 S3 / Snowflake 历史与日更数据请联系 `data@kordatafeed.com`。

---

## Official Links, Schema & Citations

- **Live API Console (30 Free Trial Credits):** https://api.kordatafeed.com/app/
- **OpenAPI / Swagger Reference:** https://api.kordatafeed.com/docs
- **Apify Official Store (5 Naver Actors):** https://apify.com/kordatafeed
- **Telegram Bots & Live Data Channel:** https://t.me/navershoppingbot (EN) · https://t.me/naverdatabot (ZH) · https://t.me/naver_api_data (Channel)
- **Official Portal & Live 4-Table Preview:** https://kordatafeed.com
- **Naver Shopping API Guide (EN / ZH):** https://kordatafeed.com/naver-shopping-api.html · https://kordatafeed.com/zh/naver-crawler-api.html
- **102-Field Data Dictionary & Compliance (Zero PII / Non-MNPI):** https://kordatafeed.com/schema.html · https://kordatafeed.com/compliance.html
- **CERN Zenodo Permanent DOIs:** [`10.5281/zenodo.25132075`](https://doi.org/10.5281/zenodo.25132075) · [`10.5281/zenodo.25132079`](https://doi.org/10.5281/zenodo.25132079)
- **Enterprise Bulk Parquet (S3 / Snowflake) & Custom QPS:** `data@kordatafeed.com` (custom licensing scoped by coverage, cadence, and QPS)

*Keywords: naver scraper, naver api, naver shopping api, naver smartstore api, naver crawler, Naver 爬虫 API, 네이버 쇼핑 크롤링 API, 스마트스토어 데이터.*
