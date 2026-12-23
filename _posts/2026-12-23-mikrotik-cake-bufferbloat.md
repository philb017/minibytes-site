---
title: "Fixing bufferbloat with CAKE on MikroTik"
date: 2026-12-23
category: MikroTik
description: "Stop uploads and downloads from wrecking your latency, using CAKE and a simple queue on RouterOS v7."
---

CAKE took upload lag on a fixed wireless link from +180 ms under load to nothing measurable. It needs RouterOS v7, two queue types and one simple queue.

## What CAKE fixes

When a link fills up, packets queue in a buffer somewhere upstream: the modem, the tower, the ISP. Everything else waits behind them. Speed tests look fine while calls stutter and browsing crawls. That's bufferbloat.

You can't manage the ISP's buffer, so you make your router the slowest point instead. Shape to just under the real link speed and the queue builds on the MikroTik, where CAKE can do three things with it:

- **Separate flows.** DNS, voice and SSH don't wait behind a big download.
- **Share fairly between devices.** One PC with 50 connections doesn't get 50 times the bandwidth of a phone.
- **Drop or mark packets early.** Senders slow down before latency builds.

## Test first

Run the [Waveform bufferbloat test](https://www.waveform.com/tools/bufferbloat) before you change anything. Use a wired PC, with nothing else busy on the network. Write down four numbers: download, upload, and the latency increase for each.

Test at the time of day your link is slowest. On fixed wireless that's usually the evening.

## The config

Press Ctrl+X for Safe Mode first. In this example the WAN is `ether1` and the link tests at about 47/6 Mbps.

```
/queue type
add name=cake-down kind=cake cake-diffserv=diffserv4 cake-flowmode=dual-dsthost cake-nat=yes cake-wash=yes
add name=cake-up kind=cake cake-diffserv=diffserv4 cake-flowmode=dual-srchost cake-nat=yes

/queue simple
add name=wan-cake target=ether1 max-limit=40M/5M queue=cake-down/cake-up
```

What the options do:

| Option | Why |
| --- | --- |
| `dual-dsthost` / `dual-srchost` | Fairness per LAN device first, then per connection. Destination for download, source for upload. |
| `cake-nat=yes` | Looks up the LAN address behind NAT. Without it, all your upload looks like one host. |
| `diffserv4` | Four priority tiers based on DSCP marks. Most home traffic is unmarked, so the effect is small. |
| `cake-wash=yes` | Clears DSCP marks on download traffic after CAKE has used them. |

Leave `cake-bandwidth` unset. The simple queue's `max-limit` does the shaping, and setting both [puts traffic through two shapers](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/cake).

## Turn off FastTrack

FastTracked connections skip simple queues, so CAKE never sees them. IPv6 has its own FastTrack rule in recent default configs, and it's easy to miss.

```
/ip firewall filter disable [find action=fasttrack-connection]
/ipv6 firewall filter disable [find action=fasttrack-connection]
```

The trade-off is CPU, because every packet now takes the full path. On a small home router shaping 50/17 Mbps, CPU peaked at 68% during a test run over Wi-Fi. Queuing accounted for about 13% of that. Check yours while a test is running:

```
/tool profile duration=30s
```

## The direction trap

MikroTik documents `max-limit` as upload/download, but that's from the target's point of view. If the target is your LAN subnet, upload comes first. If the target is the WAN interface, traffic coming *from* it is your download, so **download comes first**.

I had it backwards to start with, using `5M/40M` on the WAN interface. Download was capped at 4 Mbps, and upload ran unshaped with the same +176 ms of lag. Swapping the order fixed it:

```
/queue simple set wan-cake max-limit=40M/5M queue=cake-down/cake-up
```

If you change the order of `max-limit`, change `queue` to match. To check, watch the rates during a speed test:

```
/queue simple print stats interval=1 where name=wan-cake
```

## Picking the limits

Start at 85% of what you measured, not what the plan says. My first limits were based on a 100/20 plan, but the link really delivered 48/6. At 85/17 CAKE would have done nothing, because the queue would still have formed upstream.

- **Latency still climbs under load:** lower that direction by about 10% and retest.
- **Latency stays flat:** raise it in small steps until it starts to climb, then go back one.
- **Speed varies through the day:** set the limits for the slow period. A fixed limit is always a compromise on wireless.

## Results

**Link A: fixed wireless, 47.9/6.1 Mbps, limits 40M/5M**

| Upload | Before | After |
| --- | --- | --- |
| Latency increase under load | +180 ms | +0 ms |
| Median latency under load | 216 ms | 49 ms |
| Speed | 6.1 Mbps | 4.3 Mbps |

The download result on this link was inconclusive. The link itself had slowed to well under the 40M cap by the time I retested, so CAKE wasn't the limit in that direction.

**Link B: 58.3/19.8 Mbps, limits 50M/17M**

| Measure | Before | After |
| --- | --- | --- |
| Download, median under load | 73 ms | 32 ms |
| Download, 95th percentile | 213 ms | 75 ms |
| Download, worst | 351 ms | 80 ms |
| Upload, latency increase | +24 ms | +2 ms |

Link B went from a C to an A, and I later settled on 45M/17M.

## If it doesn't work

- **Speeds are swapped or tiny:** the limits are the wrong way round.
- **The queue counters barely move:** FastTrack is still on, for IPv4 or IPv6.
- **Download never reaches the cap:** something else is the bottleneck. On Link B it was Wi-Fi. The 5 GHz radio was on 20/40 MHz channels, and allowing 80 MHz got the full speed back.
- **CPU sits near 100%:** the router can't shape at that speed. Lower the limits or use a faster router.

To undo it all, disable the queue and turn FastTrack back on:

```
/queue simple disable wan-cake
/ip firewall filter enable [find action=fasttrack-connection]
/ipv6 firewall filter enable [find action=fasttrack-connection]
```
