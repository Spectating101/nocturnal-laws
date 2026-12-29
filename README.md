# Nocturnal Laws / 台灣立法院法案進度追蹤

Public, bilingual (English / 中文) static tracker of followed bills in Taiwan's 11th Legislative Yuan: how long bills have waited in committee, which committee chairs set the agenda while they waited, and links directly to official sitting records.

Live page: **https://spectating101.github.io/nocturnal-laws/**

## How it works
- Built purely from public official legislative records — **zero AI** is used to generate counts or pages.
- Every row links back to official Legislative Yuan sitting records (`ppg.ly.gov.tw`).
- Machine-readable outputs are included in `data/laws.json` and `data/chairs.csv`, with integrity checksums in `SHA256SUMS`.

## Source attribution
Data from **LYAPI by OpenFun** (`https://v2.ly.govapi.tw`), licensed under **CC BY 4.0**.

## Verify locally
```sh
sha256sum -c SHA256SUMS
```
