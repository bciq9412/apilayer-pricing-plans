# APILayer Review: Every Plan and Price, How the Free Tier Works, and What to Check Before You Subscribe

APILayer is a Vienna-based API company that builds and runs roughly two dozen data APIs — currency rates, stock market data, IP geolocation, email validation, flight tracking, news, weather, scraping — behind a single account and a single API key. You sign up once, copy one access key, and it works across every product they sell.

This review covers what the plans actually cost right now, what the free tier gives you, where the pricing has hidden edges (overage charges and renewal terms), and which situations push you toward a competitor instead. I earn a commission if you subscribe through the links in this article, so I've checked every number against APILayer's own product pages and I'll also tell you about the billing complaints that show up repeatedly in customer reviews — because if you get surprised by a renewal charge, that's a loss for both of us.

**Short version:** if you need two or three small data APIs and want one vendor, one dashboard, and a predictable monthly bill, APILayer is a good fit. If you need burst capacity above your plan's cap, a niche API they don't sell, or you're bad at remembering renewal dates, read the sections on overage pricing and cancellation before you pull out a credit card.

## APILayer pricing: the plans, side by side

There is no single APILayer pricing page. Each product carries its own tier table, so the price of "Professional" depends on which API you're buying. Here are the three most popular products with verified current prices, all billed monthly:

