# Last run

`2026-12-26 22:31 UTC` · trigger: `*/30 * * * *`

```
trigger: action=(none) schedule=*/30 * * * *
ET now:  2026-12-26 17:30 (weekend)
plan:    4 step(s)
  - fetch_market.py --class crypto --symbols BTC-USD,ETH-USD
  - fetch_news.py
  - score.py
  - build_site.py

$ /home/runner/work/Signal-log/Signal-log/scripts/fetch_market.py --class crypto --symbols BTC-USD,ETH-USD
  ok  BTC-USD: 49043.24 via coinbase (-1.71%)
  ok  ETH-USD: 1568.46 via coinbase (-1.18%)

$ /home/runner/work/Signal-log/Signal-log/scripts/fetch_news.py
  ok    Fed - Monetary Policy    15 items, 0 new
  ok    SEC Press                25 items, 0 new
  ok    BEA News                 52 items, 0 new
  ok    NPR Business             10 items, 0 new
  ok    CNBC Top News            13 items, 0 new
  ok    CNBC Markets             30 items, 0 new
  ok    MarketWatch              10 items, 0 new
  ok    Fox Business             25 items, 0 new
  ok    BBC Business             50 items, 0 new
  ok    Al Jazeera               6 items, 1 new
  ok    DW Business              20 items, 0 new
  ok    Cointelegraph            30 items, 0 new
  ok    Fed - Speeches           15 items, 0 new
  ok    Fed - Enforcement        15 items, 0 new
  DEAD  AP Business (Google)     FetchError: GET https://news.google.com/rss/search?q=when:24h+allinurl:apnews.com%2Farticle&hl=en-US&gl=US&ceid=US:en failed: HTTP 429 Too Many Requests :: <html><head><meta http-equiv="content-type" content="text/html; charset=utf-8"/><title>Sorry...</title><style> body { font-family: verdana, arial, sans-serif; background-color: #fff; color: #000; }</s

14 feeds alive, 1 dead, 1 new headlines, 36 filtered as off-topic, 0 purged from history
dead: AP Business (Google)(FetchError)

$ /home/runner/work/Signal-log/Signal-log/scripts/score.py
no matured calls to score

--- record ---
  BTC-USD    1 calls | direction   0.0% | avg option P&L n/a | profitable 0/1
  reminder: option P&L is marked mid-to-mid. Reality is worse.

$ /home/runner/work/Signal-log/Signal-log/scripts/build_site.py
wrote docs/index.html (20,007 bytes)
wrote docs/record.html (13,410 bytes)
wrote docs/news.html (43,166 bytes)

done
```
