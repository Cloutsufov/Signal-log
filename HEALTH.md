# Last run

`2026-12-21 21:07 UTC` · trigger: `17 12 * * 1`

```
trigger: action=(none) schedule=17 12 * * 1
ET now:  2026-12-21 16:06 (postclose)
plan:    2 step(s)
  - doctor.py --prune
  - build_site.py

$ /home/runner/work/Signal-log/Signal-log/scripts/doctor.py --prune
=== quotes ===
  OK    coinbase BTC-USD                     281ms  spot 44847.59
  OK    coinbase ETH-USD                     205ms  spot 1474.0

=== options ===

=== news feeds ===
  OK    Fed - Monetary Policy [data]         231ms  15 items | Federal Reserve issues FOMC statement
  OK    SEC Press [data]                     283ms  25 items | SEC Charges Broad Street Capital Markets, It
  OK    BEA News [data]                      258ms  51 items | U.S. International Transactions and Investme
  OK    NPR Business [left]                  109ms  10 items | Struggling Americans turn to 'buy now, pay l
  OK    CNBC Top News [center]               164ms  30 items | Anthropic and OpenAI announce new models as 
  OK    CNBC Markets [center]                 93ms  30 items | Japan raises rates to fresh 31-year high as 
  OK    MarketWatch [center]                 115ms  10 items | I put $5,000 in a 529 plan for my nephew — h
  OK    Fox Business [right]                 192ms  25 items | How to claim a share of Apple’s $250M Siri s
  OK    BBC Business [intl]                  163ms  49 items | China vows measures against US laws to restr
  OK    Al Jazeera [intl]                    164ms  25 items | Spain’s traffic authority hit by cyberattack
  OK    DW Business [intl]                  2579ms  20 items | What Trump's TRIPP trade corridor means for 
  OK    Cointelegraph [crypto]               108ms  30 items | AI models cast doubt on agentic payments gai
  OK    Fed - Speeches [data]                110ms  15 items | Bowman, Opening Remarks
  OK    Fed - Enforcement [data]             107ms  15 items | Federal Reserve Board announces termination 
  DEAD  EIA Today in Energy [data]            96ms  HTTP 403: GET https://www.eia.gov/rss/todayinenergy.xml failed: HTTP 403 Forbidden :: <HTML><HEAD> <TITLE>Access Denied<
  OK    AP Business (Google) [center]        252ms  0 items | EMPTY

=== summary ===
  quotes:  2/2 provider+symbol combinations alive
  options: 0/0 chains alive - scoring degrades to spot-only
  news:    15/16 feeds alive
  PRUNED 1 dead feed(s) from sources.json:
    EIA Today in Energy
  (one bad run can remove a good feed - revert the commit if a source you want disappears)

  NOTE: without a chain, calls still record and score on spot,
  but option P&L will be blank. That is a degraded mode, not a
  broken one. Check if Yahoo now requires a cookie+crumb.

$ /home/runner/work/Signal-log/Signal-log/scripts/build_site.py
wrote docs/index.html (20,075 bytes)
wrote docs/record.html (13,468 bytes)
wrote docs/news.html (43,312 bytes)

done
```
