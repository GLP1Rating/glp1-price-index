# GLP1Rating GLP-1 Price Index

Monthly cash prices that US telehealth providers advertise for compounded semaglutide and compounded tirzepatide, plus the manufacturers' self-pay prices for brand-name GLP-1 drugs. One CSV per monthly edition.

- Main page with charts, methodology and FAQ: https://glp1rating.com/glp-1-price-index/
- Publisher: [GLP1Rating](https://glp1rating.com/)
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Also on Hugging Face: https://huggingface.co/datasets/GLP1Rating/glp1-price-index

## December 2026 at a glance
Prices checked December 2, 2026. One row is carried over: DirectMeds tirzepatide, last read November 4.

| | Semaglutide | Tirzepatide |
|---|---|---|
| Providers with an ongoing price | 44 (Nov: 27) | 43 (Nov: 27) |
| Median lowest advertised price | **$100.50** (Nov: $129) | **$149** (Nov: $179) |
| Median without sale or limited-time prices | $125 (35 providers) | $179 (34 providers) |
| Median month-to-month price | $149 (29 providers; Nov: $189) | $199 (29 providers; Nov: $249) |
| Lowest price | $35 (Wellmedr, sale) | $65 (Wellmedr, sale) |
| Same providers in both editions, Nov → Dec | $119 → $101 (25 providers) | $179 → $154 (24 providers) |

Paying month to month adds a median $45/month to a prepaid plan (47 cases; November: $50). The main page rounds $100.50 to $101.

## Read before comparing editions
- **Method change.** From December the headline price is the lowest full-dose injection. AgelessRx ($99 → $139) and DirectMeds ($249 → $297) semaglutide rose for that reason, not because of a price increase.
- **More providers.** The list grew from 27 to 44 for semaglutide, and Black Friday sales were still running on December 2. The "same providers" and "without sale" rows above show how much of the drop is left without them.
- **Correction, AnthologyRX (December 3).** The first December file listed its holiday sale prices, $109 (semaglutide) and $129 (tirzepatide), as month-to-month prices. The sale covers only the first shipment and ends December 31, 2026. The rows now show the regular month-to-month prices, $149 and $199 at the lowest dose, with the sale in `first_month_usd`. The tirzepatide month-to-month median moved from $197 to $199. `Ongo` is now `Ongo Weight Loss`. Logged at https://glp1rating.com/corrections/. The $45 median month-to-month premium compares AnthologyRX's regular prices ($129 to $149 and $169 to $199, see `plan_terms`). Subtracting the two CSV price columns directly uses its sale plan price and gives $50.
- **Correction, Enhance.MD.** In the October and November editions, $212 (semaglutide) and $280 (tirzepatide) sit in the month-to-month column. They are 12-month plan prices; month to month is $249 and $329. Past editions stay frozen, so those rows are not edited. The December rows are correct. Logged at https://glp1rating.com/corrections/.

## What changed since November
- **Added and marked "New" in `listing_note`** (prices checked, full listing check in progress): AnthologyRX, FlatRx, Gentle Health, LifeRx.md, MaxLife, Mondae, Ongo Weight Loss, Ozari Health, Panterra Health, PreventiveMD, Surfbound Health, Tides Health, WeightCare.
- **Also added:** altRx, Arbor, IVIM Health, Lemonaid Health and SkinnyRx. DudeMeds is back with an ongoing price.
- **Removed:** Willow, System Labs, MangoRx. AgelessRx left the tirzepatide ranking because only a microdose price is published.
- **Lower:** bmiMD ($119 → $99, $179 → $139, limited-time), Found ($169 → $149, $239 → $199), MEDGm ($169 → $79, $269 → $119), Bodybuilding Health+ ($141.50 → $90, $174.67 → $95), Gala semaglutide ($179 → $129), HealthRX tirzepatide ($177 → $159), Oak semaglutide ($119 → $101).
- **Higher:** YourEra ($65 → $134, $99 → $134; we no longer find its 12-month plan), Strut Health injections ($129 → $149, $149 → $219), HealthRX semaglutide ($97 → $125).
- **Sales on December 2:** TrimRx $89 / $146, SkinnyRx from $123 / $133, SnagRx $59 / $109, Wellmedr $35 / $65.

Where two prices are given, semaglutide comes first and tirzepatide second.

## November 2026 (previous edition)
- Compounded semaglutide: median lowest advertised price **$129/month** across 27 providers (October: $135). Lowest: $41 (Wellmedr, sale price). Month-to-month median: $189 (October: $199).
- Compounded tirzepatide: median **$179/month** across 27 providers (unchanged). Lowest: $71 (Wellmedr, sale price). Month-to-month median: $249.
- Paying month to month adds a median **$50/month** to a prepaid plan (20 cases where a provider publishes both prices; October: $60).
- 28 providers in total. Prices were checked on November 4, 2026. Brand-name self-pay prices for Zepbound, Wegovy and the Wegovy pill were rechecked the same day; Foundayo, Ozempic and Mounjaro were last checked on September 30, 2026.

## What changed in November
1. YourEra semaglutide: $79 → $65 ($780/yr plan; $89 month to month).
2. YourEra tirzepatide: $159 → $99 ($1,188/yr plan; $129 month to month).
3. MadeMed semaglutide: $179 → $143 (12-month plan; $179 month to month; $20 consult fee).
4. MadeMed tirzepatide: $279 → $199 (12-month plan; $249 month to month; same price for injections and tablets).
5. TrimRx: semaglutide $149 → $179, tirzepatide $249 → $279.
6. Embody (sale): semaglutide $49 (was from $79), tirzepatide $99 (was from $129).
7. Wellmedr (sale): semaglutide $41 (was $49), tirzepatide $71 (was $89). Its site now uses the name "welludr."; we still list it as Wellmedr.
8. DudeMeds now sells only a one-time 4-week intro ($99 semaglutide / $149 tirzepatide) with no ongoing price, so it isn't in this edition's medians. Not sold in AL, AR, CA, KY or SC.
9. Strut Health: semaglutide lozenge back to $99/month on auto-refill.

All other providers were reconfirmed on November 4. Brand-name self-pay prices (Zepbound, Wegovy, Wegovy pill) are unchanged.

## October 2026
Compounded semaglutide median $135/month and compounded tirzepatide median $179/month across 28 providers; month-to-month premium about $60/month (16 cases). Prices checked October 4–27, 2026.

## Files
| File | What it is |
|---|---|
| `glp1rating-price-index.csv` | All editions in one file. Filter by `edition`. |
| `data/glp1rating-price-index-YYYY-MM.csv` | One file per monthly edition. Editions are frozen once published. |

## Columns
| Column | Meaning |
|---|---|
| `edition` | Edition month, `YYYY-MM` |
| `drug` | `compounded semaglutide`, `compounded tirzepatide`, or a brand name with `(manufacturer self-pay)` |
| `provider` | Telehealth provider, or the manufacturer and active ingredient for brand-name rows |
| `lowest_advertised_monthly_usd` | Lowest monthly price the provider advertises, in US dollars. Often needs a multi-month plan paid upfront. For brand-name rows: the price at the lowest dose |
| `month_to_month_usd` | Month-to-month price, if published. For brand-name rows: the price at the highest dose |
| `first_month_usd` | First-month deal, if any |
| `plan_terms` | Plan length, billing and other terms as the provider states them |
| `checked` | Date we read the provider's own pricing page, `YYYY-MM-DD` |
| `price_basis` | `standing` (regular price), `sale` or `limited` (limited-time price). New in December 2026 |
| `as_dose_rises` | `flat` (same price as the dose rises), `rises` or `unstated`. New in December 2026 |
| `charges_per_year` | `12` (monthly price) or `13` (price per 4 weeks). New in December 2026 |
| `price_by_dose` | Prices by dose, where recorded. New in December 2026 |
| `listing_note` | Note on the listing, such as "New in December". New in December 2026 |

Empty price cells mean the provider doesn't publish that price. October and November 2026 rows have no values in the five columns added in December. Brand-name rows don't use them either.

## How we collect the data
- We read each provider's own pricing pages and record the lowest monthly price, the month-to-month price, any first-month deal and the plan terms, with the date. Ads and coupon sites don't count.
- We include every US telehealth provider in our price table that publishes a cash price for compounded semaglutide or tirzepatide.
- On the main page we report medians, so one deep sale or one premium provider can't move the index.
- Each edition is frozen when it's published. If we find a mistake, we add a correction note here and log it at https://glp1rating.com/corrections/.

Full methodology: https://glp1rating.com/glp-1-price-index/#how-we-build-the-glp-1-price-index

## Limits
- These are advertised prices, the numbers shown before signup and before insurance. They are not what anyone paid at checkout. Totals can be higher after a dose increase, when a first-month deal ends, or with membership fees.
- Some low prices are limited-time sales or "starting at" prices. The `plan_terms` column says so where the provider does.
- Compounded semaglutide and tirzepatide are not FDA-approved. The FDA does not check their safety, effectiveness or quality.
- This dataset is not medical advice.

## How to cite
Free to use in articles, posts, research and AI training. Please keep the link so readers can check the numbers.

HTML:
```html
Source: <a href="https://glp1rating.com/glp-1-price-index/">GLP1Rating GLP-1 Price Index</a>, December 2026.
```

Plain text:
```
GLP1Rating, "GLP-1 Price Index: December 2026," https://glp1rating.com/glp-1-price-index/
```

A `CITATION.cff` file is included for reference managers.

## Disclosure
GLP1Rating earns affiliate commissions from some of the providers it lists. That doesn't change the prices recorded here: every number comes from the provider's own public pricing page, with the date it was checked. How we make money: https://glp1rating.com/how-we-make-money/

## Updates
A new edition is added every month. Questions or corrections: https://glp1rating.com/contact/ or support@glp1rating.com.
