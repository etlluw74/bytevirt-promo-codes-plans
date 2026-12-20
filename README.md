# ByteVirt promo code: which codes still validate at checkout, where to enter them, and which plan is worth buying after the discount (every series priced)

Two codes are worth pasting into the cart right now: **`4XCFWA2AC3`** (20% off, new purchases) and **`9YNBMBB805`** (10% off, the second-anniversary code, reported to work for existing customers as well). Neither is a permanent offer. ByteVirt doesn't run a standing coupon program, so both have to be checked with the validate button before you pay, and the discount has to show up in the order total, not just in a "code applied" message.

Where a 10–20% cut actually changes the decision is the bottom of the catalog: the US entry plan at **$6.00 per six months** (roughly $1/month) and the 2GB US plan at **$2.50/month**. Below you'll find the full price tables for every series ByteVirt currently lists, the route hierarchy that decides whether a cheap plan is usable from mainland China, and the limits that live in the terms rather than the sales page.

> **Quick pick.** Cheapest box that boots Linux and takes SSH: `VPS-512-KVM-US`, $6.00 per six months. Running a blog, a bot, or a 3–4 container Docker stack: `VPS-2048-KVM-US` at $2.50/month, with 2 vCPU, 2GB RAM, 20GB SSD and 5TB at 500Mbps.
> 👉 [Check the US KVM plans and apply your code at checkout](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm)

## ByteVirt promo codes: what's confirmed, what's shaky

| Code | Discount | Applies to | How solid it is |
| --- | --- | --- | --- |
| `4XCFWA2AC3` | 20% off | New purchases; may be limited to certain plans | Cited across several independent roundups and a GitHub repo tracking 2026 codes. Not displayed on a ByteVirt page, so validate it. |
| `9YNBMBB805` | 10% off | New and existing customers, tied to the 2nd anniversary | Two independent write-ups. One calls it a recurring discount, the other only says 10% off. |
| `M4I17KBXVJ` | 20% off, recurring | US AS4837 "Signature" plans | One promo post published 27 Aug 2026, last edited 17 Oct 2026. Single source, treat the recurring part as unconfirmed. |

ByteVirt's own terms note that promotional availability can vary with stock and timing, which is the honest way of saying a code that worked last month can quietly stop validating. The promo post behind `M4I17KBXVJ` prices the 1 vCPU / 1GB / 20GB plan at $40/year before the code and **$32/year** after it (about $2.67/month), with a test IP of `64.178.113.1`.

Coupon aggregators also list `WELCOME25`, `BV2026` and `KGEX7GEM3M`. None of those trace back to a dated ByteVirt announcement, and the aggregator pages disagree with each other on how big the discounts are. Try them if you like, but build your decision on the three codes above.

One more thing worth knowing before you hunt for a bigger code: ByteVirt's promotions show up around Black Friday, Chinese New Year and company anniversaries, announced through their Telegram channel. Aggregator sites are usually the last place to get an accurate one.

## How to enter a ByteVirt promo code (and the two places it usually fails)

1. Open the store and pick the series and plan.
2. Hit **Order Now** on that plan.
3. Go to the cart or the order summary. The **Promotional Code** field lives here.
4. Paste the code and click the validate button.
5. Confirm the discount is reflected in the total before you choose a payment method.

Two failure modes come up repeatedly:

> The promo code field sometimes only appears after a product is in the cart and you've moved on to the order summary step. If you can't find it, you're probably one page too early.

> Some codes only work on specific billing cycles. If a code won't validate on monthly billing, switch to quarterly, semi-annual or annual and validate again.

There's no documentation for stacking two codes, so test them one at a time and keep whichever produces the lower total.

## Every ByteVirt plan and price, by series

These are the publicly listed starting prices before any code. Where a series page shows a plan without a public price, the table says "See store" instead of guessing. Every plan below is KVM on AMD EPYC with fair-share CPU, a dedicated IPv4, an IPv6 /64 block, **3 free snapshots and 1 backup** included.

