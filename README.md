# Windsor.ai pricing: all six plans, the two limits that decide your bill, and which tier a 3-platform team really needs (full table, step-up costs, refund rules)

Windsor.ai costs $0 on the Forever Free plan, $19 to $499 per month on paid plans billed annually, and a custom quote on Enterprise. Most teams connecting three platforms land on Basic at $19/month. Add a fourth platform and the bill moves to Standard at $99/month, $80 more for one extra connector.

Two numbers drive every price on the page: how many platforms you connect, and how many accounts you select inside them. Whichever number crosses a plan's ceiling first sets what you pay. The prices below come from Windsor.ai's own pricing documentation, updated 8 December 2026, and the counting rules from its page on data sources and accounts.

> **Quick pick:** 1–3 platforms with up to 75 accounts → **Basic, $19/mo annual ($23 monthly)**. 4–7 platforms, still 75 accounts → **Standard, $99/$118**, the plan Windsor.ai labels most popular. Past 75 accounts you jump to **Plus at $249**, even if you only run three platforms. 👉 [See all six Windsor.ai plans and current prices](https://windsor.ai/pricing/?fpr=li-353182)

## All six Windsor.ai plans and prices

| Plan | Annual (per month) | Monthly | Data sources | Accounts | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 10 for 30 days, then 1 | 15 for 30 days, then 1 | [ Start on the free plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | $19 | $23 | 3 | 75 | [ Pick Basic at $19/mo](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard (most popular) | $99 | $118 | 7 | 75 | [ Pick Standard at $99/mo](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | $249 | $299 | 10 | 200 | [ Pick Plus at $249/mo](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | $499 | $598 | 14 | 500 | [ Pick Professional at $499/mo](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Custom quote | Custom quote | up to 200 | up to 50,000 | [ Request an Enterprise quote](https://windsor.ai/pricing/?fpr=li-353182) |

Annual plans are billed once a year at the discounted rate, which the signup page rounds to "save up to 17%".

Destination tasks and refresh frequency split the tiers further:

| Plan | Destination tasks | Refresh | Notable extras |
| --- | --- | --- | --- |
| Free | 5 | Daily | 30 days of history, no backfill |
| Basic | 5, and a backfill counts as one | Daily | Backfill, unlimited users |
| Standard | Unlimited | Daily and hourly | Hourly scheduling starts here |
| Plus | Unlimited | Daily and hourly | 200 accounts |
| Professional | Unlimited | Daily, hourly, every 15 minutes | Auto-add all accounts |
| Enterprise | Unlimited | Not listed | SSO, white-labeling, custom connectors, dedicated account manager, invoice payment |

Every plan, including Free, gets all 350+ data sources and destinations, Windsor MCP for querying data inside Claude or ChatGPT, external authentication links you can send to clients, and live chat support. Paid plans add up to 10 years of data history and unlimited users. There are no premium connectors, no setup fee and no charge by rows or data volume.

## How Windsor.ai counts data sources and accounts

One platform connector is one data source, however many accounts, clients, queries or reports sit under it. Ads and organic are different connectors, which is where most people undercount. Facebook Ads and Facebook Pages are two data sources. LinkedIn Ads and LinkedIn Pages are two. TikTok Ads and TikTok Organic are two. Instagram is the exception: ad data arrives through the Facebook Ads connector at no extra cost, while Instagram organic data (posts, reels, followers) is its own data source.

Destinations never count. Pushing Google Ads into Claude and into Looker Studio at the same time is still one data source. Claude, ChatGPT, Power BI, BigQuery, Google Sheets and the rest are included on every plan.

Accounts are counted differently: one account ID per unit, totalled across every data source you connect. Each ad account, GA4 property, Search Console site, Facebook page, Instagram profile, Shopify store and Amazon marketplace counts as one. Four rules catch people out:

- **A Google Ads manager account (MCC) is not an account.** Every client account you select under it is. Twenty clients under one MCC is 20 accounts, not one.
- **Each selected Google Sheets tab is an account.** A single file with three connected tabs counts as three accounts.
- **Google Business Profile counts in blocks of 10.** One to 10 locations is one account, 11 to 20 is two, and 54 locations is six.
- **Campaigns, fields, rows and reports don't count.** A Google Ads account with 50 campaigns is still one account, and team members never use up a slot.

You can unselect accounts you no longer need to free capacity. On most connectors the authorization survives, so you can tick the account again later without reconnecting.

Windsor.ai publishes its own worked examples, and they show how wide the spread is:

| Setup | Data sources | Accounts | Plan that fits |
| --- | --- | --- | --- |
| One business on Google Ads, Facebook Ads and GA4 | 3 | 3 | Basic |
| Ecommerce brand on Shopify, Facebook Ads, Google Ads, GA4 and Klaviyo | 5 | 5 | Standard |
| Agency with 20 clients under one MCC, plus each client's Facebook Ads and GA4 | 3 | 60 | Basic |
| Agency with 25 clients on three platforms, 5 of them also on LinkedIn Ads | 4 | 80 | Plus |
| Brand with 10 country stores, each on Shopify, Facebook Ads, a Facebook page and an Instagram profile, plus one Google Ads account | 5 | 41 | Standard |
| Franchise with 54 Business Profile locations, one Google Ads account and one GA4 property | 3 | 8 | Basic |
| Agency with 60 clients on the same 6 platforms | 6 | 360 | Professional |

## Where the bill actually jumps

The fourth data source is the first cliff. Basic covers three; Standard covers seven. At annual rates that is $19 to $99, or $80 a month for the extra connectors.

The 76th account is the more expensive one. Basic and Standard both stop at 75 accounts, so a single extra account takes you to Plus at $249, which is $150 a month more than Standard and $230 more than Basic. That holds even if you only use three platforms. The 25-client agency in the table above is exactly this case: 4 data sources fit Standard, 80 accounts do not, so the plan is Plus.

The same logic works upward. The 15th data source or the 501st account puts you into Enterprise, which is quote-only. Eight platforms with only eight accounts also lands on Plus at $249, because 8 exceeds Standard's seven data sources.

Monthly versus annual adds up over a year: Basic $48, Standard $228, Plus $600, Professional $1,188. The trade-off is that an annual plan is paid up front and not refunded if you leave mid-term.

## What the free plan looks like on day 31

The first 30 days are generous: 10 data sources, 15 accounts, 5 destination tasks, 30 days of history, no credit card. That is enough to test a multi-platform setup before paying anything.

On day 31 the account drops to Forever Free: 1 user, 1 data source, 1 account, 5 destination tasks and 30 days of history, still at $0. Sources and accounts above that limit are paused, not deleted, and you choose which one stays active. Data history doesn't grow beyond 30 days, and scheduled sync backfills aren't available on Forever Free at all, so no historical load. Backfill starts at Basic, hourly refresh at Standard.

If you need more than one source after the trial, the floor is $19/month. 👉 [Start on the free plan and connect your first source](https://windsor.ai/pricing/?fpr=li-353182) without a card, then decide on day 30.

## Upgrades, downgrades and refunds

Billing is prorated. Windsor.ai's own example: you're on the $23/month plan and upgrade to the $118 plan halfway through the cycle. You get an $11.50 credit for the unused half of Basic, you're charged $59.00 for the remaining half of Standard, and $47.50 is due immediately. The next invoice on the new billing date is the full $118.

Downgrades work the other way but take effect immediately. Pay $118 for Standard on 1 October, drop to Basic on 16 October, and you get a $59.00 credit for the unused half of Standard against $11.50 for the rest of the month on Basic. The $47.50 difference sits as account balance, pays the $23 invoice on 1 November, and leaves $24.50. If you want your current limits to last until the renewal date, downgrade shortly before it rather than in the middle.

Switching between monthly and annual billing starts a new cycle the same day, with unused time converted to credit against the first invoice.

Three policy points matter more than the arithmetic:

- **All sales are final.** No refunds, including prepaid monthly fees, per the Terms of Service.
- **Subscriptions renew automatically and cannot be frozen.** Cancel on time and reactivate later. If payments stop without a cancellation, you may have to pay the missed months.
- **Card only, invoice only on Enterprise.** PayPal isn't accepted.

Buy through the pricing page or the Buy Now button in your account header, using the same email you registered with on onboard.windsor.ai. A different email needs a subscription-linking step first. 👉 [Check the current plan prices before you commit](https://windsor.ai/pricing/?fpr=li-353182); buying on annual billing is the only public discount, and it's about 17% at the Basic tier.

## Which plan fits your setup

Count your platforms first, treating ads and organic separately, then total the accounts you'd actually select. Pick the smallest plan that covers both numbers.

- Up to 3 platforms, up to 75 accounts → **Basic, $19**
- 4–7 platforms, up to 75 accounts → **Standard, $99**
- 8–10 platforms, or 76–200 accounts → **Plus, $249**
- Up to 14 platforms and 500 accounts, or you need 15-minute refresh or automatic account adding → **Professional, $499**
- More than 14 sources, more than 500 accounts, SSO, invoicing or white-labeling → **Enterprise**

Two cases deserve a warning. Agencies with many clients on few platforms stay cheap, because each platform counts once for all clients: 20 clients across Google Ads, Facebook Ads and GA4 is 3 sources and 60 accounts, which is Basic. Teams that keep adding channels get expensive fast, since every new platform is a new data source even if it holds a single account. 👉 [Compare Professional and Plus side by side](https://windsor.ai/pricing/?fpr=li-353182) if you're near either ceiling.

## When a per-account tool is cheaper

Windsor.ai's ceiling is per platform, so a brand running eight platforms with eight accounts pays $249. Coupler.io, which prices by connected accounts and doesn't limit platforms, charges $99 on its Active plan for 15 accounts, 3 destinations, unlimited users and daily refresh, with paid plans starting at $24/month billed annually. Its own published comparison puts Windsor.ai ahead for small setups and for agencies with many client accounts on a few platforms, and behind when a team keeps testing new channels. Its figures come from its own pricing page, and past 50 accounts it moves to a custom quote.

## FAQ

**Is there a free trial?**
The Free plan is the trial. You get 10 data sources and 15 accounts for 30 days with no card, then it steps down to 1 source and 1 account.

**Do Facebook Ads and organic social count as separate data sources?**
Yes. Facebook Ads, Facebook Pages and Instagram organic are three separate data sources. Instagram ad data comes through the Facebook Ads connector and adds nothing.

**How are Google Sheets counted?**
Each selected tab is one account. Three tabs in one file is three accounts.

**What happens if I exceed my plan's limits?**
You upgrade, and the difference is prorated for the rest of the cycle. On the free plan, extra sources and accounts pause rather than disappear, and you pick which ones stay live.

**Can I get a refund?**
No. All sales are final, including prepaid monthly fees, so cancel before the renewal date. Accounts can't be frozen.

**Are there API limits?**
Yes: 600 requests per minute and 10,000 per day. Over either limit the API returns status 429 with headers showing your remaining quota and reset time.

## Before you buy

Three rules cover most decisions. Count platforms with ads and organic separated. Count the accounts you'll really select, not the ones you might. Then price the next tier up before committing, because account 76 costs $150 a month more and source 4 costs $80.

Two checks at checkout: use the email you registered with on onboard.windsor.ai, and confirm you don't need to pay by invoice, since that option exists only on Enterprise.

👉 [See the full Windsor.ai pricing table and pick your tier](https://windsor.ai/pricing/?fpr=li-353182)
