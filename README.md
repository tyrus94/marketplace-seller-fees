# Marketplace Seller Fees

Open reference dataset of marketplace, payment processor and ecommerce seller fee schedules for the **US, UK, Australia and Canada**, maintained by [SellerFeeClear](https://sellerfeeclear.com).

Every rate in this repository is transcribed from the fee tables published on [sellerfeeclear.com](https://sellerfeeclear.com), which are based on each platform's published fee schedule. Nothing here is estimated by us beyond what those pages state. Each schedule links the calculator page it came from and the official platform fee page that calculator cites.

- Machine-readable data: [`data/fees.json`](data/fees.json)
- Full calculator reference on the site: https://sellerfeeclear.com/llms-full.txt
- Method, rounding and what is left out: https://sellerfeeclear.com/how-we-calculate-fees/
- Snapshot date: 2026-12-19

## Contents

1. [Platforms and markets covered](#platforms-and-markets-covered)
2. [Quick-reference fee table](#quick-reference-fee-table)
3. [Fee schedules by platform](#fee-schedules-by-platform)
4. [Formulas](#formulas)
5. [Worked examples](#worked-examples)
6. [Data format (`data/fees.json`)](#data-format-datafeesjson)
7. [Comparison calculators](#comparison-calculators)
8. [Official sources](#official-sources)
9. [License and disclaimer](#license-and-disclaimer)

## Platforms and markets covered

| Platform | Group | Markets (currency) |
| --- | --- | --- |
| eBay | Marketplaces | US (USD), UK (GBP), AU (AUD), CA (CAD) |
| eBay Motors | Marketplaces | US (USD), UK (GBP) |
| Etsy | Marketplaces | US (USD), UK (GBP) |
| Amazon | Marketplaces | US (USD), UK (GBP), AU (AUD), CA (CAD) |
| Shopify | Ecommerce platforms | US (USD), UK (GBP), AU (AUD) |
| PayPal | Payment processors | US (USD), UK (GBP), AU (AUD), CA (CAD) |
| Stripe | Payment processors | US (USD), UK (GBP), AU (AUD), CA (CAD) |
| Square | Payment processors | US (USD), AU (AUD), CA (CAD) |
| Cash App | Payment processors | US (USD) |
| Venmo | Payment processors | US (USD) |
| Wise | Payment processors | US (USD) |
| Depop | Marketplaces | US (USD), AU (AUD) |
| Poshmark | Marketplaces | US (USD) |
| Mercari | Marketplaces | US (USD) |
| Whatnot | Marketplaces | US (USD), UK (GBP) |
| Grailed | Marketplaces | US (USD) |
| StockX | Marketplaces | US (USD) |
| GOAT | Marketplaces | US (USD) |
| Reverb | Marketplaces | US (USD) |
| Discogs | Marketplaces | US (USD) |
| TCGplayer | Marketplaces | US (USD) |
| TikTok Shop | Marketplaces | US (USD) |
| Facebook Marketplace | Marketplaces | US (USD) |
| Vinted | Marketplaces | UK (GBP) |
| Upwork | Freelance, creator and digital | US (USD) |
| Fiverr | Freelance, creator and digital | US (USD) |
| Gumroad | Freelance, creator and digital | US (USD) |
| Patreon | Freelance, creator and digital | US (USD) |
| Amazon KDP | Freelance, creator and digital | US (USD) |
| Steam | Freelance, creator and digital | US (USD) |
| Airbnb | Hosting, events and tickets | US (USD) |
| Eventbrite | Hosting, events and tickets | US (USD) |
| StubHub | Hosting, events and tickets | US (USD) |

33 platforms, 53 platform-market schedules.

## Quick-reference fee table

Headline seller fees only. Category tiers, plan differences, optional ads and tax on fees are in the full schedules below and in `data/fees.json`.

| Platform | Market | Headline fee | Calculator |
| --- | --- | --- | --- |
| eBay | US | No Store or Starter (Most categories): 13.60% up to $7,500, then 2.35%, plus $0.30 / $0.40 per order; No Store or Starter (Books, movies and music): 15.30% up to $7,500, then 2.35% | [eBay Fee Calculator](https://sellerfeeclear.com/ebay-fee-calculator/) |
| eBay | UK | Private seller (Most categories (not vehicles)): No final value fee and no regulatory operating fee; Business seller (Clothes, shoes and accessories): 11.90% plus £0.30 / £0.40 per order | [eBay Fee Calculator UK](https://sellerfeeclear.com/uk/ebay-fee-calculator/) |
| eBay | AU | Free selling (Eligible AU sellers at or under A$25,000): No final value fee. International sales fee 3.00% incl. GST if posted overseas; Pro Starter (All standard categories): 13.40% up to A$4,000, then 2.50%, plus A$0.30 per order. Incl. GST | [eBay Fee Calculator Australia](https://sellerfeeclear.com/au/ebay-fee-calculator/) |
| eBay | CA | Most categories (No Store): 13.6% up to C$7,500, then 2.35%; Per-order fee (C$10 threshold): C$0.30 / C$0.40 | [eBay Fee Calculator Canada](https://sellerfeeclear.com/ca/ebay-fee-calculator/) |
| eBay Motors | US | Vehicle listing ($15,000 or less): $34 package, no final value fee; Vehicle listing (Over $15,000): $79 package, no final value fee | [eBay Motors Fee Calculator](https://sellerfeeclear.com/ebay-motors-fee-calculator/) |
| eBay Motors | UK | Vehicle parts (Business seller): 9.5% up to £750, then 3%; Tyres, sat nav, power tools (Business seller): 6.9% up to £750, then 3% | [eBay Motors Fees UK: Vehicle Parts Calculator](https://sellerfeeclear.com/uk/ebay-motors-fee-calculator/) |
| Etsy | US | Listing fee (Each listing): $0.20; Transaction fee (Item price plus shipping. US sales tax is excluded): 6.50% | [Etsy Fee Calculator](https://sellerfeeclear.com/etsy-fee-calculator/) |
| Etsy | UK | Listing fee (Billed as $0.20 USD): Shown as £0.16 until you edit it to the amount on your payment account; Transaction fee (Item price plus postage): 6.50% | [Etsy UK Fee Calculator](https://sellerfeeclear.com/uk/etsy-fee-calculator/) |
| Amazon | US | Referral (Most categories): 15%, minimum $0.30; Referral (Clothing and accessories): 5% at $15 or less, 10% above $15 up to $20, 17% above $20 | [Amazon FBA Calculator](https://sellerfeeclear.com/amazon-fba-calculator/) |
| Amazon | UK | Referral (Most categories): 15%, minimum £0.25, on the price excluding VAT when you are VAT-registered; Referral (Clothing and accessories): 5% up to £15, 10% up to £20, 15% above. FBA above £40: 15% to £40 then 7% | [Amazon FBA Calculator UK](https://sellerfeeclear.com/uk/amazon-fba-calculator/) |
| Amazon | AU | Uses Amazon AU AUD referral fee tiers (6%-15%), AU FBA size/weight fulfillment brackets, and 10% GST extraction. | [Amazon Australia FBA Calculator](https://sellerfeeclear.com/au/amazon-fba-calculator/) |
| Amazon | CA | Referral (Most categories): By category, minimum C$0.40; FBA fulfilment (Standard, first 100 g): C$5.92 | [Amazon FBA Calculator Canada](https://sellerfeeclear.com/ca/amazon-fba-calculator/) |
| Shopify | US | Basic online card (US): 2.9% + $0.30; Third-party fee (Basic): 2% | [Shopify Fee Calculator](https://sellerfeeclear.com/shopify-fee-calculator/) |
| Shopify | UK | Basic online card (UK cards): 2% + 25p; Third-party fee (Basic): 2% | [Shopify Fee Calculator UK](https://sellerfeeclear.com/uk/shopify-fee-calculator/) |
| Shopify | AU | Basic online card (Domestic): 1.7% + 30¢; Third-party fee (Basic): 2% | [Shopify Fee Calculator Australia](https://sellerfeeclear.com/au/shopify-fee-calculator/) |
| PayPal | US | PayPal Checkout / Buttons (Domestic commercial): 3.49% + $0.49; Standard card checkout (Domestic): 2.99% + $0.49 | [PayPal Fee Calculator](https://sellerfeeclear.com/paypal-fee-calculator/) |
| PayPal | UK | Domestic commercial and PayPal Checkout (UK sender): 2.90% + £0.30; Card-funded guest checkout (UK): 1.20% + £0.30 | [PayPal Fee Calculator UK](https://sellerfeeclear.com/uk/paypal-fee-calculator/) |
| PayPal | AU | Domestic commercial (AUD): 2.9% + A$0.30; International (Added): 1% | [PayPal Fee Calculator Australia](https://sellerfeeclear.com/au/paypal-fee-calculator/) |
| PayPal | CA | Domestic commercial (CAD): 2.9% + C$0.30; Pay Later (CAD): 4.9% + C$0.30 | [PayPal Fee Calculator Canada](https://sellerfeeclear.com/ca/paypal-fee-calculator/) |
| Stripe | US | Online card (Domestic): 2.9% + $0.30; Link (Domestic card): 2.9% + $0.30 | [Stripe Fee Calculator](https://sellerfeeclear.com/stripe-fee-calculator/) |
| Stripe | UK | UK cards (Standard): 1.5% + 20p; International cards (Standard): 3.15% + 20p | [Stripe Fee Calculator UK](https://sellerfeeclear.com/uk/stripe-fee-calculator/) |
| Stripe | AU | Domestic cards (AUD): 1.65% + A$0.30; International cards (AUD): 3.5% + A$0.30 | [Stripe Fee Calculator Australia](https://sellerfeeclear.com/au/stripe-fee-calculator/) |
| Stripe | CA | Domestic cards (CAD): 2.9% + C$0.30; International cards (Added): 0.8% | [Stripe Fee Calculator Canada](https://sellerfeeclear.com/ca/stripe-fee-calculator/) |
| Square | US | Square Free (Tap, dip or swipe): 2.6% + $0.15; Square Free (Online checkout and invoices): 3.3% + $0.30 | [Square Fee Calculator](https://sellerfeeclear.com/square-fee-calculator/) |
| Square | AU | In-person (AUD): 1.6%; Online, manual, invoice (AUD): 2.2% | [Square Fee Calculator Australia](https://sellerfeeclear.com/au/square-fee-calculator/) |
| Square | CA | In-person credit (CAD): 2.5%; Online (CAD): 2.8% + C$0.30 | [Square Fee Calculator Canada](https://sellerfeeclear.com/ca/square-fee-calculator/) |
| Cash App | US | Business payment (Received from Cash App): 2.6% + $0.15; Tap to Pay (Card tap): 3% | [Cash App Fee Calculator](https://sellerfeeclear.com/cash-app-fee-calculator/) |
| Venmo | US | Goods and services (Personal account): 2.99%; Business profile (Standard): 1.9% + $0.10 | [Venmo Fee Calculator](https://sellerfeeclear.com/venmo-fee-calculator/) |
| Wise | US | Models Wise's transparent low-cost transfer fee (fixed + % by corridor, ~0.33%-0.70%) vs PayPal's ~3-4% FX markup. | [Wise Fee Calculator](https://sellerfeeclear.com/wise-fee-calculator/) |
| Depop | US | Selling fee (US sellers): 0%; Payment processing (Item + shipping + tax): 3.3% + $0.45 | [Depop Fee Calculator](https://sellerfeeclear.com/depop-fee-calculator/) |
| Depop | AU | Selling fee (AU sellers): 0%; Payment processing (Item + postage + tax): 2.6% + A$0.30 | [Depop Fee Calculator Australia](https://sellerfeeclear.com/au/depop-fee-calculator/) |
| Poshmark | US | Seller fee (Under $15): $2.95; Seller fee ($15 or more): 20% | [Poshmark Fee Calculator](https://sellerfeeclear.com/poshmark-fee-calculator/) |
| Mercari | US | Selling fee (Item + buyer-paid shipping): 10%; Seller processing (Current published listings): None | [Mercari Fee Calculator](https://sellerfeeclear.com/mercari-fee-calculator/) |
| Whatnot | US | Commission (Item price only): From 8%, coins from 4%; Processing (Order total): 2.9% + $0.30 | [Whatnot Fee Calculator](https://sellerfeeclear.com/whatnot-fee-calculator/) |
| Whatnot | UK | Commission (Item price only): From 6.67%, coins from 4%; Processing (Order total): 2.42% + £0.25, plus VAT | [Whatnot Fee Calculator UK](https://sellerfeeclear.com/uk/whatnot-fee-calculator/) |
| Grailed | US | Commission (Under $120): 6%, minimum $1.99; Commission ($120 or more): 9% | [Grailed Fee Calculator](https://sellerfeeclear.com/grailed-fee-calculator/) |
| StockX | US | Transaction (Level 1 to Level 5): 9% down to 7%; Processing (Verified Marketplace): 3% | [StockX Fee Calculator](https://sellerfeeclear.com/stockx-fee-calculator/) |
| GOAT | US | Commission (Good standing): 9.5%; Seller fee (US prepaid label): $5.00 | [GOAT Fee Calculator](https://sellerfeeclear.com/goat-fee-calculator/) |
| Reverb | US | Selling fee (Sale including shipping): 5%, min $0.50, max $500; Processing (Order including tax): 3.19% + $0.49 | [Reverb Fee Calculator](https://sellerfeeclear.com/reverb-fee-calculator/) |
| Discogs | US | Selling fee (Item + shipping): 9%, min $0.10, max $150; PayPal (Optional): PayPal Checkout rates | [Discogs Fee Calculator](https://sellerfeeclear.com/discogs-fee-calculator/) |
| TCGplayer | US | Applies 10.25% marketplace commission (capped at $50/item) + 2.5% + $0.30 payment processing + TCGplayer Direct option + envelope shipping. | [TCGplayer Fee Calculator](https://sellerfeeclear.com/tcgplayer-fee-calculator/) |
| TikTok Shop | US | Referral (Most categories): 6%; Referral (Reduced categories): 5% | [TikTok Shop Fee Calculator](https://sellerfeeclear.com/tiktok-shop-fee-calculator/) |
| Facebook Marketplace | US | Applies Facebook Marketplace's 10% selling fee ($0.80 minimum) on shipped orders vs 0% on local pickup. | [Facebook Marketplace Fee Calculator](https://sellerfeeclear.com/facebook-marketplace-fee-calculator/) |
| Vinted | UK | Seller commission (UK): 0%; Buyer Protection (Buyer pays): 5% + £0.70 | [Vinted UK Fee Calculator](https://sellerfeeclear.com/uk/vinted-fee-calculator/) |
| Upwork | US | Calculates Upwork's freelancer service fee (default 10%, adjustable 0-15%) + Connects cost + reverse gross-up bid calculator. | [Upwork Fee Calculator](https://sellerfeeclear.com/upwork-fee-calculator/) |
| Fiverr | US | Applies flat 20% seller deduction (including on buyer tips) and reverse formula List Price = Target Net / 0.80. | [Fiverr Fee Calculator](https://sellerfeeclear.com/fiverr-fee-calculator/) |
| Gumroad | US | Models Gumroad's 10% + $0.50 direct sale fee + Stripe/PayPal processing vs 30% Gumroad Discover marketplace fee. | [Gumroad Fee Calculator](https://sellerfeeclear.com/gumroad-fee-calculator/) |
| Patreon | US | Models Patreon's 10% platform fee (legacy 8%/12% toggle) + standard (2.9%+$0.30) vs micropayment (5%+$0.10) + Apple 30% iOS in-app fee warning. | [Patreon Fee Calculator](https://sellerfeeclear.com/patreon-fee-calculator/) |
| Amazon KDP | US | Models KDP 70% ($2.99-$9.99 minus $0.15/MB delivery) vs 35% eBook tiers and 60% paperback/hardcover minus per-page print cost. | [Amazon KDP Royalty Calculator](https://sellerfeeclear.com/amazon-kdp-royalty-calculator/) |
| Steam | US | Models Steam's 30% cut (<$10M), 25% ($10M-$50M), 20% (>$50M) + ~10% regional VAT/tax + ~8% refund rate + optional 5% Unreal royalty. | [Steam Revenue Calculator](https://sellerfeeclear.com/steam-revenue-calculator/) |
| Airbnb | US | Split-fee host (Host share): 3%; Split-fee guest (Guest share): About 14.1% | [Airbnb Host Fee Calculator](https://sellerfeeclear.com/airbnb-host-fee-calculator/) |
| Eventbrite | US | Ticketing (Paid tickets): 3.7% + $1.79; Payment processing (Paid tickets): 2.9% | [Eventbrite Fee Calculator](https://sellerfeeclear.com/eventbrite-fee-calculator/) |
| StubHub | US | Applies StubHub's ~10% seller fee (adjustable by event/seller tier) and reverse-calculates list price to break even on ticket cost. | [StubHub Fee Calculator](https://sellerfeeclear.com/stubhub-fee-calculator/) |

## Fee schedules by platform

### Marketplaces

#### eBay

**US (USD)** · [eBay Fee Calculator](https://sellerfeeclear.com/ebay-fee-calculator/) · Source: eBay US selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| No Store or Starter | Most categories | 13.60% up to $7,500, then 2.35%, plus $0.30 / $0.40 per order |
| No Store or Starter | Books, movies and music | 15.30% up to $7,500, then 2.35% |
| No Store or Starter | Athletic shoes | 8% at $150 or more (no per-order fee); otherwise 13.60% |
| Basic Store and above | Most categories | 12.70% up to $2,500, then 2.35% |
| Basic Store and above | Cameras, phones, computers, consoles | 9.35% up to $2,500, then 2.35% |
| Either tier | Promoted Listings | The ad rate you set, on item price plus shipping |

Category rates (eBay US), from the category calculator pages:

| Category | Seller tier / condition | Rate |
| --- | --- | --- |
| Athletic shoes | Total $150 or more | 8% (7% with Basic Store), no per-order fee |
| Athletic shoes | Total under $150 | 13.6% (12.7% with Basic Store) plus per-order fee |
| Trading cards | No Store or Starter | 13.25% up to $7,500, then 2.35% |
| Trading cards | Basic Store or above | 12.35% up to $2,500, then 2.35% |
| Watches | No Store or Starter | 15% to $1,000, 6.5% to $7,500, then 3% |
| Watches | Basic Store or above | 12.5% to $1,000, 4% to $5,000, then 3% |
| Jewelry | Total $5,000 or less | 15% (13% with Basic Store) |
| Jewelry | Total over $5,000 | 9% (7% with Basic Store) |
| Handbags | Total $2,000 or less | 15% (13% with Basic Store) |
| Handbags | Total over $2,000 | 9% (7% with Basic Store) |
| Guitars and basses | No Store | 6.7% up to $7,500, then 2.35% |
| Guitars and basses | Basic Store | 6.7% up to $2,500, then 2.35% |
| Books and media | No Store | 15.3% up to $7,500, then 2.35% |
| Books and media | Basic Store | 15.3% up to $2,500, then 2.35% |
| Coins and paper money | No Store | 13.25% up to $7,500, then 2.35% |
| Bullion | No Store | 13.6% at $7,500 or less, 7% above |
| Most categories | No Store | 13.6% up to $7,500, then 2.35% |
| Sneakers | $150 switch | 8% at $150+, otherwise 13.6% |

Official fee pages: [www.ebay.com](https://www.ebay.com/help/selling/fees-credits-invoices/fee-tables?id=4822) · [www.ebay.com](https://www.ebay.com/help/selling/fees-credits-invoices/store-fees?id=4809)

**UK (GBP)** · [eBay Fee Calculator UK](https://sellerfeeclear.com/uk/ebay-fee-calculator/) · Source: eBay UK fees for business sellers

| Fee | Applies to | Rate |
| --- | --- | --- |
| Private seller | Most categories (not vehicles) | No final value fee and no regulatory operating fee |
| Business seller | Clothes, shoes and accessories | 11.90% plus £0.30 / £0.40 per order |
| Business seller | Business, office and industrial | 12.50% |
| Business seller | Jewellery and watches | 14.90% up to £1,000, then 4% |
| Business seller | Regulatory operating fee | 0.35% of the total amount of the sale |
| Business seller | VAT on fees | 20% added when the VAT-on-fees option is on. Published rates are ex-VAT |

Official fee pages: [www.ebay.co.uk](https://www.ebay.co.uk/help/selling/fees-credits-invoices/fees-business-sellers?id=4809) · [www.ebay.co.uk](https://www.ebay.co.uk/help/selling/fees-credits-invoices/selling-fees-private-sellers?id=4822) · [www.ebay.co.uk](https://www.ebay.co.uk/sellercentre/news/2024-february/regulatory-operating-fee)

**AU (AUD)** · [eBay Fee Calculator Australia](https://sellerfeeclear.com/au/ebay-fee-calculator/) · Source: eBay Australia Pro selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Free selling | Eligible AU sellers at or under A$25,000 | No final value fee. International sales fee 3.00% incl. GST if posted overseas |
| Pro Starter | All standard categories | 13.40% up to A$4,000, then 2.50%, plus A$0.30 per order. Incl. GST |
| Pro Basic | Technology devices (tier 1) | 8.03% up to A$4,000, then 2.75%, plus A$0.33 per order |
| Pro Basic | Most other categories (tier 2) | 11.44% up to A$4,000, then 2.75% |
| Pro Featured | Most other categories (tier 2) | 10.34% up to A$4,000, then 2.75% |
| Pro Anchor | Most other categories (tier 2) | 9.68% up to A$4,000, then 2.75% |
| Any Pro plan | International sales fee | 1.10% incl. GST when the buyer is outside Australia |

Official fee pages: [www.ebay.com.au](https://www.ebay.com.au/help/selling-fees/selling/selling-fees?id=4822) · [www.ebay.com.au](https://www.ebay.com.au/help/selling/fees-credits-invoices/ebay-stores-selling-fees-registered-business?id=4809)

**CA (CAD)** · [eBay Fee Calculator Canada](https://sellerfeeclear.com/ca/ebay-fee-calculator/) · Source: eBay Canada selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Most categories | No Store | 13.6% up to C$7,500, then 2.35% |
| Per-order fee | C$10 threshold | C$0.30 / C$0.40 |

Official fee pages: [www.ebay.ca](https://www.ebay.ca/help/selling/fees-credits-invoices/selling-fees?id=4822)

Related: [eBay Profit Calculator](https://sellerfeeclear.com/ebay-profit-calculator/) · [eBay Shipping Calculator](https://sellerfeeclear.com/ebay-shipping-calculator/)

Category calculators: [eBay Sneaker Fee Calculator](https://sellerfeeclear.com/ebay-sneaker-fee-calculator/) · [eBay Trading Card Fee Calculator](https://sellerfeeclear.com/ebay-trading-card-fee-calculator/) · [eBay Watch Fee Calculator](https://sellerfeeclear.com/ebay-watch-fee-calculator/) · [eBay Jewelry Fee Calculator](https://sellerfeeclear.com/ebay-jewelry-fee-calculator/) · [eBay Handbag Fee Calculator](https://sellerfeeclear.com/ebay-handbag-fee-calculator/) · [eBay Guitar Fee Calculator](https://sellerfeeclear.com/ebay-guitar-fee-calculator/) · [eBay Book and Media Fee Calculator](https://sellerfeeclear.com/ebay-book-media-fee-calculator/) · [eBay Coin and Bullion Fee Calculator](https://sellerfeeclear.com/ebay-coin-bullion-fee-calculator/) · [eBay Fees by Category](https://sellerfeeclear.com/ebay-fees-by-category/)

#### eBay Motors

**US (USD)** · [eBay Motors Fee Calculator](https://sellerfeeclear.com/ebay-motors-fee-calculator/) · Source: eBay Motors vehicle fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Vehicle listing | $15,000 or less | $34 package, no final value fee |
| Vehicle listing | Over $15,000 | $79 package, no final value fee |
| Parts | No Store | 13.6% up to $7,500, then 2.35% |

Official fee pages: [www.ebay.com](https://www.ebay.com/help/selling/fees-credits-invoices/fees-selling-vehicles-ebay-motors?id=4127)

**UK (GBP)** · [eBay Motors Fees UK: Vehicle Parts Calculator](https://sellerfeeclear.com/uk/ebay-motors-fee-calculator/) · Source: eBay UK business fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Vehicle parts | Business seller | 9.5% up to £750, then 3% |
| Tyres, sat nav, power tools | Business seller | 6.9% up to £750, then 3% |

Official fee pages: [www.ebay.co.uk](https://www.ebay.co.uk/help/selling/fees-credits-invoices/business-fees?id=4809)

#### Etsy

**US (USD)** · [Etsy Fee Calculator](https://sellerfeeclear.com/etsy-fee-calculator/) · Source: Etsy Fees & Payments Policy

| Fee | Applies to | Rate |
| --- | --- | --- |
| Listing fee | Each listing | $0.20 |
| Transaction fee | Item price plus shipping. US sales tax is excluded | 6.50% |
| Payment processing | US bank, on the order including tax | 3% + $0.25 |
| Offsite Ads | Attributed order. Every shop is enrolled by default. Opt out only if the shop has always made less than $10,000 USD in any 365 days | 15%, or 12% once the shop has made $10,000 USD or more in any 365 days. Capped at $100 USD |

Official fee pages: [help.etsy.com](https://help.etsy.com/hc/en-gb/articles/1500011073202-What-is-a-Regulatory-Operating-Fee) · [www.etsy.com](https://www.etsy.com/legal/etsy-payments/) · [www.etsy.com](https://www.etsy.com/legal/fees/)

**UK (GBP)** · [Etsy UK Fee Calculator](https://sellerfeeclear.com/uk/etsy-fee-calculator/) · Source: Etsy UK fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Listing fee | Billed as $0.20 USD | Shown as £0.16 until you edit it to the amount on your payment account |
| Transaction fee | Item price plus postage | 6.50% |
| Payment processing | UK bank | 4% + £0.20 |
| Regulatory operating fee | Item price plus postage | 0.48% |
| Offsite Ads | Attributed order. Every shop is enrolled by default. Opt out only if the shop has always made less than $10,000 USD in any 365 days | 15% or 12%. Capped at $100 USD, about £78.75 at the European Central Bank rate (approximate) |
| VAT on fees | When the VAT option is on | 20% of Etsy fees |

Official fee pages: [www.etsy.com](https://www.etsy.com/legal/fees/)

Related: [Etsy Profit Calculator](https://sellerfeeclear.com/etsy-profit-calculator/)

#### Amazon

**US (USD)** · [Amazon FBA Calculator](https://sellerfeeclear.com/amazon-fba-calculator/) · Source: Amazon US selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Referral | Most categories | 15%, minimum $0.30 |
| Referral | Clothing and accessories | 5% at $15 or less, 10% above $15 up to $20, 17% above $20 |
| Referral | Consumer electronics and computers | 8%, minimum $0.30 |
| Referral | Electronics accessories | 15% up to $100, then 8% |
| FBA fulfilment | Non-apparel, non-peak, from the current published schedule | By size tier and the $10 / $50 price bands, plus a 3.5% fuel and logistics surcharge |
| Monthly storage | Standard-size, per cubic foot | $0.78 Jan–Sep, $2.40 Oct–Dec |

Official fee pages: [sell.amazon.com](https://sell.amazon.com/pricing) · [sellingpartners.aboutamazon.com](https://sellingpartners.aboutamazon.com/update-to-u-s-referral-and-fulfillment-by-amazon-fees-for-2026)

**UK (GBP)** · [Amazon FBA Calculator UK](https://sellerfeeclear.com/uk/amazon-fba-calculator/) · Source: Amazon UK selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Referral | Most categories | 15%, minimum £0.25, on the price excluding VAT when you are VAT-registered |
| Referral | Clothing and accessories | 5% up to £15, 10% up to £20, 15% above. FBA above £40: 15% to £40 then 7% |
| Referral | Consumer electronics and computers | 7%, minimum £0.25 |
| Fulfilment | Local FBA, from the current published schedule | Size-tier rate plus a 2% fuel and logistics surcharge |
| Monthly storage | Standard-size, per cubic foot | £0.76 Jan–Sep, £1.51 Oct–Dec |
| VAT on fees | Not VAT-registered | 20% added to Amazon fees. VAT-registered sellers see it as reclaimable |

Official fee pages: [m.media-amazon.com](https://m.media-amazon.com/images/G/02/sell/images/261014-FBA-Rate-Card-EN.pdf) · [sell.amazon.co.uk](https://sell.amazon.co.uk/pricing)

**AU (AUD)** · [Amazon Australia FBA Calculator](https://sellerfeeclear.com/au/amazon-fba-calculator/) · Source: Amazon Australia selling fees

Model as described on the calculator page: Uses Amazon AU AUD referral fee tiers (6%-15%), AU FBA size/weight fulfillment brackets, and 10% GST extraction.

Official fee pages: [sell.amazon.com.au](https://sell.amazon.com.au/pricing)

**CA (CAD)** · [Amazon FBA Calculator Canada](https://sellerfeeclear.com/ca/amazon-fba-calculator/) · Source: Amazon Canada pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Referral | Most categories | By category, minimum C$0.40 |
| FBA fulfilment | Standard, first 100 g | C$5.92 |

Official fee pages: [sell.amazon.ca](https://sell.amazon.ca/pricing)

Related: [Amazon Profit Calculator](https://sellerfeeclear.com/amazon-profit-calculator/)

#### Depop

**US (USD)** · [Depop Fee Calculator](https://sellerfeeclear.com/depop-fee-calculator/) · Source: Depop seller fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Selling fee | US sellers | 0% |
| Payment processing | Item + shipping + tax | 3.3% + $0.45 |
| Boost | Optional | 12% |

Official fee pages: [depophelp.zendesk.com](https://depophelp.zendesk.com/hc/en-gb/articles/360001791127-Seller-fees-and-charges)

**AU (AUD)** · [Depop Fee Calculator Australia](https://sellerfeeclear.com/au/depop-fee-calculator/) · Source: Depop seller fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Selling fee | AU sellers | 0% |
| Payment processing | Item + postage + tax | 2.6% + A$0.30 |
| Boost | Optional | 8% |

Official fee pages: [depophelp.zendesk.com](https://depophelp.zendesk.com/hc/en-gb/articles/360001791127-Seller-fees-and-charges)

#### Poshmark

**US (USD)** · [Poshmark Fee Calculator](https://sellerfeeclear.com/poshmark-fee-calculator/) · Source: Poshmark fee policy

| Fee | Applies to | Rate |
| --- | --- | --- |
| Seller fee | Under $15 | $2.95 |
| Seller fee | $15 or more | 20% |

Official fee pages: [poshmark.com](https://poshmark.com/fee_policy)

#### Mercari

**US (USD)** · [Mercari Fee Calculator](https://sellerfeeclear.com/mercari-fee-calculator/) · Source: Mercari selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Selling fee | Item + buyer-paid shipping | 10% |
| Seller processing | Current published listings | None |

Official fee pages: [www.mercari.com](https://www.mercari.com/us/help_center/article/169/)

#### Whatnot

**US (USD)** · [Whatnot Fee Calculator](https://sellerfeeclear.com/whatnot-fee-calculator/) · Source: Whatnot seller fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Commission | Item price only | From 8%, coins from 4% |
| Processing | Order total | 2.9% + $0.30 |

Official fee pages: [help.whatnot.com](https://help.whatnot.com/hc/en-us/articles/4847069165965)

**UK (GBP)** · [Whatnot Fee Calculator UK](https://sellerfeeclear.com/uk/whatnot-fee-calculator/) · Source: Whatnot seller fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Commission | Item price only | From 6.67%, coins from 4% |
| Processing | Order total | 2.42% + £0.25, plus VAT |

Official fee pages: [help.whatnot.com](https://help.whatnot.com/hc/en-us/articles/4847069165965)

#### Grailed

**US (USD)** · [Grailed Fee Calculator](https://sellerfeeclear.com/grailed-fee-calculator/) · Source: Grailed fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Commission | Under $120 | 6%, minimum $1.99 |
| Commission | $120 or more | 9% |
| Processing | US Stripe onboarded | 3.49% + $0.49 |

Official fee pages: [support.grailed.com](https://support.grailed.com/hc/en-us/articles/30282580172045-What-are-the-fees)

#### StockX

**US (USD)** · [StockX Fee Calculator](https://sellerfeeclear.com/stockx-fee-calculator/) · Source: StockX seller fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Transaction | Level 1 to Level 5 | 9% down to 7% |
| Processing | Verified Marketplace | 3% |
| Minimum seller fee | US | $5.00 |

Official fee pages: [stockx.com](https://stockx.com/help/articles/what-are-stockxs-fees-for-sellers)

#### GOAT

**US (USD)** · [GOAT Fee Calculator](https://sellerfeeclear.com/goat-fee-calculator/) · Source: GOAT commissions

| Fee | Applies to | Rate |
| --- | --- | --- |
| Commission | Good standing | 9.5% |
| Seller fee | US prepaid label | $5.00 |
| Cash out | Standard | 2.9% |

Official fee pages: [support.goat.com](https://support.goat.com/hc/en-us/articles/115004770888-What-are-the-commissions-for-selling-on-GOAT)

#### Reverb

**US (USD)** · [Reverb Fee Calculator](https://sellerfeeclear.com/reverb-fee-calculator/) · Source: Reverb selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Selling fee | Sale including shipping | 5%, min $0.50, max $500 |
| Processing | Order including tax | 3.19% + $0.49 |

Official fee pages: [help.reverb.com](https://help.reverb.com/hc/en-us/articles/40917652290843-What-fees-will-I-pay-for-selling-on-Reverb)

#### Discogs

**US (USD)** · [Discogs Fee Calculator](https://sellerfeeclear.com/discogs-fee-calculator/) · Source: Discogs selling fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Selling fee | Item + shipping | 9%, min $0.10, max $150 |
| PayPal | Optional | PayPal Checkout rates |

Official fee pages: [support.discogs.com](https://support.discogs.com/hc/en-us/articles/360007521674-What-Are-The-Fees-For-Selling-On-Discogs-)

#### TCGplayer

**US (USD)** · [TCGplayer Fee Calculator](https://sellerfeeclear.com/tcgplayer-fee-calculator/) · Source: TCGplayer seller fees

Model as described on the calculator page: Applies 10.25% marketplace commission (capped at $50/item) + 2.5% + $0.30 payment processing + TCGplayer Direct option + envelope shipping.

Official fee pages: [seller.tcgplayer.com](https://seller.tcgplayer.com/fees)

#### TikTok Shop

**US (USD)** · [TikTok Shop Fee Calculator](https://sellerfeeclear.com/tiktok-shop-fee-calculator/) · Source: TikTok Shop referral fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Referral | Most categories | 6% |
| Referral | Reduced categories | 5% |

Official fee pages: [seller-us.tiktok.com](https://seller-us.tiktok.com/university/essay?knowledge_id=5988482086864682&lang=en)

#### Facebook Marketplace

**US (USD)** · [Facebook Marketplace Fee Calculator](https://sellerfeeclear.com/facebook-marketplace-fee-calculator/) · Source: Facebook Marketplace selling fees

Model as described on the calculator page: Applies Facebook Marketplace's 10% selling fee ($0.80 minimum) on shipped orders vs 0% on local pickup.

Official fee pages: [www.facebook.com](https://www.facebook.com/help/449101635835192)

#### Vinted

**UK (GBP)** · [Vinted UK Fee Calculator](https://sellerfeeclear.com/uk/vinted-fee-calculator/) · Source: Vinted UK fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Seller commission | UK | 0% |
| Buyer Protection | Buyer pays | 5% + £0.70 |

Official fee pages: [www.vinted.co.uk](https://www.vinted.co.uk/help/342)

### Ecommerce platforms

#### Shopify

**US (USD)** · [Shopify Fee Calculator](https://sellerfeeclear.com/shopify-fee-calculator/) · Source: Shopify pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Basic online card | US | 2.9% + $0.30 |
| Third-party fee | Basic | 2% |
| Grow online card | US | 2.7% + $0.30 *(from [/shopify-profit-margin-calculator/](https://sellerfeeclear.com/shopify-profit-margin-calculator/))* |
| Advanced online card | US | 2.5% + $0.30 *(from [/shopify-profit-margin-calculator/](https://sellerfeeclear.com/shopify-profit-margin-calculator/))* |

Official fee pages: [www.shopify.com](https://www.shopify.com/pricing)

**UK (GBP)** · [Shopify Fee Calculator UK](https://sellerfeeclear.com/uk/shopify-fee-calculator/) · Source: Shopify UK pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Basic online card | UK cards | 2% + 25p |
| Third-party fee | Basic | 2% |

Official fee pages: [www.shopify.com](https://www.shopify.com/uk/pricing)

**AU (AUD)** · [Shopify Fee Calculator Australia](https://sellerfeeclear.com/au/shopify-fee-calculator/) · Source: Shopify Australia pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Basic online card | Domestic | 1.7% + 30¢ |
| Third-party fee | Basic | 2% |

Official fee pages: [www.shopify.com](https://www.shopify.com/au/pricing)

Related: [Shopify Profit Margin Calculator](https://sellerfeeclear.com/shopify-profit-margin-calculator/)

### Payment processors

#### PayPal

**US (USD)** · [PayPal Fee Calculator](https://sellerfeeclear.com/paypal-fee-calculator/) · Source: PayPal US merchant fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| PayPal Checkout / Buttons | Domestic commercial | 3.49% + $0.49 |
| Standard card checkout | Domestic | 2.99% + $0.49 |
| Invoicing | PayPal Checkout on an invoice | 3.49% + $0.49 |
| Invoicing | Card, Apple Pay or other wallets | 2.99% + $0.49 |
| QR code | In person | 2.29% + $0.09 |
| International | Added to the domestic rate | 1.50% |
| Currency conversion | Published spread, estimate | 3.00% of the amount |

Official fee pages: [www.paypal.com](https://www.paypal.com/us/business/paypal-business-fees)

**UK (GBP)** · [PayPal Fee Calculator UK](https://sellerfeeclear.com/uk/paypal-fee-calculator/) · Source: PayPal UK merchant fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Domestic commercial and PayPal Checkout | UK sender | 2.90% + £0.30 |
| Card-funded guest checkout | UK | 1.20% + £0.30 |
| QR code | £10.01 and above | 1.50% + £0.10 |
| QR code | £10.00 and below | 2.00% + £0.05 |
| International | EEA sender, added | 1.29% |
| International | All other markets, added | 1.99% |
| Currency conversion | Business conversion spread, estimate | 3% above the base exchange rate |

Official fee pages: [www.paypal.com](https://www.paypal.com/uk/business/paypal-business-fees)

**AU (AUD)** · [PayPal Fee Calculator Australia](https://sellerfeeclear.com/au/paypal-fee-calculator/) · Source: PayPal Australia fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Domestic commercial | AUD | 2.9% + A$0.30 |
| International | Added | 1% |

Official fee pages: [www.paypal.com](https://www.paypal.com/au/business/paypal-business-fees)

**CA (CAD)** · [PayPal Fee Calculator Canada](https://sellerfeeclear.com/ca/paypal-fee-calculator/) · Source: PayPal Canada fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Domestic commercial | CAD | 2.9% + C$0.30 |
| Pay Later | CAD | 4.9% + C$0.30 |

Official fee pages: [www.paypal.com](https://www.paypal.com/ca/business/paypal-business-fees)

Related: [PayPal Goods & Services Fee Calculator](https://sellerfeeclear.com/paypal-goods-and-services-fee-calculator/) · [PayPal International Fee Calculator](https://sellerfeeclear.com/paypal-international-fee-calculator/)

#### Stripe

**US (USD)** · [Stripe Fee Calculator](https://sellerfeeclear.com/stripe-fee-calculator/) · Source: Stripe payment method pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Online card | Domestic | 2.9% + $0.30 |
| Link | Domestic card | 2.9% + $0.30 |
| Manually entered card | Added to the card rate | 0.5% |
| International card | Added | 1.5% |
| Currency conversion | Added | 1% |
| ACH Direct Debit | Standard settlement | 0.8%, capped at $5.00 |

Official fee pages: [stripe.com](https://stripe.com/payments/pricing) · [stripe.com](https://stripe.com/pricing/local-payment-methods)

**UK (GBP)** · [Stripe Fee Calculator UK](https://sellerfeeclear.com/uk/stripe-fee-calculator/) · Source: Stripe UK pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| UK cards | Standard | 1.5% + 20p |
| International cards | Standard | 3.15% + 20p |

Official fee pages: [stripe.com](https://stripe.com/gb/pricing)

**AU (AUD)** · [Stripe Fee Calculator Australia](https://sellerfeeclear.com/au/stripe-fee-calculator/) · Source: Stripe Australia pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Domestic cards | AUD | 1.65% + A$0.30 |
| International cards | AUD | 3.5% + A$0.30 |

Official fee pages: [stripe.com](https://stripe.com/au/pricing)

**CA (CAD)** · [Stripe Fee Calculator Canada](https://sellerfeeclear.com/ca/stripe-fee-calculator/) · Source: Stripe Canada pricing

| Fee | Applies to | Rate |
| --- | --- | --- |
| Domestic cards | CAD | 2.9% + C$0.30 |
| International cards | Added | 0.8% |

Official fee pages: [stripe.com](https://stripe.com/en-ca/pricing)

#### Square

**US (USD)** · [Square Fee Calculator](https://sellerfeeclear.com/square-fee-calculator/) · Source: Square payment fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Square Free | Tap, dip or swipe | 2.6% + $0.15 |
| Square Free | Online checkout and invoices | 3.3% + $0.30 |
| Square Free | Keyed-in or card on file | 3.5% + $0.15 |
| Square Plus | Tap, dip or swipe | 2.5% + $0.15 |
| Square Plus | Online checkout and invoices | 2.9% + $0.30 |
| Square Premium | Tap, dip or swipe | 2.4% + $0.15 |
| All plans | Keyed-in or card on file | 3.5% + $0.15 |

Official fee pages: [squareup.com](https://squareup.com/us/en/payments/our-fees)

**AU (AUD)** · [Square Fee Calculator Australia](https://sellerfeeclear.com/au/square-fee-calculator/) · Source: Square Australia fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| In-person | AUD | 1.6% |
| Online, manual, invoice | AUD | 2.2% |

Official fee pages: [squareup.com](https://squareup.com/au/en/payments/our-fees)

**CA (CAD)** · [Square Fee Calculator Canada](https://sellerfeeclear.com/ca/square-fee-calculator/) · Source: Square Canada fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| In-person credit | CAD | 2.5% |
| Online | CAD | 2.8% + C$0.30 |

Official fee pages: [squareup.com](https://squareup.com/ca/en/payments/our-fees)

#### Cash App

**US (USD)** · [Cash App Fee Calculator](https://sellerfeeclear.com/cash-app-fee-calculator/) · Source: Cash App fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Business payment | Received from Cash App | 2.6% + $0.15 |
| Tap to Pay | Card tap | 3% |

Official fee pages: [cash.app](https://cash.app/help/us/en-us/6521-fees)

#### Venmo

**US (USD)** · [Venmo Fee Calculator](https://sellerfeeclear.com/venmo-fee-calculator/) · Source: Venmo fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Goods and services | Personal account | 2.99% |
| Business profile | Standard | 1.9% + $0.10 |
| Tap to Pay | Business | 2.29% + $0.09 |

Official fee pages: [venmo.com](https://venmo.com/legal/fees/)

#### Wise

**US (USD)** · [Wise Fee Calculator](https://sellerfeeclear.com/wise-fee-calculator/) · Source: Wise pricing

Model as described on the calculator page: Models Wise's transparent low-cost transfer fee (fixed + % by corridor, ~0.33%-0.70%) vs PayPal's ~3-4% FX markup.

Official fee pages: [wise.com](https://wise.com/us/pricing/)

### Freelance, creator and digital

#### Upwork

**US (USD)** · [Upwork Fee Calculator](https://sellerfeeclear.com/upwork-fee-calculator/) · Source: Upwork fees

Model as described on the calculator page: Calculates Upwork's freelancer service fee (default 10%, adjustable 0-15%) + Connects cost + reverse gross-up bid calculator.

Official fee pages: [www.upwork.com](https://www.upwork.com/legal#fees)

#### Fiverr

**US (USD)** · [Fiverr Fee Calculator](https://sellerfeeclear.com/fiverr-fee-calculator/) · Source: Fiverr payment terms

Model as described on the calculator page: Applies flat 20% seller deduction (including on buyer tips) and reverse formula List Price = Target Net / 0.80.

Official fee pages: [www.fiverr.com](https://www.fiverr.com/legal-portal/legal-terms/payment-terms-of-service)

#### Gumroad

**US (USD)** · [Gumroad Fee Calculator](https://sellerfeeclear.com/gumroad-fee-calculator/) · Source: Gumroad pricing

Model as described on the calculator page: Models Gumroad's 10% + $0.50 direct sale fee + Stripe/PayPal processing vs 30% Gumroad Discover marketplace fee.

Official fee pages: [gumroad.com](https://gumroad.com/pricing)

#### Patreon

**US (USD)** · [Patreon Fee Calculator](https://sellerfeeclear.com/patreon-fee-calculator/) · Source: Patreon fees

Model as described on the calculator page: Models Patreon's 10% platform fee (legacy 8%/12% toggle) + standard (2.9%+$0.30) vs micropayment (5%+$0.10) + Apple 30% iOS in-app fee warning.

Official fee pages: [support.patreon.com](https://support.patreon.com/hc/en-us/articles/11111747095181)

#### Amazon KDP

**US (USD)** · [Amazon KDP Royalty Calculator](https://sellerfeeclear.com/amazon-kdp-royalty-calculator/) · Source: Amazon KDP royalties

Model as described on the calculator page: Models KDP 70% ($2.99-$9.99 minus $0.15/MB delivery) vs 35% eBook tiers and 60% paperback/hardcover minus per-page print cost.

Official fee pages: [kdp.amazon.com](https://kdp.amazon.com/help/topic/G200634560)

#### Steam

**US (USD)** · [Steam Revenue Calculator](https://sellerfeeclear.com/steam-revenue-calculator/) · Source: Steam revenue share

Model as described on the calculator page: Models Steam's 30% cut (<$10M), 25% ($10M-$50M), 20% (>$50M) + ~10% regional VAT/tax + ~8% refund rate + optional 5% Unreal royalty.

Official fee pages: [partner.steamgames.com](https://partner.steamgames.com/doc/finance/payments_salesreporting)

### Hosting, events and tickets

#### Airbnb

**US (USD)** · [Airbnb Host Fee Calculator](https://sellerfeeclear.com/airbnb-host-fee-calculator/) · Source: Airbnb host fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Split-fee host | Host share | 3% |
| Split-fee guest | Guest share | About 14.1% |
| Host-only | PMS-connected | 14% to 16% |

Official fee pages: [www.airbnb.com](https://www.airbnb.com/help/article/1857)

Related: [Airbnb Profit Calculator](https://sellerfeeclear.com/airbnb-profit-calculator/)

#### Eventbrite

**US (USD)** · [Eventbrite Fee Calculator](https://sellerfeeclear.com/eventbrite-fee-calculator/) · Source: Eventbrite fees

| Fee | Applies to | Rate |
| --- | --- | --- |
| Ticketing | Paid tickets | 3.7% + $1.79 |
| Payment processing | Paid tickets | 2.9% |

Official fee pages: [www.eventbrite.com](https://www.eventbrite.com/help/en-us/articles/755615/how-much-does-it-cost-to-use-eventbrite/)

#### StubHub

**US (USD)** · [StubHub Fee Calculator](https://sellerfeeclear.com/stubhub-fee-calculator/) · Source: StubHub seller fees

Model as described on the calculator page: Applies StubHub's ~10% seller fee (adjustable by event/seller tier) and reverse-calculates list price to break even on ticket cost.

Official fee pages: [www.stubhub.com](https://www.stubhub.com/sell)

## Formulas

From the SellerFeeClear method page:

- Money is calculated in cents (or pence) and rounded half-up to two decimal places.
- A percentage fee uses the fee basis the official page describes. On eBay that basis includes the item, the shipping or postage the buyer pays, and sales tax where the US table says so.
- A fixed per-order or per-payment fee is added after the percentage, including the threshold eBay uses for orders of 10.00 or less.
- Profit is the amount received minus fees, minus the costs entered. Margin is profit divided by that revenue.
- Custom or negotiated rates, insertion and upgrade fees, dispute fees and seller-level penalties are not modelled.

Common formulas:

```
fee          = rate x fee basis + fixed fee
net payout   = amount received - fees - costs
price needed = (target net + fixed fee + costs) / (1 - rate)
```

The last line is the reverse ("what should I charge to clear X") calculation used by the payment and profit calculators.

## Worked examples

These are the worked examples published for each calculator on sellerfeeclear.com. The "Amount" column is the headline input for that row. The calculator's other inputs stay at their defaults, described in the "Default inputs on page" column, so the result is the net take-home after fees **and** any default shipping, item cost or tax. Check the linked page for the full line-by-line receipt.

| Calculator | Default inputs on page | Amount | Fees | Result |
| --- | --- | --- | --- | --- |
| [eBay Fee Calculator](https://sellerfeeclear.com/ebay-fee-calculator/) | $50 item + $5 shipping + $4.40 sales tax | $50.00 | $8.48 | $22.52 |
| [eBay Fee Calculator](https://sellerfeeclear.com/ebay-fee-calculator/) | $50 item + $5 shipping + $4.40 sales tax | $100.00 | $15.28 | $65.72 |
| [eBay Fee Calculator UK](https://sellerfeeclear.com/uk/ebay-fee-calculator/) | £40 item + £3.50 postage, business seller, VAT on fees | £50.00 | £8.35 | £30.35 |
| [eBay Fee Calculator UK](https://sellerfeeclear.com/uk/ebay-fee-calculator/) | £40 item + £3.50 postage, business seller, VAT on fees | £100.00 | £15.70 | £73.00 |
| [eBay Fee Calculator Australia](https://sellerfeeclear.com/au/ebay-fee-calculator/) | A$80 item + A$10 postage on Pro Starter | A$50.00 | A$8.34 | A$17.66 |
| [eBay Fee Calculator Australia](https://sellerfeeclear.com/au/ebay-fee-calculator/) | A$80 item + A$10 postage on Pro Starter | A$100.00 | A$15.04 | A$60.96 |
| [eBay Fee Calculator Canada](https://sellerfeeclear.com/ca/ebay-fee-calculator/) | C$100 most-categories sale, no Store | C$50.00 | C$7.20 | C$42.80 |
| [eBay Fee Calculator Canada](https://sellerfeeclear.com/ca/ebay-fee-calculator/) | C$100 most-categories sale, no Store | C$100.00 | C$14.00 | C$86.00 |
| [eBay Motors Fee Calculator](https://sellerfeeclear.com/ebay-motors-fee-calculator/) | $12,000 vehicle listing | $50.00 | $34.00 | $16.00 |
| [eBay Motors Fee Calculator](https://sellerfeeclear.com/ebay-motors-fee-calculator/) | $12,000 vehicle listing | $100.00 | $34.00 | $66.00 |
| [eBay Motors Fees UK: Vehicle Parts Calculator](https://sellerfeeclear.com/uk/ebay-motors-fee-calculator/) | £100 vehicle part, business seller, VAT on fees | £50.00 | £6.40 | £43.60 |
| [eBay Motors Fees UK: Vehicle Parts Calculator](https://sellerfeeclear.com/uk/ebay-motors-fee-calculator/) | £100 vehicle part, business seller, VAT on fees | £100.00 | £12.30 | £87.70 |
| [Etsy Fee Calculator](https://sellerfeeclear.com/etsy-fee-calculator/) | $40 item + $5 shipping, US bank, listing fee included | $50.00 | $5.68 | $33.32 |
| [Etsy Fee Calculator](https://sellerfeeclear.com/etsy-fee-calculator/) | $40 item + $5 shipping, US bank, listing fee included | $100.00 | $10.43 | $78.57 |
| [Etsy UK Fee Calculator](https://sellerfeeclear.com/uk/etsy-fee-calculator/) | £40 sale, £5 postage, VAT on fees on | £50.00 | £7.68 | £47.32 |
| [Etsy UK Fee Calculator](https://sellerfeeclear.com/uk/etsy-fee-calculator/) | £40 sale, £5 postage, VAT on fees on | £100.00 | £14.27 | £90.73 |
| [Amazon FBA Calculator](https://sellerfeeclear.com/amazon-fba-calculator/) | $25 item, small standard, 5 oz, most categories | $50.00 | $11.36 | $29.14 |
| [Amazon FBA Calculator](https://sellerfeeclear.com/amazon-fba-calculator/) | $25 item, small standard, 5 oz, most categories | $100.00 | $19.13 | $71.37 |
| [Amazon FBA Calculator UK](https://sellerfeeclear.com/uk/amazon-fba-calculator/) | £50 clothing item, standard envelope, 180 g | £50.00 | £10.79 | £23.21 |
| [Amazon FBA Calculator UK](https://sellerfeeclear.com/uk/amazon-fba-calculator/) | £50 clothing item, standard envelope, 180 g | £100.00 | £14.99 | £69.01 |
| [Amazon Australia FBA Calculator](https://sellerfeeclear.com/au/amazon-fba-calculator/) | A$50 Home and Kitchen item, 0.5 kg standard parcel | A$50.00 | A$14.73 | A$35.27 |
| [Amazon Australia FBA Calculator](https://sellerfeeclear.com/au/amazon-fba-calculator/) | A$50 Home and Kitchen item, 0.5 kg standard parcel | A$100.00 | A$21.88 | A$78.12 |
| [Amazon FBA Calculator Canada](https://sellerfeeclear.com/ca/amazon-fba-calculator/) | C$50 standard item, 400 g, Everything Else | C$50.00 | C$14.63 | C$35.37 |
| [Amazon FBA Calculator Canada](https://sellerfeeclear.com/ca/amazon-fba-calculator/) | C$50 standard item, 400 g, Everything Else | C$100.00 | C$22.13 | C$77.87 |
| [Shopify Fee Calculator](https://sellerfeeclear.com/shopify-fee-calculator/) | $100 Basic plan online card payment | $50.00 | $1.75 | $48.25 |
| [Shopify Fee Calculator](https://sellerfeeclear.com/shopify-fee-calculator/) | $100 Basic plan online card payment | $100.00 | $3.20 | $96.80 |
| [Shopify Fee Calculator UK](https://sellerfeeclear.com/uk/shopify-fee-calculator/) | £100 Basic plan online card payment | £50.00 | £1.25 | £48.75 |
| [Shopify Fee Calculator UK](https://sellerfeeclear.com/uk/shopify-fee-calculator/) | £100 Basic plan online card payment | £100.00 | £2.25 | £97.75 |
| [Shopify Fee Calculator Australia](https://sellerfeeclear.com/au/shopify-fee-calculator/) | A$100 Basic plan online card payment | A$50.00 | A$1.15 | A$48.85 |
| [Shopify Fee Calculator Australia](https://sellerfeeclear.com/au/shopify-fee-calculator/) | A$100 Basic plan online card payment | A$100.00 | A$2.00 | A$98.00 |
| [PayPal Fee Calculator](https://sellerfeeclear.com/paypal-fee-calculator/) | $100 PayPal Checkout payment | $50.00 | $2.24 | $47.76 |
| [PayPal Fee Calculator](https://sellerfeeclear.com/paypal-fee-calculator/) | $100 PayPal Checkout payment | $100.00 | $3.98 | $96.02 |
| [PayPal Fee Calculator UK](https://sellerfeeclear.com/uk/paypal-fee-calculator/) | £100 PayPal Checkout payment from the UK | £50.00 | £1.75 | £48.25 |
| [PayPal Fee Calculator UK](https://sellerfeeclear.com/uk/paypal-fee-calculator/) | £100 PayPal Checkout payment from the UK | £100.00 | £3.20 | £96.80 |
| [PayPal Fee Calculator Australia](https://sellerfeeclear.com/au/paypal-fee-calculator/) | A$100 domestic commercial payment | A$50.00 | A$1.75 | A$48.25 |
| [PayPal Fee Calculator Australia](https://sellerfeeclear.com/au/paypal-fee-calculator/) | A$100 domestic commercial payment | A$100.00 | A$3.20 | A$96.80 |
| [PayPal Fee Calculator Canada](https://sellerfeeclear.com/ca/paypal-fee-calculator/) | C$100 domestic commercial payment | C$50.00 | C$1.75 | C$48.25 |
| [PayPal Fee Calculator Canada](https://sellerfeeclear.com/ca/paypal-fee-calculator/) | C$100 domestic commercial payment | C$100.00 | C$3.20 | C$96.80 |
| [Stripe Fee Calculator](https://sellerfeeclear.com/stripe-fee-calculator/) | $100 domestic online card payment | $50.00 | $1.75 | $48.25 |
| [Stripe Fee Calculator](https://sellerfeeclear.com/stripe-fee-calculator/) | $100 domestic online card payment | $100.00 | $3.20 | $96.80 |
| [Stripe Fee Calculator UK](https://sellerfeeclear.com/uk/stripe-fee-calculator/) | £100 domestic card payment | £50.00 | £0.95 | £49.05 |
| [Stripe Fee Calculator UK](https://sellerfeeclear.com/uk/stripe-fee-calculator/) | £100 domestic card payment | £100.00 | £1.70 | £98.30 |
| [Stripe Fee Calculator Australia](https://sellerfeeclear.com/au/stripe-fee-calculator/) | A$100 domestic card payment | A$50.00 | A$1.13 | A$48.87 |
| [Stripe Fee Calculator Australia](https://sellerfeeclear.com/au/stripe-fee-calculator/) | A$100 domestic card payment | A$100.00 | A$1.95 | A$98.05 |
| [Stripe Fee Calculator Canada](https://sellerfeeclear.com/ca/stripe-fee-calculator/) | C$100 domestic card payment | C$50.00 | C$1.75 | C$48.25 |
| [Stripe Fee Calculator Canada](https://sellerfeeclear.com/ca/stripe-fee-calculator/) | C$100 domestic card payment | C$100.00 | C$3.20 | C$96.80 |
| [Square Fee Calculator](https://sellerfeeclear.com/square-fee-calculator/) | $50 in-person payment on Square Free | $50.00 | $1.45 | $48.55 |
| [Square Fee Calculator](https://sellerfeeclear.com/square-fee-calculator/) | $50 in-person payment on Square Free | $100.00 | $2.75 | $97.25 |
| [Square Fee Calculator Australia](https://sellerfeeclear.com/au/square-fee-calculator/) | A$100 in-person payment | A$50.00 | A$0.80 | A$49.20 |
| [Square Fee Calculator Australia](https://sellerfeeclear.com/au/square-fee-calculator/) | A$100 in-person payment | A$100.00 | A$1.60 | A$98.40 |
| [Square Fee Calculator Canada](https://sellerfeeclear.com/ca/square-fee-calculator/) | C$100 in-person credit payment | C$50.00 | C$1.25 | C$48.75 |
| [Square Fee Calculator Canada](https://sellerfeeclear.com/ca/square-fee-calculator/) | C$100 in-person credit payment | C$100.00 | C$2.50 | C$97.50 |
| [Cash App Fee Calculator](https://sellerfeeclear.com/cash-app-fee-calculator/) | $100 Cash App for Business payment | $50.00 | $1.45 | $48.55 |
| [Cash App Fee Calculator](https://sellerfeeclear.com/cash-app-fee-calculator/) | $100 Cash App for Business payment | $100.00 | $2.75 | $97.25 |
| [Venmo Fee Calculator](https://sellerfeeclear.com/venmo-fee-calculator/) | $100 Venmo business profile payment | $50.00 | $1.05 | $48.95 |
| [Venmo Fee Calculator](https://sellerfeeclear.com/venmo-fee-calculator/) | $100 Venmo business profile payment | $100.00 | $2.00 | $98.00 |
| [Wise Fee Calculator](https://sellerfeeclear.com/wise-fee-calculator/) | $1,000 transfer, $0.80 fixed + 0.43% variable | $50.00 | $1.02 | $48.98 |
| [Wise Fee Calculator](https://sellerfeeclear.com/wise-fee-calculator/) | $1,000 transfer, $0.80 fixed + 0.43% variable | $100.00 | $1.23 | $98.77 |
| [Depop Fee Calculator](https://sellerfeeclear.com/depop-fee-calculator/) | $40 Depop sale, no boost | $50.00 | $2.10 | $47.90 |
| [Depop Fee Calculator](https://sellerfeeclear.com/depop-fee-calculator/) | $40 Depop sale, no boost | $100.00 | $3.75 | $96.25 |
| [Depop Fee Calculator Australia](https://sellerfeeclear.com/au/depop-fee-calculator/) | A$40 Depop sale, no boost | A$50.00 | A$1.60 | A$48.40 |
| [Depop Fee Calculator Australia](https://sellerfeeclear.com/au/depop-fee-calculator/) | A$40 Depop sale, no boost | A$100.00 | A$2.90 | A$97.10 |
| [Poshmark Fee Calculator](https://sellerfeeclear.com/poshmark-fee-calculator/) | $40 Poshmark sale | $50.00 | $10.00 | $40.00 |
| [Poshmark Fee Calculator](https://sellerfeeclear.com/poshmark-fee-calculator/) | $40 Poshmark sale | $100.00 | $20.00 | $80.00 |
| [Mercari Fee Calculator](https://sellerfeeclear.com/mercari-fee-calculator/) | $50 Mercari sale | $50.00 | $5.00 | $45.00 |
| [Mercari Fee Calculator](https://sellerfeeclear.com/mercari-fee-calculator/) | $50 Mercari sale | $100.00 | $10.00 | $90.00 |
| [Whatnot Fee Calculator](https://sellerfeeclear.com/whatnot-fee-calculator/) | $50 Whatnot sale, standard commission | $50.00 | $5.75 | $44.25 |
| [Whatnot Fee Calculator](https://sellerfeeclear.com/whatnot-fee-calculator/) | $50 Whatnot sale, standard commission | $100.00 | $11.20 | $88.80 |
| [Whatnot Fee Calculator UK](https://sellerfeeclear.com/uk/whatnot-fee-calculator/) | £50 Whatnot sale, standard commission | £50.00 | £5.76 | £44.24 |
| [Whatnot Fee Calculator UK](https://sellerfeeclear.com/uk/whatnot-fee-calculator/) | £50 Whatnot sale, standard commission | £100.00 | £11.21 | £88.79 |
| [Grailed Fee Calculator](https://sellerfeeclear.com/grailed-fee-calculator/) | $80 Grailed sale with a Grailed Label | $50.00 | $5.24 | $44.76 |
| [Grailed Fee Calculator](https://sellerfeeclear.com/grailed-fee-calculator/) | $80 Grailed sale with a Grailed Label | $100.00 | $9.98 | $90.02 |
| [StockX Fee Calculator](https://sellerfeeclear.com/stockx-fee-calculator/) | $200 StockX sale, Seller Level 1 | $50.00 | $6.00 | $39.00 |
| [StockX Fee Calculator](https://sellerfeeclear.com/stockx-fee-calculator/) | $200 StockX sale, Seller Level 1 | $100.00 | $12.00 | $83.00 |
| [GOAT Fee Calculator](https://sellerfeeclear.com/goat-fee-calculator/) | $200 GOAT sale, good standing, prepaid label, cash out | $50.00 | $10.92 | $39.08 |
| [GOAT Fee Calculator](https://sellerfeeclear.com/goat-fee-calculator/) | $200 GOAT sale, good standing, prepaid label, cash out | $100.00 | $16.98 | $83.02 |
| [Reverb Fee Calculator](https://sellerfeeclear.com/reverb-fee-calculator/) | $500 Reverb sale | $50.00 | $4.59 | $45.41 |
| [Reverb Fee Calculator](https://sellerfeeclear.com/reverb-fee-calculator/) | $500 Reverb sale | $100.00 | $8.68 | $91.32 |
| [Discogs Fee Calculator](https://sellerfeeclear.com/discogs-fee-calculator/) | $25 Discogs sale with PayPal Checkout | $50.00 | $6.74 | $43.26 |
| [Discogs Fee Calculator](https://sellerfeeclear.com/discogs-fee-calculator/) | $25 Discogs sale with PayPal Checkout | $100.00 | $12.98 | $87.02 |
| [TCGplayer Fee Calculator](https://sellerfeeclear.com/tcgplayer-fee-calculator/) | $25 card, marketplace + processing, envelope shipping $1.20 | $50.00 | $6.68 | $42.12 |
| [TCGplayer Fee Calculator](https://sellerfeeclear.com/tcgplayer-fee-calculator/) | $25 card, marketplace + processing, envelope shipping $1.20 | $100.00 | $13.05 | $85.75 |
| [TikTok Shop Fee Calculator](https://sellerfeeclear.com/tiktok-shop-fee-calculator/) | $50 TikTok Shop order, standard 6% referral | $50.00 | $3.00 | $47.00 |
| [TikTok Shop Fee Calculator](https://sellerfeeclear.com/tiktok-shop-fee-calculator/) | $50 TikTok Shop order, standard 6% referral | $100.00 | $6.00 | $94.00 |
| [Facebook Marketplace Fee Calculator](https://sellerfeeclear.com/facebook-marketplace-fee-calculator/) | $40 shipped order, $6 shipping | $50.00 | $5.00 | $39.00 |
| [Facebook Marketplace Fee Calculator](https://sellerfeeclear.com/facebook-marketplace-fee-calculator/) | $40 shipped order, $6 shipping | $100.00 | $10.00 | $84.00 |
| [Vinted UK Fee Calculator](https://sellerfeeclear.com/uk/vinted-fee-calculator/) | £25 sale, no bump | £50.00 | £0.00 | £50.00 |
| [Vinted UK Fee Calculator](https://sellerfeeclear.com/uk/vinted-fee-calculator/) | £25 sale, no bump | £100.00 | £0.00 | £100.00 |
| [Upwork Fee Calculator](https://sellerfeeclear.com/upwork-fee-calculator/) | $1,000 contract, 10% service fee, $3 Connects, $800 target net | $50.00 | $5.00 | $42.00 |
| [Upwork Fee Calculator](https://sellerfeeclear.com/upwork-fee-calculator/) | $1,000 contract, 10% service fee, $3 Connects, $800 target net | $100.00 | $10.00 | $87.00 |
| [Fiverr Fee Calculator](https://sellerfeeclear.com/fiverr-fee-calculator/) | $100 gig plus $10 tip, 20% seller cut, $80 target net | $50.00 | $12.00 | $48.00 |
| [Fiverr Fee Calculator](https://sellerfeeclear.com/fiverr-fee-calculator/) | $100 gig plus $10 tip, 20% seller cut, $80 target net | $100.00 | $22.00 | $88.00 |
| [Gumroad Fee Calculator](https://sellerfeeclear.com/gumroad-fee-calculator/) | $29 direct sale, 10% + $0.50 plus card processing | $50.00 | $7.25 | $42.75 |
| [Gumroad Fee Calculator](https://sellerfeeclear.com/gumroad-fee-calculator/) | $29 direct sale, 10% + $0.50 plus card processing | $100.00 | $13.70 | $86.30 |
| [Patreon Fee Calculator](https://sellerfeeclear.com/patreon-fee-calculator/) | $10 pledge, 10% platform fee, standard processing | $50.00 | $6.75 | $43.00 |
| [Patreon Fee Calculator](https://sellerfeeclear.com/patreon-fee-calculator/) | $10 pledge, 10% platform fee, standard processing | $100.00 | $13.20 | $86.55 |
| [Amazon KDP Royalty Calculator](https://sellerfeeclear.com/amazon-kdp-royalty-calculator/) | $4.99 Kindle ebook, 70% royalty, 1 MB file | $50.00 | $15.15 | $34.85 |
| [Amazon KDP Royalty Calculator](https://sellerfeeclear.com/amazon-kdp-royalty-calculator/) | $4.99 Kindle ebook, 70% royalty, 1 MB file | $100.00 | $30.15 | $69.85 |
| [Steam Revenue Calculator](https://sellerfeeclear.com/steam-revenue-calculator/) | $20 game, 1,000 copies, 30% Steam cut, 8% refunds | $50.00 | $21,020.00 | $28,980.00 |
| [Steam Revenue Calculator](https://sellerfeeclear.com/steam-revenue-calculator/) | $20 game, 1,000 copies, 30% Steam cut, 8% refunds | $100.00 | $42,040.00 | $57,960.00 |
| [Airbnb Host Fee Calculator](https://sellerfeeclear.com/airbnb-host-fee-calculator/) | $150 nightly, $75 cleaning, 3 nights, split-fee | $50.00 | $6.75 | $218.25 |
| [Airbnb Host Fee Calculator](https://sellerfeeclear.com/airbnb-host-fee-calculator/) | $150 nightly, $75 cleaning, 3 nights, split-fee | $100.00 | $11.25 | $363.75 |
| [Eventbrite Fee Calculator](https://sellerfeeclear.com/eventbrite-fee-calculator/) | $50 ticket, fees absorbed | $50.00 | $5.09 | $44.91 |
| [Eventbrite Fee Calculator](https://sellerfeeclear.com/eventbrite-fee-calculator/) | $50 ticket, fees absorbed | $100.00 | $8.39 | $91.61 |
| [StubHub Fee Calculator](https://sellerfeeclear.com/stubhub-fee-calculator/) | $150 ticket, 10% seller fee, $80 cost | $50.00 | $5.00 | -$35.00 |
| [StubHub Fee Calculator](https://sellerfeeclear.com/stubhub-fee-calculator/) | $150 ticket, 10% seller fee, $80 cost | $100.00 | $10.00 | $10.00 |

Fee-only checks on platforms whose default settings add no extra costs:

- **Poshmark US:** a $50.00 sale pays 20% = $10.00, leaving $40.00.
- **Mercari US:** a $50.00 sale pays 10% = $5.00, leaving $45.00.
- **Stripe US:** a $100.00 domestic online card payment pays 2.9% + $0.30 = $3.20, leaving $96.80.
- **PayPal US:** a $100.00 PayPal Checkout payment pays 3.49% + $0.49 = $3.98, leaving $96.02.

## Data format (`data/fees.json`)

Top-level keys:

| Key | Meaning |
| --- | --- |
| `dataset`, `publisher`, `homepage` | Dataset name, SellerFeeClear, and https://sellerfeeclear.com |
| `data_source` | The live reference file the rates were transcribed from |
| `methodology_url` | How SellerFeeClear calculates fees |
| `snapshot_date` | Date the live pages were read (YYYY-MM-DD) |
| `license` | MIT |
| `calculation_rules`, `formulas` | Rounding and arithmetic rules, and common formulas |
| `field_notes` | Notes on how to read the schedule fields |
| `platforms[]` | One entry per platform |
| `comparison_calculators[]` | Head-to-head fee comparison pages on sellerfeeclear.com |
| `hubs` | Hub pages grouping the calculators |

Each `platforms[]` entry:

| Field | Meaning |
| --- | --- |
| `id`, `name` | Stable identifier and display name |
| `group` | `marketplace`, `ecommerce-platform`, `payment-processor`, `freelance-creator` or `hosting-events-tickets` |
| `schedules[]` | One fee schedule per market |
| `related_calculators[]` | Profit or variant calculators for the same platform |

Each `schedules[]` entry:

| Field | Meaning |
| --- | --- |
| `fees` | Rate rows transcribed verbatim from the fee table on the linked calculator page. fee = fee name or seller tier; applies_to = category, plan or condition; rate = published rate text. |
| `model_summary` | Present where the calculator page describes its model in one sentence rather than a row-by-row table. Transcribed verbatim. |
| `worked_examples` | The two worked examples published for the calculator, computed with the calculator's default inputs (see default_example_on_page). result is net take-home after fees and any default shipping or item costs. |
| `precomputed_table` | Amounts pre-computed on the calculator page at its default settings. The Amount column is the page's headline input; other default inputs may still apply, so result is not always amount minus fees. |
| `official_sources` | Official platform fee pages linked from the calculator page. |
| `market`, `currency` | `US`/`USD`, `UK`/`GBP`, `AU`/`AUD`, `CA`/`CAD` |
| `calculator_url`, `calculator_title` | The sellerfeeclear.com page the schedule was transcribed from |
| `source_name` | Name of the fee schedule as shown on the calculator page |
| `category_rates` | eBay US only: category-specific rates from the eBay category calculator pages |

Each fee row has `fee` (fee name or seller tier), `applies_to` (category, plan or condition), `rate` (published rate text, verbatim) and optionally `from_calculator` when the row comes from a related calculator page.

Example:

```json
{
  "id": "poshmark",
  "name": "Poshmark",
  "schedules": [
    {
      "market": "US",
      "currency": "USD",
      "calculator_url": "https://sellerfeeclear.com/poshmark-fee-calculator/",
      "fees": [
        {
          "fee": "Seller fee",
          "applies_to": "Under $15",
          "rate": "$2.95"
        },
        {
          "fee": "Seller fee",
          "applies_to": "$15 or more",
          "rate": "20%"
        }
      ]
    }
  ]
}
```

Load it:

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/tyrus94/marketplace-seller-fees/main/data/fees.json"
fees = json.load(urllib.request.urlopen(url))
for p in fees["platforms"]:
    for s in p["schedules"]:
        print(p["name"], s["market"], s["currency"], s["calculator_url"])
```

## Comparison calculators

- [Stripe vs Square fees](https://sellerfeeclear.com/stripe-vs-square-fee-calculator/)
- [PayPal vs Stripe fees](https://sellerfeeclear.com/paypal-vs-stripe-fee-calculator/)
- [eBay vs Poshmark fees](https://sellerfeeclear.com/ebay-vs-poshmark-fee-calculator/)
- [eBay vs Etsy fees](https://sellerfeeclear.com/ebay-vs-etsy-fee-calculator/)
- [Etsy vs Shopify fees](https://sellerfeeclear.com/etsy-vs-shopify-fee-calculator/)
- [PayPal vs Square fees](https://sellerfeeclear.com/paypal-vs-square-fee-calculator/)
- [eBay vs Mercari fees](https://sellerfeeclear.com/ebay-vs-mercari-fee-calculator/)
- [Whatnot vs eBay fees](https://sellerfeeclear.com/whatnot-vs-ebay-fee-calculator/)
- [eBay vs Amazon fees](https://sellerfeeclear.com/ebay-vs-amazon-fee-calculator/)
- [Depop vs eBay fees](https://sellerfeeclear.com/depop-vs-ebay-fee-calculator/)
- [Square vs Clover fees](https://sellerfeeclear.com/square-vs-clover-fee-calculator/)
- [Airbnb vs Vrbo fees](https://sellerfeeclear.com/airbnb-vs-vrbo-fee-calculator/)

## Official sources

Official platform fee pages linked from the calculator pages:

- **eBay:** https://www.ebay.com/help/selling/fees-credits-invoices/fee-tables?id=4822 · https://www.ebay.com/help/selling/fees-credits-invoices/store-fees?id=4809 · https://www.ebay.co.uk/help/selling/fees-credits-invoices/fees-business-sellers?id=4809 · https://www.ebay.co.uk/help/selling/fees-credits-invoices/selling-fees-private-sellers?id=4822 · https://www.ebay.co.uk/sellercentre/news/2024-february/regulatory-operating-fee · https://www.ebay.com.au/help/selling-fees/selling/selling-fees?id=4822 · https://www.ebay.com.au/help/selling/fees-credits-invoices/ebay-stores-selling-fees-registered-business?id=4809 · https://www.ebay.ca/help/selling/fees-credits-invoices/selling-fees?id=4822
- **eBay Motors:** https://www.ebay.com/help/selling/fees-credits-invoices/fees-selling-vehicles-ebay-motors?id=4127 · https://www.ebay.co.uk/help/selling/fees-credits-invoices/business-fees?id=4809
- **Etsy:** https://help.etsy.com/hc/en-gb/articles/1500011073202-What-is-a-Regulatory-Operating-Fee · https://www.etsy.com/legal/etsy-payments/ · https://www.etsy.com/legal/fees/
- **Amazon:** https://sell.amazon.com/pricing · https://sellingpartners.aboutamazon.com/update-to-u-s-referral-and-fulfillment-by-amazon-fees-for-2026 · https://m.media-amazon.com/images/G/02/sell/images/261014-FBA-Rate-Card-EN.pdf · https://sell.amazon.co.uk/pricing · https://sell.amazon.com.au/pricing · https://sell.amazon.ca/pricing
- **Shopify:** https://www.shopify.com/pricing · https://www.shopify.com/uk/pricing · https://www.shopify.com/au/pricing
- **PayPal:** https://www.paypal.com/us/business/paypal-business-fees · https://www.paypal.com/uk/business/paypal-business-fees · https://www.paypal.com/au/business/paypal-business-fees · https://www.paypal.com/ca/business/paypal-business-fees
- **Stripe:** https://stripe.com/payments/pricing · https://stripe.com/pricing/local-payment-methods · https://stripe.com/gb/pricing · https://stripe.com/au/pricing · https://stripe.com/en-ca/pricing
- **Square:** https://squareup.com/us/en/payments/our-fees · https://squareup.com/au/en/payments/our-fees · https://squareup.com/ca/en/payments/our-fees
- **Cash App:** https://cash.app/help/us/en-us/6521-fees
- **Venmo:** https://venmo.com/legal/fees/
- **Wise:** https://wise.com/us/pricing/
- **Depop:** https://depophelp.zendesk.com/hc/en-gb/articles/360001791127-Seller-fees-and-charges
- **Poshmark:** https://poshmark.com/fee_policy
- **Mercari:** https://www.mercari.com/us/help_center/article/169/
- **Whatnot:** https://help.whatnot.com/hc/en-us/articles/4847069165965
- **Grailed:** https://support.grailed.com/hc/en-us/articles/30282580172045-What-are-the-fees
- **StockX:** https://stockx.com/help/articles/what-are-stockxs-fees-for-sellers
- **GOAT:** https://support.goat.com/hc/en-us/articles/115004770888-What-are-the-commissions-for-selling-on-GOAT
- **Reverb:** https://help.reverb.com/hc/en-us/articles/40917652290843-What-fees-will-I-pay-for-selling-on-Reverb
- **Discogs:** https://support.discogs.com/hc/en-us/articles/360007521674-What-Are-The-Fees-For-Selling-On-Discogs-
- **TCGplayer:** https://seller.tcgplayer.com/fees
- **TikTok Shop:** https://seller-us.tiktok.com/university/essay?knowledge_id=5988482086864682&lang=en
- **Facebook Marketplace:** https://www.facebook.com/help/449101635835192
- **Vinted:** https://www.vinted.co.uk/help/342
- **Upwork:** https://www.upwork.com/legal#fees
- **Fiverr:** https://www.fiverr.com/legal-portal/legal-terms/payment-terms-of-service
- **Gumroad:** https://gumroad.com/pricing
- **Patreon:** https://support.patreon.com/hc/en-us/articles/11111747095181
- **Amazon KDP:** https://kdp.amazon.com/help/topic/G200634560
- **Steam:** https://partner.steamgames.com/doc/finance/payments_salesreporting
- **Airbnb:** https://www.airbnb.com/help/article/1857
- **Eventbrite:** https://www.eventbrite.com/help/en-us/articles/755615/how-much-does-it-cost-to-use-eventbrite/
- **StubHub:** https://www.stubhub.com/sell

## License and disclaimer

The data and documentation in this repository are released under the [MIT License](LICENSE). Attribution to SellerFeeClear with a link to https://sellerfeeclear.com is appreciated.

Fees change. Figures are estimates from published platform fee schedules at the snapshot date and may not reflect negotiated rates, promotions, taxes that apply to your account, or later schedule changes. Always confirm the current rate on the official fee page linked for each platform. SellerFeeClear is independent and is not affiliated with any platform listed here.

Interactive calculators for every schedule above: [https://sellerfeeclear.com](https://sellerfeeclear.com).