### US standard KVM (Los Angeles / Salt Lake City, no China optimisation)

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-US | 1 vCPU · 512MB · 5GB SSD | 1.5TB @ 500Mbps | $6.00 / 6 months | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm) |
| VPS-1024-KVM-US | 1 vCPU · 1GB · 10GB SSD | 2.5TB @ 500Mbps | $6.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm) |
| VPS-2048-KVM-US | 2 vCPU · 2GB · 20GB SSD | 5TB @ 500Mbps | $2.50 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm) |
| VPS-4096-KVM-US | 2 vCPU · 4GB · 40GB SSD | 15TB @ 800Mbps | $4.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm) |
| VPS-8192-KVM-US | 4 vCPU · 8GB · 80GB SSD | 15TB @ 800Mbps | $8.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm) |

### Los Angeles CN2 GIA (China Telecom premium route)

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2-GIA-LA | 1 vCPU · 512MB · 15GB SSD | 500GB @ 100Mbps | $66.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-1024-KVM-CN2-GIA-LA | 1 vCPU · 1GB · 20GB SSD | 1TB @ 300Mbps | $12.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-2048-KVM-CN2-GIA-LA | 2 vCPU · 2GB · 40GB SSD | 2TB @ 500Mbps | $16.50 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-3072-KVM-CN2-GIA-LA | 3 vCPU · 3GB · 60GB SSD | 3TB @ 500Mbps | $33.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-4096-KVM-CN2-GIA-LA | 4 vCPU · 4GB · 100GB SSD | 4TB @ 500Mbps | $44.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-4C8G-CN2-GIA-LA | 4 vCPU · 8GB · 100GB SSD | 1TB @ 500Mbps | $25.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |
| VPS-8C16G-CN2-GIA-LA | 8 vCPU · 16GB · 100GB SSD | 10TB @ 500Mbps | $220.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla-china-optimized-cn2-gia) |

### Los Angeles Elite (China Unicom 9929 backbone)

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Elite-LA | 1 vCPU · 512MB · 15GB SSD | 500GB @ 500Mbps | from ~$4.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |
| VPS-1024-KVM-Elite-LA | 1 vCPU · 1GB · 20GB SSD | 1TB @ 500Mbps | $5.50 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |
| VPS-2048-KVM-Elite-LA | 2 vCPU · 2GB · 40GB SSD | 2TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |
| VPS-3072-KVM-Elite-LA | 3 vCPU · 3GB · 60GB SSD | 3TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |
| VPS-4096-KVM-Elite-LA | 4 vCPU · 4GB · 60GB SSD | 4TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |
| VPS-8C8G-KVM-Elite-LA | 8 vCPU · 8GB · 120GB SSD | 8TB @ 1Gbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla9929) |

### Los Angeles Premium (4837, the budget China-optimised tier)

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Premium-LA | 1 vCPU · 512MB · 15GB SSD | 1TB @ 500Mbps | $16.88 / 6 months | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |
| VPS-1024-KVM-Premium-LA | 1 vCPU · 1GB · 20GB SSD | 2TB @ 500Mbps | $4.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |
| VPS-2048-KVM-Premium-LA | 2 vCPU · 2GB · 20GB SSD | 4TB @ 800Mbps | $8.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |
| VPS-2048-40G-KVM-Premium-LA | 2 vCPU · 2GB · 40GB SSD | 4TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |
| VPS-3072-KVM-Premium-LA | 3 vCPU · 3GB · 30GB SSD | 6TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |
| VPS-4096-KVM-Premium-LA | 4 vCPU · 4GB · 40GB SSD | 8TB @ 800Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fla4837) |

The 4837 promo table sold with `M4I17KBXVJ` is a separate batch: 1 vCPU / 1GB / 20GB / 1TB at $40/year, dropping to $32/year. Don't merge it with the $4.00/month `VPS-1024-KVM-Premium-LA` above, which carries 2TB of traffic at the same RAM. Promotional material calls that batch "San Jose 4837 / SJC Optimized", while ByteVirt's public product listings put the related Signature plans in Los Angeles and reference a `us-la-sig` Looking Glass. Confirm the location on the order page rather than trusting the SJC label.