| Plan | Exchange Rate API | IPstack | Marketstack | Subscribe |
| --- | --- | --- | --- | --- |
| Free | $0 · 100 req/mo | $0 · 100 req/mo | $0 · 100 req/mo | [ Get a free key](https://apilayer.com?fpr=li-5f6bd9) |
| Entry paid (Starter / Basic) | $14.99 · 10,000 | $12.99 · 50,000 | $9.99 · 10,000 | [ Start on the entry tier](https://apilayer.com?fpr=li-5f6bd9) |
| Professional | $59.99 · 100,000 | $59.99 · 500,000 | $49.99 · 100,000 | [ See Professional tiers](https://apilayer.com?fpr=li-5f6bd9) |
| Top tier (Enterprise / Professional+ / Business) | $99.99 · 500,000 | $99.99 · 2,000,000 | $149.99 · 500,000 | [ Compare top tiers](https://apilayer.com?fpr=li-5f6bd9) |
| Custom volume | By quote | By quote | By quote | [ Reach the sales desk](https://apilayer.com?fpr=li-5f6bd9) |

A few things hold true across the whole catalog:

- **The free tier is 100 requests a month on every product**, resets monthly, and needs no credit card. It's sized for testing an endpoint, not for shipping on.
- **Four paid tiers before the custom tail**, and the top tier on most products lands between $99.99 and $149.99 a month.
- **Yearly billing is cheaper.** Marketstack prints yearly equivalents of $8.99, $43.99, and $127.99 for its three paid tiers; IPstack shows a yearly toggle labeled "Save up to 15%."
- **No public coupon codes exist.** APILayer doesn't run public promo codes, so the free tier is the only genuine $0 path — the paid discounts you'll see floating around on coupon sites can't be verified as working.

## What the per-product tiers actually buy you

The tier names and numbers repeat across products, but the features behind them don't. Two examples worth knowing before you pick a tier.

**Exchange Rate API** (the exchangerate.host product): the free plan gives you hourly updates and historical data. The Starter tier at $14.99 unlocks commercial use and the conversion endpoint. Professional at $59.99 moves updates to every 10 minutes and adds time series. Enterprise at $99.99 gets you 60-second updates — this is the tier you need if you're building anything where a stale rate matters.

**Marketstack** (stock data): real-time intraday prices for US markets only arrive at the Business tier, $149.99. Everything below is delayed or end-of-day. Commercial use rights only start at Enterprise, which is quote-based — so if you're embedding stock data into a paid product, the $149.99 tier alone isn't sufficient, and that catches people off guard.

**IPstack** (geolocation): the security module that flags VPNs, proxies, and threat indicators only switches on at Professional+ ($99.99, 2M requests). If you're buying IPstack for fraud detection rather than plain location lookup, the $59.99 tier doesn't include the feature you actually want.

One more structural note: this is the model where the finger points at one company. Every API listed is built and operated by APILayer itself (APILayer Data Products GmbH, registered in Vienna) — nothing is a third-party resale. When the data is wrong, there's one legal entity to hold accountable. Some procurement teams value that; consumers mostly don't care until something breaks.

## The free tier is genuinely usable

Sign up with Google, GitHub, or email, get your key from the dashboard, and make your first call — no card required. You get 100 requests a month on every product, simultaneously, on the same key. For evaluating whether the data quality fits your project, that's enough, and it's the right way to use this company given what I'm about to cover on billing.

The cap doesn't accumulate and there's no burst allowance above it on most products. One exception I found on the official Exchange Rate API page: after your monthly limit, extra requests are billed per call — $0.005996 on Starter, $0.0023996 on Professional, $0.00079992 on Enterprise. On the 100,000-request Professional plan, a 50% overrun adds roughly $120 to that month's bill. Check whether your specific product publishes overage rates before assuming a hard cap will protect you.

## The part of this APILayer review you should read twice: billing and renewal

The technical product gets mixed-to-decent marks. The billing side does not.

On Trustpilot, APILayer currently sits at 1.7 out of 5 from 64 reviews. Reading through them, the complaints cluster tightly around money rather than data quality:

- **Auto-renewal and cancellation.** Multiple reviewers report that subscriptions renewed without warning, that cancellation requests weren't processed even when the dashboard showed the package as canceled, and that refunds were refused. One reviewer from January 2025 describes canceling a paid plan, finding an annual renewal charge months later, and testing the self-service portal only to see the interface claim cancellation while the subscription stayed active.
- **Slow or absent support.** Several reviewers describe support replies that stall for days or weeks, and one May 2026 reviewer says they waited 12 days for a refund decision on a subscription they'd never actually used.
- **Unexpected overage charges.** An October 2024 reviewer reports nearly $600 in overage fees despite the company claiming usage notifications at 75%, 90%, and 100%.
- **Threats around non-renewal.** Two reviewers describe receiving legal-sounding threats over lapsed subscriptions, including one who deleted their account after a card expired and says they kept getting dunning emails afterward.

It's not uniformly negative. A November 2026 reviewer calls it a convenient option for development work and likes having multiple APIs from one place. On G2, a web developer at a small business praises the fast integration and documentation while criticizing pricing for small projects, and other titles there range from "Solves complex problem" to "Nasty legal threats." The pattern is consistent: the APIs mostly work as documented; the commercial machinery around them is where people get hurt.

None of this means you shouldn't subscribe. It means you should subscribe carefully:

1. **Start on the free tier.** No card, 100 requests, real data. Validate the product before any payment.
2. **Set a calendar reminder a week before any renewal or trial conversion date.** This is the single highest-leverage thing you can do, based on every complaint pattern above.
3. **Screenshot your cancellation** in the dashboard, and follow up by email to their published support address so you have a paper trail.
4. **Watch your usage dashboard** if your workload could approach the cap, so overage (where it applies) doesn't ambush you.

## When a competitor is the better call

APILayer's pitch is "one vendor, one key, predictable cost." That's not always the right shape:

- **You need burst capacity.** If your traffic spikes unpredictably, the request-cap model is a risk. Scraping-focused rivals like ScraperAPI, Bright Data, and Apify meter above their prepaid pools; APILayer largely doesn't.
- **You need an API they don't sell.** No AI generation, no sentiment analysis, no futures or tick-level market data. If your use case falls outside their catalog, the one-key convenience is irrelevant.
- **You want the widest catalog and accept variable quality.** RapidAPI lists thousands of third-party APIs under per-provider, usage-based pricing. You trade single-vendor accountability for breadth.
- **You need specialized depth in a category APILayer covers thinly.** For stock data specifically, Polygon.io, Alpha Vantage, and Finnhub compete directly with Marketstack. For email validation, ZeroBounce and Abstract API are established alternatives. For IP fraud scoring beyond geolocation, IPQualityScore goes deeper than IPstack's security module.

The honest framing: APILayer wins when you need several small APIs, want a fixed monthly line item, and prefer one contract to manage. It loses when you need one heavy API at scale or something niche nobody in their catalog carries.

## Who should subscribe, and who shouldn't

**Buy it if** you're a small team or solo developer wiring up two or three data sources — say, currency conversion plus IP lookup plus email validation — and you value one dashboard and one support contact over squeezing out the lowest per-request price. The entry tiers are cheap ($9.99–$14.99), the free tier lets you test everything first, and the uptime record the company advertises (99.99% site-wide, with a 99.9% SLA printed on IPstack's top tiers) is credible for this category.

**Skip it if** your usage is spiky, your product needs commercial-use rights on Marketstack data at the $149.99 tier or below, or you know from experience that you won't track a renewal date. The billing complaints on Trustpilot are too numerous and too consistent to wave away, and they're almost all avoidable with a free-tier-first approach and a calendar reminder.

If that description fits what you're building, the free key costs you nothing and nothing renews until you choose a paid plan:

👉 [Create a free APILayer account and test every API](https://apilayer.com?fpr=li-5f6bd9)

## Quick answers

**Is APILayer legit?** It's a real, registered Austrian company operating since years and running 24 first-party APIs with around 211,000 active developers and 5.1 billion API calls a month by its own reporting. The legitimacy question in reviews is really about billing practices, which is why the renewal advice above matters.

**How many APIs are included with one account?** 24 active products across finance, geolocation, aviation, news, weather, validation, and scraping, all on one access key.

**Can I cancel?** Yes, through the dashboard — but review the complaints about cancellations not sticking, keep email confirmation of anything you cancel, and cancel well before the renewal date.

**Is there a discount?** No public coupon codes are currently verifiable. Yearly billing (up to ~15% off) is the reliable discount path, and the free tier is the only genuinely free option.
