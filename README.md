<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=carrefour-scraper"><img src="images/banner.png" alt="Carrefour Scraper API by Piloterr – scrape Carrefour data as JSON" width="100%"></a>
</p>

# Carrefour Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Carrefour Scraper API** lets you extract public data from Carrefour as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Carrefour Product API** — Returns a carrefour.fr product page as JSON: title, brand, price, unit price, categories, Nutri-Score, nutrition and maker contacts.
- **Carrefour Search API** — Searches carrefour.fr by keyword or search URL and returns product cards with title, price, rating and pagination, for price tracking and catalogs.
- **Carrefour Suggest API** — Suggests Carrefour France products for a keyword or EAN barcode, with price, packaging and categories, to power typeahead or match a barcode.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Carrefour Product API](#carrefour-product-api) | `/v2/carrefour/product` | 200 | Returns a carrefour.fr product page as JSON |
| [Carrefour Search API](#carrefour-search-api) | `/v2/carrefour/search` | 200 | Searches carrefour.fr by keyword or search URL and returns product cards with title, price, rating and pagination, for price tracking and catalogs. |
| [Carrefour Suggest API](#carrefour-suggest-api) | `/v2/carrefour/suggest` | 100 | Suggests Carrefour France products for a keyword or EAN barcode, with price, packaging and categories, to power typeahead or match a barcode. |

## Table of contents

- [How it works](#how-it-works)
- [Carrefour Product API](#carrefour-product-api)
- [Carrefour Search API](#carrefour-search-api)
- [Carrefour Suggest API](#carrefour-suggest-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Carrefour Product API

Returns a carrefour.fr product page as JSON: title, brand, price, unit price, categories, Nutri-Score, nutrition and maker contacts.

`GET | POST https://api.piloterr.com/v2/carrefour/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a product page on www.carrefour.fr, with a path that starts with /p/. A URL on another website returns 400 and a product that does not exist returns 404. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/carrefour/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.carrefour.fr/p/oeufs-de-caille-le-gaulois-3266980075934",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CarrefourProduct = {
  brand?: string;
  image?: string;
  price?: string;
  title?: string;
  contact?: {
    consumer?: {
      email?: unknown;
      phone?: string;
      address?: string;
      website?: string;
      company_name?: string;
    };
    operator?: {
      email?: unknown;
      phone?: unknown;
      address?: string;
      website?: unknown;
      company_name?: string;
    };
  };
  currency?: string;
  features?: {
    nom_legal?: string;
    ingredients?: string;
    valeurs_nutritionnelles?: {
      sel?: string;
      sucres?: string;
      glucides?: string;
      proteines?: string;
      matieres_grasses?: string;
      acides_gras_satures?: string;
      valeur_energetique_kj?: string;
      valeur_energetique_kcal?: string;
    };
  };
  packaging?: string;
  categories?: {
    id?: string;
    slug?: string;
    label?: string;
    level?: number;
  }[];
  nutriscore?: string;
  more_offers?: {
    count?: number;
    best_offer_id?: unknown;
    best_offer_price?: unknown;
  };
  price_float?: number;
  short_title?: string;
  business_type?: string;
  is_best_seller?: boolean;
  price_per_unit?: string;
  customer_reviews?: {
    count?: number;
    rates?: {
      "1"?: number;
      "2"?: number;
      "3"?: number;
      "4"?: number;
      "5"?: number;
    };
    average?: number;
  };
  price_per_unit_float?: number;
  price_per_unit_measure?: string;
  price_per_unit_currency?: string;
};

const params = new URLSearchParams({
  "query": "https://www.carrefour.fr/p/oeufs-de-caille-le-gaulois-3266980075934",
});

const response = await fetch(`https://api.piloterr.com/v2/carrefour/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CarrefourProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/carrefour/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.carrefour.fr/p/oeufs-de-caille-le-gaulois-3266980075934"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "brand": "BRIDELICE",
  "image": "https://media.carrefour.fr/media/referential/media/401fcdeffbdc46d69f04f16ff1c15acd/p_1500x1500/03155251205425_H1N1_s02.png",
  "price": "1,99€",
  "title": "Crème Fraiche Épaisse Légère 15% MG BRIDELICE",
  "contact": {
    "consumer": {
      "email": null,
      "phone": "example",
      "address": "example",
      "website": "example",
      "company_name": "example"
    },
    "operator": {
      "email": null,
      "phone": null,
      "address": "example",
      "website": null,
      "company_name": "example"
    }
  },
  "currency": "€",
  "features": {
    "nom_legal": "Crème légère à 15% M.G.",
    "ingredients": "Ingrédients : Crème légère (97%) (LAIT) (origine France), amidon modifié, ferments lactiques (LAIT).",
    "valeurs_nutritionnelles": {
      "sel": "0.03 g / 25 g",
      "sucres": "1 g / 25 g",
      "glucides": "1.5 g / 25 g",
      "proteines": "0.6 g / 25 g",
      "matieres_grasses": "3.8 g / 25 g",
      "acides_gras_satures": "2.5 g / 25 g",
      "valeur_energetique_kj": "175 kJ / 25 g",
      "valeur_energetique_kcal": "42 kcal / 25 g"
    }
  },
  "packaging": "le pot de 50 cl",
  "categories": [
    {
      "id": "36993",
      "slug": "cremerie",
      "label": "Crèmerie et Produits laitiers",
      "level": 1
    },
    {
      "id": "36997",
      "slug": "beurres-cremes",
      "label": "Beurres et Crèmes",
      "level": 2
    }
  ],
  "nutriscore": "O",
  "more_offers": {
    "count": 0,
    "best_offer_id": null,
    "best_offer_price": null
  },
  "price_float": 1.99,
  "short_title": "Crème Fraiche Épaisse Légère 15% MG BRIDELICE",
  "business_type": "food",
  "is_best_seller": false,
  "price_per_unit": "3.98 € / L",
  "customer_reviews": {
    "count": 4,
    "rates": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 100
    },
    "average": 5
  },
  "price_per_unit_float": 3.98,
  "price_per_unit_measure": "L",
  "price_per_unit_currency": "€"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `brand` | string | Brand of the product. |
| `image` | string | URL of the main product image at its largest listed size. |
| `price` | string | Offer price as text with the euro sign. |
| `title` | string | Product title. |
| `contact` | object | consumer and operator contacts, each with company_name, address, phone, email and website. |
| `contact.consumer` | object |  |
| `contact.operator` | object |  |
| `currency` | string | Currency sign of the price. |
| `features` | object | Legal name, ingredients and nutrition values, present when the page has them. |
| `features.nom_legal` | string |  |
| `features.ingredients` | string |  |
| `features.valeurs_nutritionnelles` | object |  |
| `packaging` | string | Packaging and net quantity as written by the shop. |
| `categories[]` | object[] | Category path, each with id, slug, label and level. |
| `categories[].id` | string |  |
| `categories[].slug` | string |  |
| `categories[].label` | string |  |
| `categories[].level` | integer |  |
| `nutriscore` | string | Nutri-Score value given by the page, or null. |
| `more_offers` | object | Number of other offers, with the best offer id and price. |
| `more_offers.count` | integer |  |
| `more_offers.best_offer_id` | null |  |
| `more_offers.best_offer_price` | null |  |
| `price_float` | number | Offer price as a number. |
| `short_title` | string | Short product title. |

## Carrefour Search API

Searches carrefour.fr by keyword or search URL and returns product cards with title, price, rating and pagination, for price tracking and catalogs.

`GET | POST https://api.piloterr.com/v2/carrefour/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or full search page URL on www.carrefour.fr. |
| `domain` | string | — | Carrefour domain to search on. Only fr (carrefour.fr) is supported and it is the default. |
| `page` | number | — | Results page for a keyword search. When query is a full URL, the page written in that URL applies. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/carrefour/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "pomme",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CarrefourSearch = {
  results?: {
    id?: string;
    slug?: string;
    image?: string;
    price?: string;
    title?: string;
    rating?: number;
    currency?: string;
    sponsored?: boolean;
    price_float?: number;
    reviews_count?: number;
  }[];
  pagination?: {
    next?: number;
    current?: number;
    has_next_page?: boolean;
  };
};

const params = new URLSearchParams({
  "query": "pomme",
});

const response = await fetch(`https://api.piloterr.com/v2/carrefour/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CarrefourSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/carrefour/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "pomme"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "3038350023605",
      "slug": "pates-torti-panzani-3038350023605",
      "image": "https://media.carrefour.fr/medias/b55716bc4b4a43abae8126835fdda61e/p_200x200/03038350023605_H1N1_s01.png",
      "price": "1,95€",
      "title": "Pâtes torti PANZANI",
      "rating": 4.5,
      "currency": "€",
      "sponsored": false,
      "price_float": 1.95,
      "reviews_count": 523
    },
    {
      "id": "3038350013507",
      "slug": "pates-coudes-rayes-panzani-3038350013507",
      "image": "https://media.carrefour.fr/medias/7aadb8b182ed458c919dca3b560d82a2/p_200x200/03038350013507_H1N1_s01.png",
      "price": "1,19€",
      "title": "Pâtes coudes rayés PANZANI",
      "rating": 4.5,
      "currency": "€",
      "sponsored": false,
      "price_float": 1.19,
      "reviews_count": 400
    }
  ],
  "pagination": {
    "next": 2,
    "current": 1,
    "has_next_page": true
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Product cards of the page: id, slug, title, image, price (text), price_float, currency, rating, reviews_count and sponsored. |
| `results[].id` | string |  |
| `results[].slug` | string |  |
| `results[].image` | string |  |
| `results[].price` | string |  |
| `results[].title` | string |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].sponsored` | boolean |  |
| `results[].price_float` | number |  |
| `results[].reviews_count` | integer |  |
| `pagination` | object | current page number, next page number (null on the last page) and has_next_page. |
| `pagination.next` | integer |  |
| `pagination.current` | integer |  |
| `pagination.has_next_page` | boolean |  |

## Carrefour Suggest API

Suggests Carrefour France products for a keyword or EAN barcode, with price, packaging and categories, to power typeahead or match a barcode.

`GET | POST https://api.piloterr.com/v2/carrefour/suggest` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword (brand or product type) or EAN barcode to get product suggestions for, on carrefour.fr only. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/carrefour/suggest",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "coca",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CarrefourSuggest = {
  results?: {
    id?: string;
    type?: string;
    links?: {
      self?: string;
      reviews?: string;
    };
    attributes?: {
      ean?: string;
      slug?: string;
      brand?: string;
      title?: string;
      format?: string;
      offers?: Record<string, unknown>;
      packaging?: string;
      categories?: Record<string, unknown>[];
      nutriscore?: Record<string, unknown>;
      short_title?: string;
      business_type?: string;
      customer_reviews?: Record<string, unknown>;
    };
  }[];
};

const params = new URLSearchParams({
  "query": "coca",
});

const response = await fetch(`https://api.piloterr.com/v2/carrefour/suggest?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CarrefourSuggest;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/carrefour/suggest
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "coca"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "product-3017620422003",
      "type": "product",
      "links": {
        "self": "/p/pate-a-tartiner-noisettes-cacao-nutella-3017620422003",
        "reviews": "/product/3017620422003/reviews"
      },
      "attributes": {
        "ean": "3017620422003",
        "slug": "pate-a-tartiner-noisettes-cacao-nutella",
        "brand": "NUTELLA",
        "title": "Pâte à Tartiner Noisettes Cacao NUTELLA",
        "format": "400g",
        "offers": {},
        "packaging": "le pot de 400g",
        "categories": [
          {},
          {}
        ],
        "nutriscore": {},
        "short_title": "Pâte à Tartiner Noisettes Cacao NUTELLA",
        "business_type": "food",
        "customer_reviews": {}
      }
    },
    {
      "id": "product-3017620429484",
      "type": "product",
      "links": {
        "self": "/p/pate-a-tartiner-noisettes-et-cacao-nutella-3017620429484",
        "reviews": "/product/3017620429484/reviews"
      },
      "attributes": {
        "ean": "3017620429484",
        "slug": "pate-a-tartiner-noisettes-et-cacao-nutella",
        "brand": "NUTELLA",
        "title": "Pâte à Tartiner Noisettes et Cacao NUTELLA",
        "format": "825g",
        "offers": {},
        "packaging": "le pot de 825g",
        "categories": [
          {},
          {}
        ],
        "nutriscore": {},
        "short_title": "Pâte à Tartiner Noisettes et Cacao NUTELLA",
        "business_type": "food",
        "customer_reviews": {}
      }
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Suggested products, each with id, type, links and attributes such as ean, brand, title, packaging, categories, offers with price, nutriscore and customer review |
| `results[].id` | string |  |
| `results[].type` | string |  |
| `results[].links` | object |  |
| `results[].attributes` | object |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search | Suggest |
|---|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) | [`suggest`](examples/curl/suggest.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) | [`suggest`](examples/php/suggest.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) | [`suggest`](examples/csharp/Suggest.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) | [`suggest`](examples/go/suggest.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) | [`suggest`](examples/java/SuggestExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) | [`suggest`](examples/ruby/suggest.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) | [`suggest`](examples/nodejs/suggest.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Carrefour plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Carrefour?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/carrefour/product` **200**, `/v2/carrefour/search` **200**, `/v2/carrefour/suggest` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper) for plans.

### What data does the Carrefour API return?

Each endpoint returns structured JSON: **Carrefour Product** — `brand`, `image`, `price`, `title`, `contact`, `contact.consumer`; **Carrefour Search** — `results[]`, `results[].id`, `results[].slug`, `results[].image`, `results[].price`, `results[].title`; **Carrefour Suggest** — `results[]`, `results[].id`, `results[].type`, `results[].links`, `results[].attributes`.

### How do I paginate Carrefour results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `domain` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=carrefour-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=carrefour-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=carrefour-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Carrefour is a trademark of its respective owner. This repository is not affiliated with or endorsed by Carrefour. Examples are released under the MIT license.</sub>