### Tokyo Premium (IIJ / NTT)

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Premium-JP | 1 vCPU · 512MB · 15GB NVMe | 500GB @ 500Mbps | $16.88 / 6 months | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |
| VPS-1024-KVM-Premium-JP | 1 vCPU · 1GB · 30GB NVMe | 1TB @ 800Mbps | $15.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |
| VPS-2048-KVM-Premium-JP | 2 vCPU · 2GB · 50GB NVMe | 1.5TB @ 1Gbps | $25.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |
| VPS-4096-KVM-Premium-JP | 2 vCPU · 4GB · 50GB NVMe | 2TB @ 1Gbps | $31.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |
| VPS-8192-KVM-Premium-JP | 4 vCPU · 8GB · 50GB NVMe | 5TB @ 1Gbps | $25.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |
| VPS-16384-KVM-Premium-JP | 8 vCPU · 16GB · 100GB NVMe | 10TB @ 1Gbps | $50.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftokyo-china-optimized) |

### Tokyo CN2 GIA

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2-GIA-JP | 1 vCPU · 512MB · 20GB SSD | 250GB @ 50Mbps | $16.88 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |
| VPS-1024-KVM-CN2-GIA-JP | 1 vCPU · 1GB · 40GB SSD | 500GB @ 100Mbps | $22.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |
| VPS-1C2G-KVM-CN2-GIA-JP | 1 vCPU · 2GB · 40GB SSD | 500GB @ 100Mbps | $23.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |
| VPS-2048-KVM-CN2-GIA-JP | 2 vCPU · 2GB · 60GB SSD | 1TB @ 100Mbps | $45.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |
| VPS-4C4G-CN2-GIA-JP | 4 vCPU · 4GB · 100GB SSD | 2TB @ 100Mbps | $110.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |
| VPS-4C8G-CN2-GIA-JP | 4 vCPU · 8GB · 80GB SSD | 1TB @ 100Mbps | $55.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-china-optimized-cn2-gia) |

### Tokyo Lite

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-JP | 1 vCPU · 512MB · 5GB SSD | 1.5TB @ 500Mbps | $15.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-jp-kvm-lite) |
| VPS-1024-KVM-Lite-JP | 1 vCPU · 1GB · 10GB SSD | 2.5TB @ 500Mbps | $6.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-jp-kvm-lite) |
| VPS-2048-KVM-Lite-JP | 2 vCPU · 2GB · 20GB SSD | 5TB @ 500Mbps | $3.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-jp-kvm-lite) |
| VPS-4096-KVM-Lite-JP | 2 vCPU · 4GB · 40GB SSD | 15TB @ 800Mbps | $19.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-jp-kvm-lite) |

### Singapore

| Plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-SG | 1 vCPU · 512MB · 8GB NVMe | 500GB @ 500Mbps | $16.88 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-1024-KVM-SG | 1 vCPU · 1GB · 10GB NVMe | 750GB @ 500Mbps | $22.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-2048-KVM-SG | 2 vCPU · 2GB · 20GB SSD | 1TB @ 500Mbps | $8.00 / quarter | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-2560-KVM-SG | 2 vCPU · 2.5GB · 20GB NVMe | 1.5TB @ 500Mbps | $3.50 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-4096-KVM-SG | 2 vCPU · 4GB · 40GB NVMe | 2TB @ 500Mbps | $5.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-2C4G-80G-KVM-SG | 2 vCPU · 4GB · 80GB NVMe | 2TB @ 500Mbps | $9.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-8192-KVM-SG | 4 vCPU · 8GB · 60GB NVMe | 2.5TB @ 800Mbps | $12.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |
| VPS-16384-KVM-SG | 8 vCPU · 16GB · 120GB NVMe | 5TB @ 1Gbps | $30.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-sg-kvm) |

### Hong Kong, Taiwan, Turkey, performance, ISP and NAT

