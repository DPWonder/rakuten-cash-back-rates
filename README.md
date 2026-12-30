# Rakuten cash back rates, read daily

One CSV of the headline cash back rate Rakuten shows at about 500 US stores, read once a day since November 24, 2026. The list grew as stores were added: 70 stores on the first day, 170 from November 29, and about 500 from December 3.

- **File:** [`rakuten-rates.csv`](rakuten-rates.csv), columns `date,store,rate`
- **Updated:** every morning, about 6 AM Pacific
- **Published by:** [Worth the Fee](https://itsworththefee.com), an independent site of short, sourced answers about travel cards and cash back programs

## What a row means

```
2026-11-30,Kate Spade,20%
2026-11-30,Best Buy,Up to 6%
2026-11-30,REI,None
```

- `rate` is the headline rate in the title of the store's public page on rakuten.com on that day.
- `Up to 8%` means the top category earns 8%; most items at that store earn less.
- `None` means Rakuten showed no cash back that day (including "Coupons Only" stores).
- A few stores show a dollar amount instead of a percentage.

## How it is read

A script opens each store's public Rakuten page once a day and records the rate in the page title. Nothing is typed by hand. Rates can change within a day, can differ between members, and the rate shown when you activate is the one that counts. A store missing on a day means its page could not be read that day.

"Highest" or "lowest" in anything built from this file means highest or lowest since the first reading, not ever.

## The same data, as pages

- [Today's rate at every store](https://itsworththefee.com/rakuten-cash-back-rates-today-by-store/)
- [Which stores are at their highest rate today](https://itsworththefee.com/rakuten-stores-at-highest-rate-today/)
- [Rate history for every store](https://itsworththefee.com/rakuten-rate-history/)
- [When Rakuten rates change](https://itsworththefee.com/when-do-rakuten-cash-back-rates-change/)

Rakuten's bonus for new members, read the same way every morning, has its own file: [rakuten-sign-up-bonus](https://github.com/DPWonder/rakuten-sign-up-bonus).

## Using it

Free to use under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Worth the Fee" with a link to https://itsworththefee.com/rakuten-rate-history/.

Worth the Fee is not affiliated with Rakuten. Its site earns from disclosed referral links; this file contains none.

Corrections: team@itsworththefee.com
