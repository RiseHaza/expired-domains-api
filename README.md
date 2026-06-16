[Expired Domains API](https://apify.com/catchdoms/expired-domains-api?fpr=data)

# Expired Domains API - 16 Auction Platforms in One Search

Find expired and expiring domains from 16 auction platforms with SEO metrics, quality scores, and auction prices. Live catalog refreshed daily.

## What you get

Each domain includes:

- **Domain name** (first 10 visible, rest require free signup)
- **TLD and source** platform
- **Quality score** (0-100) based on age, backlinks, authority
- **Domain Authority** (0-100)
- **Backlinks and referring domains** count
- **Domain age** from Wayback Machine
- **Detected language**
- **Auction price** and end date
- **Direct buy/bid link** to the source platform

## Sources

Dynadot, GoDaddy, DropCatch, Catched, Gname, SnapNames, BloomUp, UK Backorder, Subreg, WebExpire, Park.io, SEO.Domains, NameShift, Nicsell, Gnews Domains, and Backorders Domains.

## Example output

```
{
    "name": "mondovino.com",
    "tld": "com",
    "source": "dropcatch",
    "price": 650,
    "score": 72,
    "age_years": 27,
    "domain_authority": 22,
    "backlinks": 746,
    "referring_domains": 169,
    "language": "fr",
    "auction_end_date": "2026-03-16T18:00:00Z",
    "buy_url": "https://www.dropcatch.com/domain/mondovino.com",
    "full_profile": "https://catchdoms.com/domains/12345?utm_source=apify"
}
```

## Limitations (free tier)

| Feature | Apify (free) | CatchDoms (free signup) | CatchDoms Pro |
| --- | --- | --- | --- |
| Domains per search | 50 | Unlimited | Unlimited |
| Visible domain names | 10 | 10 | All |
| Trust Flow / Citation Flow | - | - | Yes |
| GMB detection | - | - | Yes |
| Aged domains (100k+ regfee) | - | - | Authority |
| Email alerts | - | - | Yes |
| Favorites & notes | - | Yes | Yes |
| Export CSV | - | - | Yes |

## Want more?

This actor gives you a taste of what CatchDoms offers. For full access:

- **Free signup**: See all filters, save favorites, get 10 visible domains → [catchdoms.com/register](https://catchdoms.com/register?utm_source=apify)
- **Pro plan**: Unlock all domain names, TF/CF, GMB, aged domains, email alerts, CSV export, API access → [catchdoms.com/pricing](https://catchdoms.com/pricing?utm_source=apify)