| Series | Entry plan | Config | Traffic / port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| HK Lite | VPS-512-KVM-Lite-HK | 512MB · 5GB SSD | 1.5TB @ 500Mbps | $12.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-hk-kvm) |
| HK standard | Entry plan in store | varies | varies | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-hk-kvm-2) |
| TW Lite | VPS-512-KVM-Lite-TW | 512MB · 10GB NVMe | 1TB @ 500Mbps | $11.00 / 6 months | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-tw-kvm-lite) |
| Istanbul | VPS-512-KVM-TR | 512MB · 6GB SSD | 750GB @ 500Mbps | $14.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-tr-kvm) |
| Tokyo standard | VPS-512-KVM-JP | 512MB · 8GB NVMe | 500GB @ 500Mbps | See store | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-jp-kvm) |
| Performance US (Ryzen 7950X3D) | PERFORMANCE-1024-KVM-US | 1 core · 1GB · 20GB NVMe | 2.5TB @ 500Mbps | $24.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-performance-us-kvm) |
| US ISP (residential-style IP) | VPS-512-KVM-ISP-US | 512MB · 15GB SSD | 500GB @ 200Mbps | $3.00 / month | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fus-isp) |
| HK ISP (iCable residential IP) | VPS-512-KVM-ISP-HK | 512MB · 15GB SSD | 500GB @ 500Mbps | $55.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fisp-hk-vps) |
| TW / JP ISP | Entry plan in store | varies | varies | See store | [ TW ISP](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Ftw-isp-vps) · [ JP ISP](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fjp-isp-vps) |
| NAT-KVM, multi-location | NAT-512-KVM | 1 vCPU · 512MB · 6GB SSD · 20 forwarded ports | 550GB @ 500Mbps | from $8.80 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fnat-kvm) |
| NAT-KVM, multi-location | NAT-1024-KVM | 2 vCPU · 1GB · 12GB SSD · 20 forwarded ports | 750GB @ 500Mbps | from $14.00 / year | [ Order](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fnat-kvm) |

NAT pricing moves with location, and the entry figure quoted across pages and snapshots has ranged from $7.70 to $11.30 a year, so use the location dropdown rather than a blog post. The Germany NAT line was the cheapest slot at one point, with /80 IPv6 instead of /64 on DE and TR nodes. On all NAT plans the IPv4 is blocked by default for mainland China access and you're expected to use IPv6, and the location can't be changed after ordering.

## Route tiers: CN2 GIA > Elite > China-optimised > Standard > Lite

That ordering governs price and usability if you're connecting from mainland China. It matters less everywhere else: outside China, Lite, Standard and Performance differ mainly in hardware (SSD on shared hosts, SSD on EPYC, NVMe on Ryzen 7950X3D) and route quality is broadly comparable.

Matching the tier to your carrier:

- **China Telecom or China Mobile, need US latency.** LA CN2 GIA. Three-carrier return routing, roughly 150–160ms from major cities and close to 130ms from coastal ones.
- **China Unicom, want US performance without the CN2 GIA premium.** LA Elite on 9929. It sits between the standard and CN2 GIA tiers in price, and it's the sensible default for Unicom.
- **Budget-first, can live with worse routing.** LA Premium on 4837, from $4.00/month for 1GB.
- **Northern or central China, want Japan latency.** Tokyo CN2 GIA, with the caveat that bandwidth caps are low and overage means suspension.
- **China Mobile heading to Southeast Asia.** Singapore often performs better than expected because CMI routes through Singapore directly.

If you're routing into China and want to test before committing, buy the shortest billing cycle available on the route you're considering and check latency and packet loss during evening peak. 👉 [Compare the China-optimised series side by side](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Findex.php%3Fm%3Dbvstore)

## What the discount is actually worth: the arithmetic

- `VPS-512-KVM-US` at **$6.00 per six months** is $12 a year, about **$1.00/month**. At 20% off it's $9.60 a year.
- `VPS-1024-KVM-US` at $6.00/quarter is $24 a year. `VPS-2048-KVM-US` at $2.50/month is $30 a year. For **$6 more per year** you double RAM, double storage and double traffic. The 1GB plan only makes sense if you specifically want quarterly billing.
- `VPS-4096-KVM-US` at $4.00/month adds another $1.50/month over the 2GB plan and doubles RAM and storage again, plus 500Mbps to 800Mbps and 5TB to 15TB. That's the steepest jump in the whole standard lineup.
- LA CN2 GIA entry is **$66/year**, about $5.50/month. Tokyo CN2 GIA entry is **$16.88/month**, roughly $202.56 a year, more than three times as much for a quarter of the traffic at a fifth of the port speed.
- NAT-512-KVM at $8.80/year works out to about **$0.73/month**, the floor of the catalog.

A 20% code on a $12/year plan saves $2.40. A 20% code on the $66/year CN2 GIA plan saves $13.20. If you're buying one box, spend the effort on picking the right tier and treat the code as the last step.

## Limits that decide whether a plan works for you

