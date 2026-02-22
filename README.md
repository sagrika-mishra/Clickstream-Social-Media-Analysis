# HaggisBus: Clickstream and Social Media Analysis
HaggisBus, Scotland's largest touring company, runs three active paid campaigns - Facebook Ads, LinkedIn Ads, and Partner Website Ads - alongside organic traffic from search, social shares, and direct visits. Each channel drives visitors to the website, but traffic volume alone does not equal revenue. Visitors move through a sequence of pages before completing a booking, and a drop-off at any stage represents lost revenue. This analysis uses clickstream data - the full page-by-page path each visitor followed, to evaluate campaign effectiveness, locate where revenue is being lost in the funnel, understand why visitors abandon, and determine which channels genuinely deserve credit for conversions.

## Business Question:
*Which marketing channels are driving real bookings for HaggisBus, and where in the customer journey is revenue being lost before visitors convert?*

Although most businesses measure marketing by volume involving how many clicks, how many impressions, how much traffic, it doesnt contrbute to quality. This business question addresses not just which channels drive traffic but which ones drive bookings. By calculating the revenue lost it reframes the drop-offs into a financial problem. Stakeholders include marketing teams, product/UX team, CMO, and finance teams. This analysis mirrors 4 distinct pillars of real marketing analytics:
1. Channel Performance Analytics: evaluating which traffic sources and paid campaigns deliver the highest quality visitors.
2. Funnel and Conversion Rate Optimisation (CRO): measuring drop-off at each stage of the purchase journey and quantifying the revenue impact.
3. Customer Journey and Behavioural Analytics: examining the full clickstream path to understand sequences of behaviour, not just individual page metrics.
4. Marketing Attribution Modelling: determining which channels deserve credit for conversions when multiple touchpoints exist.

## Dataset:
| Field | Description |
|---|---|
| Source | Traffic origin - facebook_advert, linkedin_advert, partner_advert, direct, search, facebook_share, linkedin_share |
| Platform | Visitor device - windows, mac, ios, android, unknown |
| Clickstream | Full ordered sequence of pages visited per session (variable length, 1–18 pages) |

**160,400 sessions** | **9 unique pages** | **7 traffic sources** | **5 platforms**
*Average booking value assumed at £150 for revenue quantification throughout*

## Analysis Workflow:
The analysis is structured as a progressive investigation where each step answers a question raised by the one before it. Ad campaign and traffic source performance establish which channels bring quality visitors and which bring browsers. The funnel analysis locates precisely where revenue is being lost across the purchase journey, and the journey path analysis explains why, revealing which page sequences lead to conversion and which lead to abandonment. Exit rate analysis by platform determines whether each drop-off is a content problem affecting everyone or a device-specific technical issue. Blog performance is evaluated for its contribution to purchase intent, and attribution modelling completes the picture by identifying which channels truly deserve credit for conversions and what the budget implications are.

## Key Insights:
**1. LinkedIn Ads is the most efficient paid channel at 25.2% conversion** despite being the smallest by volume (2,000 visitors). Its professional audience aligns closely with the HaggisBus buyer profile. It is currently the most underfunded paid channel relative to its performance.
**2. Facebook Ads is not driving bookings.** With a 42.6% bounce rate and 0.93% conversion from 10,000 visitors, the campaign is generating visibility but not revenue. The audience being reached does not match the buyer profile and budget here is largely wasted in its current form.
**3. £4,993,050 in potential revenue is lost at the Pricing → Purchase Start stage alone** the largest single drop-off in the funnel, where 33,287 visitors reviewed the price but chose not to begin checkout. Total revenue at risk across all four funnel stages is £13,710,000.
**4. The contact_us page has a 77% exit rate across all platforms.** Visitors seeking help before purchasing are not finding the confidence or clarity they need. This is the most actionable single-page fix on the site and affects every user regardless of device.
**5. iOS users exit at the address entry stage at 36.3% — more than double the desktop rate of 16%.** This device-specific friction affects 55% of all site traffic and represents approximately £421,500 in recoverable revenue from existing visitors without any additional marketing spend.

## Recommendations:
| Priority | Action | Impact |
|---|---|---|
| 1 | Add trust signals, social proof, and value clarity to the **pricing page** | £4,993,050 at risk at this stage alone |
| 2 | Fix the **contact_us page** — add live chat or pre-purchase FAQ | 77% exit rate, high-intent visitors lost without support |
| 3 | Fix **mobile checkout** — add Apple Pay, resolve iOS address entry form | £421,500 recoverable from existing traffic |
| 4 | **Scale LinkedIn Ads** budget | Most efficient paid channel, 25.2% conversion, currently underfunded |
| 5 | Fix **Partner Ads checkout** journey | 70.9% purchase start rate — intended buyers are already there |
| 6 | **Restructure Facebook Ads** targeting | 42.6% bounce rate — wrong audience being reached |
| 7 | Produce more content in the style of **blog_2** | Converts at 17.6% vs blog_1's 9.6% — nearly double |
| 8 | **Invest in loyalty and referral programmes** for direct traffic | Highest converting channel at 31.7% — growing it costs less than paid acquisition |


*This project is part of a marketing analytics portfolio demonstrating clickstream analysis, funnel revenue quantification, customer journey path analysis, and attribution modelling applied to a real-world tourism business context.*