# Hetzner vs BuyVM: which is cheaper per GB of RAM, what the extra vCPUs cost, and who should pick which (price table and real monthly bill)

BuyVM is the cheaper buy at every memory size the two providers share. A 4 GB slice costs $15 a month against $21.60 at Hetzner, 8 GB is $30 against $39.33, and 16 GB is $60 against $77. Those prices were checked on 13 November 2026 and exclude VAT. BuyVM's entry point is $2 a month, and unmetered 1 Gbps bandwidth is standard on every slice. Hetzner charges more per gigabyte of RAM and hands back more vCPUs at each size, all-NVMe storage, hourly billing and twice as many locations.

What decides the purchase is usually one of three things: whether your workload runs out of memory or out of CPU first, which add-ons land on the invoice, and whether the location you want has stock the day you order. All three are below.

> **Quick picks**
> - **Most self-hosted projects:** BuyVM Slice 4096 at $15/mo for 1 vCPU, 4 GB RAM, 80 GB SSD and unmetered 1 Gbps. Media servers, backup targets, VPNs and small community sites rarely need more.
> - **Bigger libraries, busier sites:** High-Vol 8GB at $30/mo doubles the RAM, disk and cores for double the money.
> - **Hourly spin-up, Terraform, six regions or strict EU residency:** Hetzner.
> - **Absolute cheapest entry:** Slice 512 at $2/mo.
>
> 👉 [See current BuyVM slice prices and stock](https://my.frantech.ca/aff.php?aff=7343)

## The BuyVM slice lineup, priced

BuyVM sells KVM slices on a simple ladder: double the RAM and the disk roughly doubles, and the price doubles with it. Seven tiers are publicly listed, from a 512 MB box at $2 to 16 GB at $60, and every one includes unmetered 1 Gbps transfer.

| Slice | vCPU / RAM | SSD | Monthly | Order |
| --- | --- | --- | --- | --- |
| Slice 512 | 1 / 512 MB | 10 GB | $2.00 | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 / 1 GB | 20 GB | $3.50 | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 / 2 GB | 40 GB | $7.00 | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 1 / 4 GB | 80 GB | $15.00 | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 8GB | 2 / 8 GB | 160 GB | $30.00 | [Order High-Vol 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 12GB | 3 / 12 GB | 240 GB | $45.00 | [Order High-Vol 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 16GB | 4 / 16 GB | 320 GB | $60.00 | [Order High-Vol 16GB](https://my.frantech.ca/aff.php?aff=7343) |

A few caveats worth stating plainly. These are the publicly comparable tiers as read on 13 November 2026, not a guarantee that every slice is in stock in every location at this minute; BuyVM's stock rotates and the order page is the final word. Prices exclude VAT. BuyVM has been running these slices since 2010, which is a long time in a market where budget hosts disappear quietly.

## Same RAM, fewer vCPUs: the trade you're actually making

At 4 GB and above, Hetzner gives you twice the cores BuyVM does at the same memory size, so the headline "BuyVM is cheaper" needs one qualifier. Match on RAM and BuyVM wins every tier. Match on vCPU and the gap narrows or reverses.

| RAM | BuyVM | Hetzner | Monthly gap | Price per vCPU |
| --- | --- | --- | --- | --- |
| 4 GB | 1 vCPU, $15.00 | 2 vCPU, $21.60 | $6.60 | $15.00 vs $10.80 |
| 8 GB | 2 vCPU, $30.00 | 4 vCPU, $39.33 | $9.33 | $15.00 vs $9.83 |
| 16 GB | 4 vCPU, $60.00 | 8 vCPU, $77.00 | $17.00 | $15.00 vs $9.63 |

Read the last column before you decide. BuyVM holds a flat $15 per core and a flat $3.75 per GB of RAM across its ladder. Hetzner's RAM is more expensive ($5.40 per GB at the 4 GB size, $4.81 at 16 GB) while its cores get cheaper the higher you climb. If your workload is memory-bound, which covers media servers, databases with a working set that fits in RAM, game servers and most self-hosted web apps, BuyVM's pricing is the better shape. If you're CPU-bound (compile jobs, encoding, CI runners, anything with steady parallel load), Hetzner's extra cores usually earn back the difference.

At the small end the comparison is cleaner. The 1 GB tier is 1 vCPU on both sides, $3.50 against $6.64, a 47% gap with identical core counts. The 2 GB tier is 1 vCPU against 1 vCPU, $7 against $12.73, or 45% less. Across the index both providers appear in, the typical price per GB of RAM works out to $3.75 at BuyVM and $4.81 at Hetzner.

## What the monthly invoice actually looks like

BuyVM bills monthly only, so there's no hourly meter and no way to spin a box up for a weekend and pay cents. Everything else on the invoice is optional, and the options are priced clearly enough to budget before you order.

- **Bandwidth:** unmetered 1 Gbps on every slice. No egress counter, no overage line. Hetzner includes 20 TB and meters traffic past that allowance, which changes the math if you're pushing backups or video.
- **Snapshots and backups:** snapshots are free. Automatic nightly backups are a paid add-on at 10% of the base price, so $1.50 a month on the $15 slice, $3 on the 8 GB slice, and $0.50 on the 512 MB and 1 GB slices. Skip it if weekly snapshots cover your recovery point.
- **DDoS-protected IPv4:** $3 a month per protected IP, backed by a 3.5+ Tbps scrubbing pool. Hetzner includes mitigation for all customers at no charge, so a public-facing game server or a small API that attracts junk traffic costs $3 more at BuyVM than the sticker suggests.
- **Block storage:** $1.25 per 256 GB per month, $5 per TB, and the slab can be moved between services in the same facility without a reboot. That's the cheapest way to add disk without buying a bigger slice.
- **VAT:** quoted prices exclude it. Budget for it if you're billed from the EU.

Hetzner's model runs the other way. Hourly billing with a monthly cap and no setup fee means a test box costs pennies, and the same flexibility makes it easy to resize upward for a traffic spike. Backups and snapshots are paid add-ons there too, so its headline price also drifts up once you add them. New Hetzner accounts start with default resource limits that need a support ticket to raise, which is worth knowing if you plan to launch a dozen servers on day one.

One realistic total for a busy 8 GB box: BuyVM at $30 plus $3 for nightly backups plus $3 for a protected IP is $36 a month, still under Hetzner's $39.33 for the same RAM before any Hetzner add-ons.

👉 [Check the current price on the 8 GB slice](https://my.frantech.ca/aff.php?aff=7343)

## Locations: three cities against six, with zero overlap

No city hosts servers from both providers. BuyVM runs Las Vegas, New York and Luxembourg (Roost). Hetzner runs six locations across Germany, Finland, the United States and Singapore, spanning three continents.

That fact kills a plan a lot of people arrive with: running one box at each provider in the same metro for latency-matched failover. It doesn't exist. A dual-provider setup puts your two servers on different continents, and "migrate between them and keep the same ping" isn't an option either. If you need Asia-Pacific latency, BuyVM has nothing there and Hetzner's Singapore region is the answer. If you specifically want Luxembourg or a US West presence with unmetered bandwidth, Hetzner's map doesn't cover it.

## Limits that decide the purchase

BuyVM's constraints matter most on the day you order. Popular slices and locations go out of stock routinely, there's no elastic scaling and no way to burst a slice temporarily, and downgrades aren't offered, so start with the smaller tier if you're unsure rather than buying 8 GB and trying to shrink. There's no object storage product, no autoscaling API and no managed tier. The 99.9% SLA excludes application-layer floods, with credits handled through the terms of service.

Hetzner's constraints are structural. Entry plans use shared vCPUs and the company states no bandwidth guarantee, with typical throughput around 300 to 500 Mbit/s, so 20 TB of allowance doesn't mean 20 TB at line rate. Support is email-only, there's no managed tier for cloud customers, and Windows isn't supported. Cost-optimized stock is periodically unavailable: on the 13 November check, several of Hetzner's best value-per-dollar tiers were listed as unavailable, including its 2 vCPU/4 GB and 4 vCPU/8 GB configurations. Object storage exists only in the three European locations.

Where Hetzner clearly wins is automation and compliance. REST API, a Terraform provider, official Go and Python libraries, cloud firewalls, private networks, ISO 27001-certified EU data centers and GDPR-compliant processing. If your infrastructure lives in code, that stack is worth real money and BuyVM doesn't compete with it.

## FAQ

**Is BuyVM really cheaper than Hetzner?**
At every memory size both sell, yes, as of 13 November 2026 and excluding VAT: $3.50 vs $6.64 at 1 GB, $15 vs $21.60 at 4 GB, $60 vs $77 at 16 GB. The exception is CPU-per-dollar above 4 GB, where Hetzner's extra cores change the value calculation.

**Does BuyVM limit bandwidth?**
No. Every slice gets unmetered 1 Gbps. Hetzner includes 20 TB and bills overage beyond it.

**Can I pay by the hour at BuyVM?**
No. Billing is monthly only, so a two-day test costs a full month. Hetzner bills hourly with a monthly cap.

**Where are the servers?**
BuyVM: Las Vegas, New York, Luxembourg. Hetzner: six locations in Germany, Finland, the US and Singapore. No city has both.

**Is there anything below $2 a month?**
No. Slice 512 at $2 is BuyVM's cheapest listed tier: 1 vCPU, 512 MB RAM, 10 GB SSD, unmetered 1 Gbps.

## Which one to order

Memory-bound and bandwidth-heavy workloads belong on BuyVM. A Plex or Jellyfin library, an off-site backup target, a WireGuard endpoint, a small forum or a Mastodon instance will run out of RAM long before it runs out of cores, and unmetered 1 Gbps removes the anxiety of watching a transfer counter. Slice 4096 at $15 is the sane default; move to High-Vol 8GB at $30 when the library or the database outgrows 4 GB.

Workloads that need to be created and destroyed on demand, driven by an API, spread across regions, or pinned to EU-owned infrastructure belong on Hetzner. The hourly meter, Terraform provider and ISO 27001 EU data centers are things BuyVM doesn't sell at any price.

Two checks before you pay: confirm the location you want has the slice in stock, since BuyVM's popular combinations sell out, and remember that every price on this page excludes VAT. If weekly snapshots give you enough recovery coverage, skip the nightly backup add-on and save 10%.

👉 [Start with the $2 slice or size up on the BuyVM order page](https://my.frantech.ca/aff.php?aff=7343)