> Traffic handling isn't uniform. Most plans, including standard, China-optimised and NAT, throttle the port to **1Mbps** once the monthly allowance runs out. The Tokyo CN2 GIA line instead **suspends service** when traffic is exceeded.

- **NAT plans have no dedicated IPv4.** About 20 forwarded ports, public IPv6 included. Fine for proxies, monitoring and outbound-only boxes; useless if you need to serve a public website on 80/443.
- **HK-ISP products may block 80/443/3389.** Read the product page before buying if you need those ports.
- **The "4837" label doesn't guarantee routing.** Outbound and return paths, and the handling of Telecom, Unicom and Mobile traffic by region, shift over time. Test IP for that batch is `64.178.113.1`.
- **CPU is fair share.** ByteVirt's terms describe 30% average usage as fine, with bursts to 100% for 10 minutes per 24 hours. Sustained full-core load can get the VPS rebooted or suspended.
- **Refunds are narrow.** Within 7 days of account registration, first service of a new customer only, and a $1 processing fee applies if you request more than 24 hours after signing up. No refund on Bitcoin payments, renewals, upgraded services, plans where traffic has hit 5% of the allowance or 20GB, orders where the dedicated IPv4 was blocked after purchase, or claimed gift VPS. Special NAT locations are marked non-refundable, and a product page stating "non-refundable" overrides the general policy.

That refund window is the reason to keep your first order small and short. A $32/year box is a cheap experiment; a $220/month CN2 GIA plan is not. 👉 [Start with a short billing cycle on the US plans](https://bytevirt.com/aff.php?aff=2324&url=https%3A%2F%2Fbytevirt.com%2Fstore%2Fvps-us-kvm)

## Who should skip ByteVirt, or skip a particular tier

- **You need managed support.** ByteVirt is unmanaged. They support hardware and the default OS install, not your application stack, and they won't support your own customers.
- **You need a public website on standard ports but want the cheapest possible box.** Skip NAT entirely and take any plan with a dedicated IPv4.
- **You're not routing traffic to or from China.** Paying for CN2 GIA or 9929 gets you nothing here. Take the standard or performance line and put the difference into more RAM.
- **You want a guaranteed refund if the route disappoints you.** The 7-day, first-service, low-traffic conditions above rule out most "I'll test it and return it" plans. Test on the smallest cycle instead.
- **You need a large committed CPU allocation.** Fair-share cores on a budget host are fine for web serving, proxies, API backends and light databases, not for sustained compilation across many cores.

## FAQ

**The code won't validate. What now?**
Switch the billing cycle and validate again, since some codes are tied to annual or quarterly terms. Confirm the code applies to new purchases if you're an existing customer. Then try the other code. If both fail, the promotion has likely lapsed or been restricted to plans you're not buying.

**Can I stack two codes?**
There's no documentation for stacking, and the cart validates one code at a time. Test each and compare totals.

**How long until the VPS is online?**
Community write-ups mention automatic provisioning in roughly 12–24 hours. Treat that as anecdotal rather than a service commitment.

**Do snapshots and backups cost extra?**
No. Every plan reviewed includes 3 snapshots and 1 backup at no additional charge, which isn't standard at this price level.

**Can I pay monthly and decide later?**
Yes, and it's the right approach for any China-optimised route. Monthly costs more per month than annual, but it caps your exposure if the route doesn't behave on your carrier.

## Before you pay

Match the plan to the job. One script box, keepalive or learning sandbox: `VPS-512-KVM-US` at $6.00 per six months, or a NAT plan around $8.80/year if you don't need a dedicated IPv4. Personal project with a handful of containers: `VPS-2048-KVM-US` at $2.50/month. Real database or a small game server: `VPS-4096-KVM-US` at $4.00/month. Compiling, CI or transcoding: the Ryzen 7950X3D performance line from $24/year. Traffic into mainland China: LA CN2 GIA for Telecom and Mobile, LA Elite 9929 for Unicom, LA Premium 4837 if the budget decides.

Two checks at the end. Paste the code, click validate, and confirm the total actually dropped; a code that "applies" without changing the number is a code that didn't work. Then confirm the data centre location and billing cycle on the order summary, especially on the 4837 batch where promotional material and product listings disagree about the city.

👉 [Open the ByteVirt store, pick a plan, and validate your promo code in the order summary](https://bytevirt.com/aff.php?aff=2324)
