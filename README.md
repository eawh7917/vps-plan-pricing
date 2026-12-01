# Cheap VPS hosting: what $2 a month actually buys, which slice fits WordPress, and the add-ons that change the bill (full BuyVM plan table)

BuyVM's cheapest KVM slice runs **$2/month** for 512 MB RAM, 10 GB SSD and unmetered bandwidth. The 2 GB slice costs **$7/month**, and that is the plan most people reading this should buy, because 512 MB will not carry a modern WordPress install with a handful of plugins. A $2 slice is a fine home for a VPN endpoint, a monitoring agent, a static page or a Telegram bot.

Three things decide whether your invoice stays at that number: the paid extras (backups, a DDoS-protected IP, a control panel licence), the fact that every plan here is unmanaged, and a refund window of three days that leaves no room for a slow test. This page covers the full plan list, the real monthly total, and the checks to run before you pay.

> **Quick pick**
> - **One small WordPress site, or two low-traffic sites:** Slice 2048, 2 GB RAM, 40 GB SSD, **$7/month**.
> - **VPN, bot, dev box, static page:** Slice 512, 512 MB RAM, 10 GB SSD, **$2/month**.
> - **WooCommerce or several sites under one roof:** BuyVM's listed line stops at 2 GB RAM, so read the sizing section before ordering.
> - 👉 [Start with the $2 slice and upgrade later](https://my.frantech.ca/aff.php?aff=7343)

## The full plan list

BuyVM sells two families. The **Slices** are KVM virtual machines with full isolation and unmetered bandwidth. The older OpenVZ and KVM plans carry metered transfer and fewer cores per dollar. Every plan below includes root access and a choice of 100+ OS templates, including most Linux distributions, FreeBSD/OpenBSD/NetBSD and TurnKey Linux appliances.

| Plan | vCPU · RAM | Storage | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| OpenVZ 128 | 1 · 128 MB | 15 GB | 500 GB | $1.25/mo ($15/yr) | [Order OpenVZ 128](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 512 (KVM) | 1 · 512 MB | 10 GB SSD | Unmetered | **$2.00/mo** ($24/yr) | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 128 | 1 · 128 MB | 15 GB | 500 GB | $2.08/mo ($25/yr) | [Order KVM 128](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 (KVM) | 1 · 1 GB | 20 GB SSD | Unmetered | $3.50/mo | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 256 | 2 · 256 MB | 30 GB SSD | 1 TB | $3.50/mo | [Order OpenVZ 256](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 256 | 2 · 256 MB | 30 GB | 1 TB | $5.00/mo | [Order KVM 256](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 512 | 2 · 512 MB | 50 GB SSD | 2 TB | $5.95/mo | [Order OpenVZ 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 (KVM) | 1 · 2 GB | 40 GB SSD | Unmetered | **$7.00/mo** | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 512 | 2 · 512 MB | 50 GB | 2 TB | $10.00/mo | [Order KVM 512](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 1024 | 4 · 1 GB | 100 GB SSD | 5 TB | $12.95/mo | [Order OpenVZ 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 1024 | 4 · 1 GB | 100 GB | 5 TB | $20.00/mo | [Order KVM 1024](https://my.frantech.ca/aff.php?aff=7343) |

The naming tells you the RAM: Slice 512 is a 512 MB slice, Slice 2048 is a 2 GB slice. Compare rows by RAM first. A $7 Slice 2048 gives you four times the memory and 30 GB more disk than the $10 KVM 512, and the only thing the $10 plan adds is a second core and a 2 TB transfer cap. For a website, memory matters more.

Two details the plan pages don't spell out. "Unmetered" comes with no published number, and the acceptable use policy can still constrain sustained saturation. And BuyVM restocks limited inventory daily, so a plan can show out of stock at one facility while remaining available at another.

### What sits on top of the plan price

| Item | Price | What it changes |
| --- | --- | --- |
| Automatic backups | 10% of the plan price, or $0.50/mo on the 512 MB and 1 GB slices; 7-day retention | The one add-on worth buying |
| DDoS-protected IP | $3.00/mo per IP | Costs more than the $2 server |
| Block Storage Slab | $1.25/mo per 256 GB | Movable between services in the same facility, no reboot |
| DirectAdmin | Included, licence tied to BuyVM IP addresses | A free panel if your site fits its limits |
| cPanel | Available as a template | Licence cost is separate; confirm before relying on it |
| Uptime SLA | 99.9% | Contractual, not a marketing line |
| Refund window | 3 days | Test in week one, not week three |
| Payment | Card, PayPal, crypto, Alipay | Crypto and Alipay are unusual at this price |

## What a cheap VPS bills in month two

A $2 slice with backups and a protected IP costs **$5.50/month**, which is 175% of the headline. The same extras on the 2 GB slice land at **$10.70/month**. Neither number is hidden, but both sit one page away from the price you searched for.

The larger cost trap in this market is introductory pricing. Hostinger advertises $4.99/month for the first 24 months; the rate after month 25 is a different figure. BuyVM prices its plans monthly and publishes no separate renewal rate, so there is no year-two jump to model. The trade-off is that BuyVM doesn't guarantee the listed monthly rate either. Its order system has been seen quoting **$5.00 instead of the $3.50** shown for a 1 GB slice, and tax treatment varies by location. Budget from the checkout total, not the plan page.

👉 [Check the current price on each plan before you commit](https://my.frantech.ca/aff.php?aff=7343)

A two-year cost comparison makes the difference concrete. Two years of the 2 GB slice at list price is $168. Two years of a $4.99 promotional VPS is $119.76, then the renewal rate applies, which is where the gap usually closes or reverses. If you plan to stay past the promo period, compare renewal rates, not launch rates.

## Which plan fits your workload

Memory decides most of this. A 1 GB machine handles a test site, a static page or a single low-traffic WordPress install with a light plugin set. **2 GB is the realistic floor for a WordPress site** with caching, a form plugin and a backup agent running. **WooCommerce or multiple sites on one box want 4 GB or more**, because the database, PHP workers and cron jobs compete for the same pool.

BuyVM's listed line tops out at 2 GB RAM. The 4 vCPU plans at $12.95 and $20 carry only 1 GB, trading memory for cores. That makes the 2 GB Slice 2048 the practical ceiling for a WordPress site here, and the reason a WooCommerce store should size carefully or look at a provider whose budget line reaches 4 GB.

- **Complete beginner:** none of these plans, unless you're willing to learn. Every BuyVM service is unmanaged, and support answers tickets about the network and the hardware, not about your broken PHP config.
- **WordPress, one site:** Slice 2048 at $7. Set up caching and you won't notice the single core.
- **Developer or tinkerer:** Slice 1024 at $3.50. Root access, snapshots, any OS you like, and cheap enough to delete and rebuild.
- **Small business site:** Slice 2048 plus the backups add-on, $7.70/month. The 99.9% SLA covers the platform, not your application.
- **Ecommerce:** 4 GB+ RAM is the usual guidance; that's outside this plan range. If you stay, put the database on a Slice 2048 and keep the catalogue static, or accept slower admin pages.
- **Testing and CI:** Slice 512 at $2. Disposable by design.
- **European traffic:** check facility stock before ordering, and confirm the location sits where your visitors are. BuyVM's footprint is small, and inventory per facility moves.
- **High-memory applications:** block storage adds disk, not RAM. A $1.25 slab will not make a 512 MB slice run Elasticsearch.

👉 [Pick the 2 GB slice if you're hosting WordPress](https://my.frantech.ca/aff.php?aff=7343)

## Do you need to pay for a control panel?

Cheap VPS plans that bundle cPanel typically start at **$8 to $10/month**, and premium cPanel plans start around **$40/month**. The licence, not the hardware, sets that floor. If you want cPanel on a $7 slice, expect the licence to cost more than the server.

BuyVM includes DirectAdmin at no extra charge, with the licence restricted to BuyVM IP addresses, which rules out moving it to another host later. For a single site, that's enough panel to manage DNS, mail and databases. If your workflow depends on cPanel's specific tooling, price the licence first and treat the server as the smaller line item.

The alternative is no panel at all. A 2 GB slice running a LEMP stack with SSH and a config management script outperforms a panel-managed box on the same hardware, at the cost of your time. That time is the real price of unmanaged hosting, and it's why the $2 tier exists.

## Support, refunds and stock

BuyVM's refund window is **three days**. Compare that with Hostinger's 30-day money-back guarantee, DigitalOcean's no-refund policy, and Hostwinds' three-day return window. Three days is enough to confirm the server boots and your site loads, and not enough to discover a memory leak that appears under load on day nine.

Support runs through tickets in the billing portal, which the wiki describes as the only channel. Weekday coverage runs 24 hours and weekend tickets are usually answered within about two hours; billing hours are 7:00 to 16:00 GMT-7 on weekdays. BuyVM's own pages disagree on the exact hours, so treat the ticket queue as the source of truth.

Response times can stretch. A Reddit user reported in October 2026 that a ticket went unanswered for 17 days before the company issued a full refund, supplied a free replacement VPS through 1 December 2026 and apologised for losing track of the thread. One case doesn't define a provider, and it does tell you what to plan for: keep your own backups, keep a copy of your site outside the provider, and don't run anything on a three-day refund window that you can't rebuild from a git repo.

👉 [Open a BuyVM account and test the $2 slice for three days](https://my.frantech.ca/aff.php?aff=7343)

## How the cheapest tier compares elsewhere

These are the providers that come up most often when people search for cheap VPS hosting. Figures are the published entry points; nothing here is a recommendation.

| Provider | Entry price | Entry specs / notes | Refund |
| --- | --- | --- | --- |
| IONOS | $2.00/mo | 10 GB SSD at the bottom of the range; unlimited traffic up to 1 Gbit/s; backups cost extra | 30 days |
| Vultr | $2.50/mo | SSD instances, fine-grained resource tuning | Varies |
| Netcup | €3.35/mo | 2 vCore, 2 GB RAM, 64 GB SSD | Varies |
| Hetzner Cloud | €4.35/mo | NVMe, AMD EPYC, German, Finnish and US locations | Varies |
| DigitalOcean | $4.00/mo | 10 GiB SSD at entry, free cloud firewall | None |
| Hostinger | $4.99/mo | First 24 months only; 1 vCPU, 4 GB RAM, 50 GB NVMe at entry | 30 days |
| Hostwinds | $4.99/mo | 1 vCPU, 1 GB RAM, 30 GB SSD; SSL not included | 3 days |
| OVHcloud | ~$5.00/mo | Unlimited traffic up to 500 Mbps, wide location list | Varies |
| GoDaddy | $8.99/mo | First three years; 7-day automated snapshots | Varies by product |

The pattern worth noticing: IONOS and Vultr get under BuyVM's $2 floor only by cutting storage to 10 GB, and Hostinger's $4.99 is a 24-month commitment rather than a monthly rate. At $7 for 2 GB RAM and 40 GB SSD on monthly billing, BuyVM sits in a gap that few of these fill without a contract.

## FAQ

**Can a $2 VPS run WordPress?**
Not comfortably. 512 MB is below what a WordPress install with caching, a security plugin and a backup agent needs once PHP workers and MySQL share the pool. The 2 GB slice at $7 is the realistic starting point, and it's still cheaper than most managed WordPress plans.

**Do the prices go up after the first term?**
BuyVM bills monthly and publishes no separate renewal rate, so there's no promotional cliff. The caveat is that the order system has quoted higher totals than the plan pages, and tax may be added at checkout. Confirm the total before paying.

**How much RAM do I actually need?**
1 GB for a test site or a static page, 2 GB for a small WordPress site, 4 GB or more for WooCommerce or several sites. BuyVM's listed plans stop at 2 GB, so plan accordingly.

**Is a cheap VPS managed?**
No. You get root access and a template, and you handle updates, security patches and application errors. Managed VPS hosting exists at higher price points; the $2 to $7 range assumes you know your way around a shell.

**What if I want a refund?**
You have three days from purchase. Test the server in the first 48 hours, keep a snapshot, and don't migrate a live site until you've confirmed the machine behaves.

## What to do next

Match the plan to the job rather than to the price. A VPN endpoint, a cron runner or a static page takes the **$2 Slice 512** and needs nothing else. A single WordPress site takes the **$7 Slice 2048** plus the $0.50 backup add-on, which puts the real monthly bill at $7.70. Anything needing 4 GB of RAM sits outside this lineup.

Before you pay, confirm two things: the total shown at checkout matches the plan page, and the facility you want has stock today. Then run your own test in the first three days, because that window is the only one you get.

👉 [Compare the slices and order the one that matches your workload](https://my.frantech.ca/aff.php?aff=7343)
