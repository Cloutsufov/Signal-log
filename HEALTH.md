# Last run

`2026-12-28 22:34 UTC` · trigger: `17 12 * * 1`

```
trigger: action=(none) schedule=17 12 * * 1
ET now:  2026-12-28 17:34 (postclose)
plan:    2 step(s)
  - doctor.py --prune
  - build_site.py

$ /home/runner/work/Signal-log/Signal-log/scripts/doctor.py --prune
=== quotes ===
  OK    coinbase BTC-USD                     173ms  spot 48470.19
  OK    coinbase ETH-USD                     170ms  spot 1552.14

=== options ===

=== news feeds ===
  OK    Fed - Monetary Policy [data]          55ms  15 items | Federal Reserve issues FOMC statement
  OK    SEC Press [data]                      94ms  25 items | SEC Charges Broad Street Capital Markets, It
  OK    BEA News [data]                      465ms  52 items | Personal Income and Outlays, November 2026
  OK    NPR Business [left]                  108ms  10 items | Crashes on a Louisiana road have grown by 3,
  OK    CNBC Top News [center]               263ms  30 items | Trump says Cuba posed ‘direct threat to our 
  OK    CNBC Markets [center]                172ms  30 items | From a Kospi boom to K-pop AI: How the techn
  OK    MarketWatch [center]                  63ms  10 items | Trump calls the Fed America’s biggest enemy.
  OK    Fox Business [right]                  95ms  25 items | Stocks edge lower on renewed AI trade concer
  OK    BBC Business [intl]                  190ms  50 items | 'I'm not a size 10!' - Your rights to return
  OK    Al Jazeera [intl]                    185ms  25 items | 75,000 Palestinians killed in Israel’s genoc
  OK    DW Business [intl]                   639ms  20 items | Why Cuba's economy is collapsing
  OK    Cointelegraph [crypto]                87ms  30 items | Here’s what happened in crypto today
  OK    Fed - Speeches [data]                124ms  15 items | Bowman, Opening Remarks
  OK    Fed - Enforcement [data]             128ms  15 items | Federal Reserve Board announces termination 
  OK    AP Business (Google) [center]        178ms  0 items | EMPTY

=== summary ===
  quotes:  2/2 provider+symbol combinations alive
  options: 0/0 chains alive - scoring degrades to spot-only
  news:    15/15 feeds alive

  NOTE: without a chain, calls still record and score on spot,
  but option P&L will be blank. That is a degraded mode, not a
  broken one. Check if Yahoo now requires a cookie+crumb.

$ /home/runner/work/Signal-log/Signal-log/scripts/build_site.py
wrote docs/index.html (20,066 bytes)
wrote docs/record.html (13,468 bytes)
wrote docs/news.html (43,116 bytes)

done
```
