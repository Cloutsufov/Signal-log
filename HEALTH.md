# Last run

`2026-12-01 02:21 UTC` · trigger: `17 12 * * 1`

```
trigger: action=(none) schedule=17 12 * * 1
ET now:  2026-11-30 21:21 (postclose)
plan:    2 step(s)
  - doctor.py --prune
  - build_site.py

$ /home/runner/work/Signal-log/Signal-log/scripts/doctor.py --prune
=== quotes ===
  OK    coinbase BTC-USD                     142ms  spot 60287.65
  OK    coinbase ETH-USD                      79ms  spot 1688.595

=== options ===

=== news feeds ===
  OK    Fed - Monetary Policy [data]         133ms  15 items | Minutes of the Board's discount rate meeting
  OK    SEC Press [data]                     206ms  25 items | SEC Investor Advisory Committee to Host Dec.
  OK    BEA News [data]                      420ms  50 items | GDP, (Second Estimate) and Corporate Profits
  OK    NPR Business [left]                   49ms  10 items | Thriftmas: Holiday shoppers are choosing sec
  OK    CNBC Top News [center]                63ms  30 items | Democrats slam House intelligence panel lead
  OK    CNBC Markets [center]                 41ms  30 items | China tightens grip on outbound investment a
  OK    MarketWatch [center]                 168ms  10 items | My husband covers his dad’s housing costs wh
  OK    Fox Business [right]                 148ms  25 items | Stocks wrap up negative November on a positi
  OK    BBC Business [intl]                  264ms  56 items | How gaming chip maker Nvidia became an AI gi
  OK    Al Jazeera [intl]                    227ms  25 items | French athletes face charges for trespassing
  OK    DW Business [intl]                   650ms  20 items | The amber squeeze: Poland, Kaliningrad and t
  OK    CoinDesk [crypto]                    110ms  25 items | Anthropic's AI finds new way to attack encry
  OK    Cointelegraph [crypto]                88ms  30 items | Anthropic tests 14-day ‘speed limit’ on AI m
  OK    Fed - Speeches [data]                 46ms  15 items | Bowman, Modernizing Banking Supervision: A S
  OK    Fed - Enforcement [data]             142ms  15 items | Federal Reserve Board issues enforcement act
  OK    EIA Today in Energy [data]           369ms  34 items | California is a large and changing fuel mark
  OK    AP Business (Google) [center]        304ms  0 items | EMPTY

=== summary ===
  quotes:  2/2 provider+symbol combinations alive
  options: 0/0 chains alive - scoring degrades to spot-only
  news:    17/17 feeds alive

  NOTE: without a chain, calls still record and score on spot,
  but option P&L will be blank. That is a degraded mode, not a
  broken one. Check if Yahoo now requires a cookie+crumb.

$ /home/runner/work/Signal-log/Signal-log/scripts/build_site.py
wrote docs/index.html (20,070 bytes)
wrote docs/record.html (13,468 bytes)
wrote docs/news.html (43,526 bytes)

done
```
