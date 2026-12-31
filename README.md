# The laws behind the stories / 台灣立法院待審法案與排程紀錄

How long bills have waited in Taiwan's 11th Legislative Yuan, who chaired the committee meanwhile, and what was on the agenda instead. In English and 中文.

Page: **https://spectating101.github.io/nocturnal-laws/**

## How it is made
- Laws are added when the news keeps naming them as too weak or missing. None is dropped.
- Plain code counts every bill, every committee day and every budget day, by one rule for all laws and all chairs. No AI model counts or judges anything.
- A language model put the Chinese names and agenda titles into English, once each. The 中文 view shows the Legislative Yuan's own text.
- Every meeting day links to the Legislative Yuan's own record of it (`ppg.ly.gov.tw`).
- It is checked once a day and changes when the record does. The full history of the page is in this repository.

## What it does not show
The agenda shows what was taken up, not why something else was not. Talks between the parties, the full house's calendar and the time a draft spent in a ministry are not in it.

## A mistake?
Please [report it](https://github.com/Spectating101/nocturnal-laws/issues). Anybody named on the page can do the same.

## Data
`data/laws.json`, `data/chairs.csv`, and `SHA256SUMS` to check them with `sha256sum -c SHA256SUMS`.
Source: [LYAPI by OpenFun](https://v2.ly.govapi.tw), from the Legislative Yuan's open data, CC BY 4.0.
