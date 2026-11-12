## KPIs
KPIs fall into many different categories:
 
| Category | Description |
|---|---|
| **Accessibility** | Can users *get* a connection? |
| **Integrity** | Once connected, is the service *good* (fast, low delay)? |
| **Utilization** | How much of the cell's capacity is being used? |
| **Retainability** | Do connections *stay up*, or do they drop? |
| **Mobility** | Do handovers between cells succeed as users move? |

CellPulse uses 7 KPIs that cover the the catergories from the table above.

 
| KPI | What it measures | Normal range | Better when | Category |
|---|---|---|---|---|
| `active_ues` | number of devices (UEs (user equipment)) connected to the cell | no universal range; depends on the cell. Simulation choice: lower at non peak hours like night time and higher during peak hours (for example work time) | neither: it's a load indicator | Utilization |
| `prb_utilisation_pct` | % of the cell's radio resources (Physical Resource Blocks) in use | typical target 50–70%; above 80% the cell is approaching capacity | neither: too high means congestion | Utilization |
| `dl_throughput_mbps` | download speed a user gets | 5G target for denser urban areas: 100 Mbps; falls as the cell gets busier | higher | Integrity |
| `ul_throughput_mbps` | upload speed a user gets | 5G target for denser urban areas: 50 Mbps; usually lower than download | higher | Integrity |
| `latency_ms` | delay for user data | 5G: about 1–20 ms (4G: 30–100+ ms) | lower | Integrity |
| `call_drop_rate_pct` | % of connections that drop unexpectedly | target below 2% | lower | Retainability |
| `rrc_success_rate_pct` | % of connection attempts that succeed (similar to the industry KPI "CSSR", call setup success rate) | target above 98% | higher | Accessibility |
| `sinr_db` | radio signal quality: signal-to-interference-plus-noise ratio | 5G: about -10 to 30+ dB (4G: -3 to 30 dB) | higher | Radio quality |

## How do the KPIs affect each other
 
```
time of day ──► active_ues ──► prb_utilisation ──┬──► dl/ul throughput per user ↓
                                                 ├──► latency ↑
                                                 └──► (near 100%) rrc_success ↓, call_drop ↑
```
 
- **The time of day drives the number of users**, and the number of users drives how busy the cell is (PRB utilisation).
- **A busier cell gives each user less speed.** The radio resources are shared, so throughput per user falls as PRB utilisation rises.
- **A busier cell adds delay**: data waits in queues, so latency rises.
- **Near full capacity**, new connections start to be refused (RRC success ↓) and drops increase.
- **Radio quality is a separate driver.** Bad signal quality (interference, poor coverage) lowers throughput and raises drops *even when the cell isn't busy*. One root cause usually shows up in several KPIs at once, which is why CellPulse does not have fixed thresholds. 
 
**What this means for the simulator:** generate a few underlying drivers (time of day → users → load), derive the KPIs from them, then add noise. Don't generate each KPI independently.
 
### A normal day
 
Real mobile traffic (e.g. the Telecom Italia dataset for Milan) shows strongly **repetitive daily patterns**, because people's daily movements are predictable.
 
- **Lowest:** early morning (night-time, roughly 02:00–05:00)
- **Highest:** daytime into the evening
- **Weekends:** different shape and generally lower in business areas
- **Busy vs quiet areas:** cells in business districts peak during working hours; residential cells peak in the evening. Giving simulated cells different "profiles" makes them realistic and stops them all looking identical.
 
**What this means for the detectors:** "normal" depends on the time of day. A value that's normal at 18:00 can be an anomaly at 03:00, which is the core reason fixed thresholds fail.
 
## Fault types
 
| Fault | What happens | KPIs affected | Sudden or gradual | Scope | Would a fixed threshold catch it? |
|---|---|---|---|---|---|
| **Congestion** | more users than the cell can serve (event, rush hour, neighbouring cell down) | `active_ues` ↑, `prb_utilisation` → ~100%, throughput ↓, latency ↑, `rrc_success` ↓ | either | one cell | partly, but it's easily confused with a normal busy hour |
| **Sleeping cell** | the cell stops serving users, but **no alarm is raised** because the network thinks it's working | `active_ues` → ~0, `prb_utilisation` ↓, throughput ~0 | sudden | one cell | **no**: it looks like a quiet night, so it needs time-of-day context |
| **Interference** | radio noise degrades signal quality | `sinr_db` ↓, throughput ↓, `call_drop` ↑, latency ↑, PRB ↑ (more resources needed per bit) while `active_ues` stays normal | gradual or intermittent | one cell or neighbours | hard: each KPI may stay inside its limits; the *combination* is unusual |
| **Hardware degradation** | e.g. a failing radio unit slowly loses performance | throughput slowly ↓, `call_drop` slowly ↑ | gradual (days) | one cell | **no**: it creeps and never crosses a line |
| **Backhaul / transport problem** | the link between the mast and the core network is degraded | latency ↑ and throughput ↓ for **all cells at the site**; PRB normal | sudden | whole site | partly: latency thresholds fire, but don't show it's a site-wide cause |
 
This mix is deliberate: having different and wide spread faults allows the evaluation to compare to something meaningful. 
 

## Sources
 
- 3GPP TS 28.554, *5G end-to-end Key Performance Indicators*: https://www.etsi.org/deliver/etsi_ts/128500_128599/128554/19.05.00_60/ts_128554v190500p.pdf
- RF Wireless World, *4G and 5G KPIs* (latency, CSSR, DCR, PRB targets): https://www.rfwireless-world.com/terminology/difference-between-4g-and-5g-kpis
- OneUptime, *Monitor RAN cell site performance* (PRB above 80%): https://oneuptime.com/blog/post/2026-02-06-monitor-ran-cell-site-performance-opentelemetry/view
- ITU IMT-2020 requirements (100 Mbps download / 50 Mbps upload in dense urban areas), as reported by ISPreview: https://www.ispreview.co.uk/?p=13543
- Salo & Zacarías (Nokia), *Analysis of LTE Radio Load and User Throughput*, IJCNC 2017: https://aircconline.com/ijcnc/V9N6/9617cnc03.pdf
- *Optimising Telecom Network Performance Through Data Analytics* (PRB vs throughput in real data): https://rstudio-pubs-static.s3.amazonaws.com/1433758_84ce2b88812945778a575f6782855d83.html
- Telecomhall, *Understanding KPI correlation in LTE & 5G*: https://www.telecomhall.net/t/understanding-kpi-correlation-in-lte-5g-networks/36888
- Telecom Italia Milan dataset, described in *Forecasting Mobile Traffic with Spatiotemporal Correlation*: https://arxiv.org/pdf/1907.10865
- *Big Data Analytics for Wireless and Wired Network Design: A Survey*, section 2.1 (sleeping cells): https://arxiv.org/pdf/1802.01415
- Chernogorov et al., *Sequence-based Detection of Sleeping Cell Failures in Mobile Networks*: https://arxiv.org/abs/1501.03935
- NetSuite, *Telecom KPIs*: https://www.netsuite.com/portal/resource/articles/erp/telecom-kpis.shtml


