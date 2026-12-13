# LisaHost review: which plan is a real home IP, what it actually costs, and what the 48-hour refund won't cover (full plan table)

LisaHost sells an IP address that platforms read as a home connection, and the plan names do not tell you which grade of address you are buying. The AS9929 line at roughly ¥88 a month is a datacenter machine whose IP records name an ISP; the static VDS at ¥169 a month is hardware installed in an actual US house on a named carrier line. There is no uptime guarantee anywhere in the terms, and the 48-hour refund stops applying once you use more than 5% of your traffic allowance or 20 GB, whichever is smaller.

That distinction decides most of the purchase. What follows covers the current line-up, what you actually pay across two years, the refund mechanics that catch people out, and the checks worth running inside the first 24 hours.

> **Quick pick.** US residential attribution for TikTok or Amazon: the ¥399/year 4837 / New York / Chicago cards at about ¥33 a month, the cheapest tier that is a genuine dual-ISP residential block. A China-facing site or a test box: the ¥199/year annual special at about ¥16 a month, with a caveat on the IP that matters. Want to see latency before committing to a year: the ¥2 one-day CN2 GIA trial.

👉 [Check the current LisaHost plan cards and prices](https://lisahost.com/aff.php?aff=17785)

Prices below come from product pages and cart screens checked in late 2026, plus published third-party plan tables. LisaHost bills in CNY and edits plan cards without notice, so the checkout page is the number that counts.

## The full plan line-up

### United States

| Plan | What the IP is | Entry price | Billing | Who it fits |
| --- | --- | --- | --- | --- |
| **AS9929 dual-ISP, Los Angeles** (1 vCPU / 1 GB / 10 GB NVMe, 50 Mbps, 1 TB) | Datacenter IP with ISP records | ¥88/mo; ¥845/yr; ¥1,478/2 yr | Monthly, quarterly, annual, 2-year | TikTok accounts and ad panels needing ISP-type attribution |
| **AS9929 phase 2 (206.x range)** | Plain native IP | — | Monthly | Same route, rarer address block |
| **AS4837 large bandwidth** (1 vCPU / 1 GB / 10 GB NVMe, 100 Mbps, 600 GB) | Dual-ISP residential | ¥68/mo; ¥399/yr special | Monthly, annual | Cheapest genuine residential block |
| **New York, unmetered** | Dual-ISP residential | ¥61/mo | Monthly | US East presence without a traffic cap |
| **Chicago, unmetered** | Dual-ISP residential | — | Monthly | Same, central US |
| **Static home-broadband VDS** (LA Astound, Seattle Atlas; 1 vCPU / 1 GB / 20 GB, 100 Mbps, 3 TB) | Hardware in a real house on carrier fibre | ¥169/mo, to ¥899/mo (300 Mbps unmetered) | Monthly | Operations that have to survive a home-line check |
| **CERA high-defense CN2 GIA** | Native, 50 Gbps filtering listed | ¥35–40/mo | Monthly | China-facing sites that attract attacks |
| **CN2 GIA basic** (1 vCPU / 1 GB / 20 GB, 500 GB) | Native datacenter | ¥35/mo; ¥2/day trial | Monthly, quarterly | Cheap low-latency access from China |
| **US home IP over shared NAT** | One shared IPv4 | ¥599 to ¥3,999/mo | Monthly | Very few buyers |
| **Annual special group** (1 vCPU / 1 GB / 10 GB, 50 Mbps, 200 GB) | Native, **not US-native** on the ¥199 card | ¥199/yr | Annual | Cheap hosting, streaming, testing |

### Asia-Pacific and Europe

| Plan | What the IP is | Entry price | Billing | Who it fits |
| --- | --- | --- | --- | --- |
| **Hong Kong CMI three-network** | ISP native | ¥566/yr | Annual | Sub-50 ms to major mainland cities |
| **Hong Kong HGC home broadband** | Dual-ISP static residential | ¥89/mo | Monthly | HK residential attribution |
| **Hong Kong iCable home broadband** | Dual-ISP static residential | — | Monthly | TVB and streaming unlocks |
| **Japan native IP** | Native | — | Monthly | AbemaTV and JP streaming |
| **Japan ISP residential VDS** | ISP residential | — | Monthly | JP TikTok accounts |
| **Japan IIJ VDS** | Residential | ¥999/yr | Annual | Long-horizon JP residential |
| **Korea home broadband** | Dual-ISP static | — | Monthly | KR residential |
| **Singapore native** | Native | ¥61/mo | Monthly | TikTok Shop SG, Shopee |
| **Taiwan HiNet dynamic residential** | Dual-ISP dynamic | — | Monthly | Rotating TW addresses |
| **Taiwan native IP** | Native | ¥43/mo | Monthly | Bahamut and TW streaming |
| **Taiwan VDS unmetered** | Native | — | Monthly | Bandwidth-heavy TW work |
| **Vietnam dual-ISP (Saigon Postel)** | Dual-ISP residential | ¥88/mo; ¥699/yr | Monthly, annual | VN TikTok, Facebook, WhatsApp |
| **UK dual-ISP (London Sky)** | Dual-ISP residential | ¥68/mo; ¥466/yr | Monthly, annual | BBC iPlayer, UK TikTok, ChatGPT |
| **Germany dual-ISP VDS** | Dual-ISP residential | — | Monthly | DE residential |

A dash means I could not confirm a current entry price from the pages available; the cart shows it. One more thing the table hides: the Singapore, Taiwan, UK, Vietnam and Korea annual cards are marked on their own product pages as not mainland-optimised, with the vendor recommending a Hong Kong or Japan relay. Buy those for the IP, not for the route home.

## "Dual-ISP residential" covers three products, and the name won't tell you which

The phrase 双ISP家宽住宅 appears on cards that are three different things.

**Real house hardware, ¥169/month.** The static VDS line is the only product where the vendor states the machine sits in a US residential property on a named carrier line, with Atlas Networks, Astound Broadband and T-Mobile/Frontier listed per plan. Its product page also carries the notice 特殊产品，仅退网站余额, which means the 48-hour refund returns store credit rather than your money.

**Datacenter IP with ISP records, ¥68 to ¥88/month.** The 9929 and 4837 cards are racks in a datacenter, and the address block is registered to a consumer ISP. For platform detection that is often enough. It is not a house.

**Plain native IP, ¥199/year.** The cheapest annual card is a native IP on the 9929 route, and the vendor's own listing says it is not US-native. If your platform checks for US residential attribution, this is the wrong SKU, and it is the one most people click first because it is four to five times cheaper than the residential tiers.

Sorting them takes three checks before you pay. Look at the price band, since ¥16, ¥68 and ¥169 a month are three different products. Read the refund note on the product page, because the credit-only label marks the family-broadband VDS lines. Then score the delivered address using IPQS, Scamalytics and ipinfo, and look at the ASN and usage type rather than the word "residential" in the plan title.

## What you actually pay, first order and renewal

The billing arithmetic on the ¥88/month 9929 card is straightforward. Quarterly is ¥238, annual is ¥845, two years is ¥1,478, which works out to 10%, 20% and 30% off, and renewals are priced the same as the first order. A coupon reported as a recurring 10% discount would bring the annual figure to about ¥760.

The cheap end is cheaper than the marketing suggests. The ¥199/year annual special is about ¥16/month, and a 10% code takes it near ¥179. The ¥399/year 4837, New York and Chicago cards work out to about ¥33/month, roughly $4.60.

The expensive end is where the money goes. At ¥169/month, the real-house VDS costs ¥2,028 a year, about five times the ¥399 residential card and roughly eleven times the annual special. On the flagship line, going from ¥158 to ¥899 a month multiplies the price by 5.7 while cores, memory and disk only double. You are paying for the address, not the machine, and the spec sheet will never explain the gap.

Two practical frictions apply to buyers outside China. The storefront, knowledge base and most documentation are in Chinese, the panel supports English, and billing is in CNY, so you carry the conversion and the translation. Alipay works. Reports on cards, WeChat Pay and PayPal conflict between sources, so check the checkout page rather than planning around them. New machines also get a random SSH port rather than 22, visible in the panel after provisioning.

## The refund, the missing SLA, and the 24-hour window

The terms contain this sentence, published in January 2021 and not updated since: "We do not offer any service level guarantee. Any damages arising from disruption to or unavailability of our services shall not constitute reasons for customers to seek any compensations or remedies from us." There is no uptime figure and no credit table. Liability is capped at the amount paid in the three months before a claim, so budget an outage as a cost of doing business.

The 48-hour refund is real but conditional. Use more than 5% of your traffic allowance or 20 GB, whichever is smaller, and it is gone, along with setup and payment-processing fees. Past 48 hours the customer waives the refund right and any accommodation becomes discretionary. The labels differ by line as well. Standard products refund to the original payment method, family-broadband VDS returns site credit only, and the shared-NAT line does not refund at all. For a blacklisted IP there is a stated 24-hour free replacement window from provisioning; after that an "IP change fee" applies at a rate the site does not publish, with community reports of $20.

The acceptable use policy is not published. The order page bans pornography, gambling, fraud, malware and attack traffic, and that is the whole of what a buyer can read in advance.

Public reputation is thin. Trustpilot sits at 2.9 from two reviews in twelve months, one from September 2026 describing a refund that was promised to the original payment method and never arrived, and one from January 2026 calling the company a scam. Two reviews cannot characterise a host, but the first complaint lines up with the credit-only labels above. One aggregator scores the provider 7.9/10 at "Lower Risk" while stating plainly that it ran no tests.

👉 [See the refund note on each plan card before ordering](https://lisahost.com/aff.php?aff=17785)

## IP quality: both sides are documented

Two independent first-hand reports describe IPQS fraud scores of 99 and 100 on addresses delivered as residential. One of them came from the ¥169/month static VDS line, the product with hardware in an actual house. In that thread support declined a replacement and pointed to ipinfo.io as the authority, and another buyer was quoted $20 to swap the address.

The positive evidence is specific too. The New York 154.49 block and the AS9929 216.167 block show zero fraud score on Scamalytics in the third-party checks that cite them, and several reputation tools identify those addresses as ordinary residential users.

Both accounts fit together once you accept that reputation moves with the batch you land in. Fifteen minutes of work decides whether you keep the box:

1. Run the delivered IP through IPQS, Scamalytics and ipinfo, and read the ASN and usage type, not just the score.
2. Log into the platform you actually care about, since a clean score on a streaming-unlock checker says nothing about an ad account.
3. Keep traffic under the 5% / 20 GB cap until you have decided, otherwise the refund option disappears while you test.
4. If the address fails, request the free replacement inside the 24-hour window rather than arguing about it later.

👉 [Start with a plan you can test inside the refund window](https://lisahost.com/aff.php?aff=17785)

## Network: where the route and the 100 Mbps ceiling bite

Published test records put the AS4837 line at a 206.9 ms average to mainland China across three months, with the worst node at 560 ms and a poor Unicom evening peak. The premium routes behave differently. CN2 GIA reports sub-180 ms to Shanghai, Beijing and Guangzhou, Hong Kong CMI reports under 50 ms to major mainland cities, and generic US hosting in the same period runs 200 to 300 ms with evening packet loss.

Bandwidth is the harder limit. Premium plans top out at 100 Mbps, and the Japan plans are the exception at 300 Mbps to 1 Gbps. Streaming boxes, large file hosting and anything that pushes sustained throughput will hit that ceiling quickly, whatever the IP is worth.

Support is functional. Tickets get answered, there is a public Telegram group, and reported Telegram response times run 15 to 60 minutes.

## Who should not buy this

Skip LisaHost if you want cheap hosting and do not care about IP type, since the premium is all in the address. Skip it if you need many separate IPs for parallel accounts, because most plans ship one IPv4 and the shared-NAT path costs ¥599 to ¥3,999 a month. Skip it if you need a contractual uptime commitment or compensation for downtime, because none exists. Skip it if you want managed service.

| Alternative | Entry price | IP type | Note |
| --- | --- | --- | --- |
| VMISS | CAD $5.00/mo | Datacenter | CN2 GIA, AS9929 and CMIN2 on one machine |
| DMIT | $10.90/mo | Datacenter | Higher pricing, public SLA, strong network reputation |
| ResidentialVPS.com | ~$89.95/mo | Genuine residential | About ten times LisaHost's residential entry |
| BandwagonHost | — | Datacenter | Mature CN2 GIA, no residential angle |
| RackNerd | — | Datacenter | Cheapest raw specs, North America focused |
| Vultr, DigitalOcean | — | Datacenter | General cloud, no China routing |

## Pick by scenario

**Cheapest usable box, IP type irrelevant:** ¥199/year annual special at about ¥16 a month. Accept that the IP is not US-native and do not put a US TikTok account on it.

**US residential attribution on a budget:** ¥399/year on the 4837, New York or Chicago card, about ¥33 a month. This is the tier that makes the "dual-ISP residential" claim defensible.

**A workflow that gets checked for a home connection:** ¥169/month static VDS, and score the delivered IP within 24 hours because even this line has produced a 99 on IPQS.

**Low latency from mainland China:** Hong Kong CMI at ¥566/year, or CN2 GIA basic at ¥35/month, with the ¥2 one-day trial first so you are not guessing about your own route.

**Singapore, Taiwan, Vietnam, UK or Korea:** worth it for the local IP only. Plan the Hong Kong or Japan relay before you order, because those cards are not mainland-optimised.

Before you pay, confirm three things on the product page: whether the IP is native or residential rather than just "ISP", whether the refund goes to your payment method or to store credit, and whether a coupon code applies at checkout. A code widely circulated as TS-CBP205DQJE was tested in the cart in mid-November 2026 and showed a recurring 10% discount that stacks with the built-in quarterly and annual rates; treat it as valid only if the checkout accepts it.

👉 [Compare every LisaHost plan and start with the smallest commitment](https://lisahost.com/aff.php?aff=17785)
