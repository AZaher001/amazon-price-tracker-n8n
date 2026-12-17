# Automated Amazon Price Tracker & Alerting System

[![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?style=flat-square)](https://n8n.io/)
[![JavaScript](https://img.shields.io/badge/Logic-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Google Sheets](https://img.shields.io/badge/Storage-Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)](https://workspace.google.com/products/sheets/)
[![Groq](https://img.shields.io/badge/LLM-Groq-F55036?style=flat-square)](https://groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

An automated price-monitoring and alerting pipeline built with **n8n**, **JavaScript**, **Apify**, **Google Sheets**, **Groq (`AI Agent`)**, **Telegram**, and **Gmail**.

Designed for **resellers, competitor/e-commerce monitoring, procurement teams, and market analysts**, it reads tracked Amazon product links from Google Sheets, fetches current pricing via Apify, deduplicates same-day entries per ASIN, evaluates price movements and milestones, and dispatches alerts over **Telegram** and **Gmail** when thresholds are crossed.

---

## Key Features

- **Automated Scraping & Normalization:** Reads product URLs from the `Data` sheet, aggregates links into JSON (`categoryOrProductUrls`), calls the Apify Amazon crawler (`junglee~amazon-crawler`), and normalizes `title`, `asin`, `price`, and `date`.
- **Same-Day Deduplication:** Prevents repeated rows for the same `ASIN` on the same `Date` before running comparison logic.
- **Smart Comparison Engine:** Computes price differences and percentage changes, classifies movement (`FIRST_RUN`, `DROP`, `SPIKE`, `UNCHANGED`), tracks historical lows/highs, checks `Target_Price`, and evaluates `shouldAlert` (`significantDrop || hitTarget || isLowestEver`).
- **Parallel Multi-Channel Alerts:** When `shouldAlert` is `true`, triggers both an instant **Telegram** message (`Price Alert`) and an **AI Agent** (`Groq Chat Model` — `openai/gpt-oss-20b`) + **Gmail** (`Send a message`) alert path.
- **Resilience & Error Monitoring:** Configures `retryOnFail` on external/sheet nodes and routes unhandled execution errors via `Error Trigger` to a Telegram `Error Message` alert.

---

## Architecture & Workflow

### Main Pipeline

1. **Trigger:** Starts via Manual Trigger (or a **Schedule Trigger** once set to run automatically on a schedule).
2. **Read Links (`Google Sheets`):** Reads product rows (`Link`, plus optional `Active`, `Target_Price`, `Min_Drop_Percent`) from the `Data` sheet.
3. **Aggregate & Convert Links to JSON:** Aggregates links and formats them into `{ "categoryOrProductUrls": [{ "url": "..." }] }`.
4. **HTTP Request (`Apify`) & `convert Json`:** Queries the Apify actor endpoint and maps normalized fields (`title`, `asin`, `price`, `date`).
5. **Update Data (`Google Sheets`):** Appends new pricing records (`Link`, `Asin`, `Title`, `Price`, `Date`) to the `Tracker` sheet (`Price_History` can also be maintained as a long-term archive).
6. **Get Data From Tracker (`Google Sheets`):** Loads historical records from `Tracker`.
7. **Compare Prices (`Code` / JavaScript):** Deduplicates per `ASIN` + `Date`, applies optional per-ASIN rules (`Active`, `Target_Price`, `Min_Drop_Percent`), and calculates price analytics.
8. **If (`shouldAlert == true`):** Splits into two branches:
   - **Telegram (`Price Alert`):** Sends a formatted alert with product title, ASIN, previous vs. current price, change/percentage, trend, `isLowestEver`, `hitTarget`, and product link.
   - **Email (`Price message Email` → `AI Agent` + `Groq Chat Model` → `Send a message`):** Builds a price-change summary (`priceChanged === true`), passes it through the AI Agent with Groq, and sends an email via Gmail.

### Error Workflow

- **`Error Trigger` → `Error Message` (Telegram):** Captures workflow errors and sends the failing node, error message, execution ID, and timestamp to Telegram.

---

## Google Sheets Schema

| Sheet / Tab | Role | Columns |
| :--- | :--- | :--- |
| `Data` | Monitored links & optional alert rules | `Link` *(optional: `Asin`, `Active`, `Target_Price`, `Min_Drop_Percent`)* |
| `Tracker` | Daily price log used for comparison | `Link`, `Asin`, `Title`, `Price`, `Date` |
| `Price_History` | Optional long-term historical archive | `Link`, `Asin`, `Title`, `Price`, `Date` |

---

## Comparison Engine Fields (`compare prices`)

| Field | Purpose | Example |
| :--- | :--- | :--- |
| `yesterdayPrice` / `todayPrice` | Previous vs. latest price for the ASIN | `4200` / `3900` |
| `difference` / `percentChange` | Price delta and rounded percentage change | `-300` / `-7.14` |
| `trend` | Movement status | `FIRST_RUN`, `DROP`, `SPIKE`, `UNCHANGED` |
| `priceChanged` | `true` when `difference !== 0` | `true` |
| `lowestPriceEver` / `highestPriceEver` | Min and max price across tracked history | `3900` / `4200` |
| `isLowestEver` | `true` if current price beats prior history lows | `true` |
| `targetPrice` / `hitTarget` | Target threshold and `todayPrice <= targetPrice` | `3500` / `false` |
| `shouldAlert` | `significantDrop \|\| hitTarget \|\| isLowestEver` | `true` |

---

## Setup & Sanitization Notes

1. **Sanitize Before Publishing:** Never commit real API tokens (such as Apify keys in query URLs), personal Telegram chat IDs, email addresses, or private sheet IDs to a public repository. Replace them with placeholders (`YOUR_APIFY_API_TOKEN`, `YOUR_TELEGRAM_CHAT_ID`, `YOUR_GOOGLE_SHEET_ID`, etc.).
2. **Import into n8n:** Import the sanitized workflow JSON and connect your own credentials for **Google Sheets**, **Groq**, **Telegram**, and **Gmail**.
3. **Schedule & Activate:** Swap the manual trigger for a **Schedule Trigger** when ready for automated runs, and toggle the workflow **Active**.

---

## Lessons Learned & Hardening

- **Secret Hygiene:** Exported n8n workflows can embed API
