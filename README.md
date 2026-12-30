<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tiktoktopads-scraper"><img src="images/banner.png" alt="TikTok Top Ads Scraper API by Piloterr – scrape TikTok Top Ads data as JSON" width="100%"></a>
</p>

# TikTok Top Ads Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr TikTok Top Ads Scraper API** lets you extract public data from TikTok Top Ads as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **TikTok Top Ads Ad API** — TikTok Top Ads API: get one Creative Center top ad by URL or ID, with the creative, landing page, CTR and engagement metrics.
- **TikTok Top Ads Search API** — Search TikTok Creative Center top ads by region, objective, period or keyword: advertiser, headline, CTR, likes, video preview and pagination.

Use it for brand monitoring, social listening, influencer research, ad intelligence or content analytics on public data.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [TikTok Top Ads Ad API](#tiktok-top-ads-ad-api) | `/v2/tiktoktopads/ad` | 100 | TikTok Top Ads API |
| [TikTok Top Ads Search API](#tiktok-top-ads-search-api) | `/v2/tiktoktopads/search` | 100 | Search TikTok Creative Center top ads by region, objective, period or keyword |

## Table of contents

- [How it works](#how-it-works)
- [TikTok Top Ads Ad API](#tiktok-top-ads-ad-api)
- [TikTok Top Ads Search API](#tiktok-top-ads-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## TikTok Top Ads Ad API

TikTok Top Ads API: get one Creative Center top ad by URL or ID, with the creative, landing page, CTR and engagement metrics.

`GET | POST https://api.piloterr.com/v2/tiktoktopads/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Ad detail URL from search, or the numeric ad id. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tiktoktopads/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://ads.tiktok.com/business/creativecenter/topads/7539904751544598536/pc/en?period=180",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TiktokTopAdsAd = {
  ctr?: number;
  url?: string;
  cost?: number;
  ad_id?: string;
  format?: string;
  source?: string;
  duration?: number;
  headline?: string;
  countries?: string[];
  image_url?: string;
  objective?: string;
  video_url?: string;
  like_count?: number;
  objectives?: {
    label?: string;
    value?: number;
  }[];
  voice_over?: boolean;
  share_count?: number;
  industry_key?: string;
  keyword_list?: unknown;
  landing_page?: string;
  comment_count?: number;
  advertiser_name?: string;
};

const params = new URLSearchParams({
  "query": "https://ads.tiktok.com/business/creativecenter/topads/7539904751544598536/pc/en?period=180",
});

const response = await fetch(`https://api.piloterr.com/v2/tiktoktopads/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TiktokTopAdsAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tiktoktopads/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://ads.tiktok.com/business/creativecenter/topads/7539904751544598536/pc/en?period=180"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ctr": 0.16,
  "url": "https://ads.tiktok.com/business/creativecenter/topads/7539904751544598536/pc/en?period=180",
  "cost": 2,
  "ad_id": "7539904751544598536",
  "format": "video",
  "source": "TikTok Ads Manager",
  "duration": 5.654,
  "headline": "Team up with your running partner in new Nike.",
  "countries": [
    "GB"
  ],
  "image_url": "https://p19-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/o8AUgsBAWKExQi2jK5zsHYAIbzIjdAEWMiiva~tplv-noop.image",
  "objective": "campaign_objective_conversion",
  "video_url": "https://v16m-default.tiktokcdn.com/2f11b12536eaee84a137bf7a7f3ee231/6b32cd22/video/tos/alisg/tos-alisg-ve-51c800-sg/oksdQoB5UlYHAB2oOEvA8…",
  "like_count": 1864,
  "objectives": [
    {
      "label": "campaign_objective_conversion",
      "value": 3
    },
    {
      "label": "campaign_objective_traffic",
      "value": 1
    }
  ],
  "voice_over": false,
  "share_count": 37,
  "industry_key": "label_30101000000",
  "keyword_list": null,
  "landing_page": "https://www.jdsports.co.uk/brand/nike/sport/gym/",
  "comment_count": 40,
  "advertiser_name": "JD Sports"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ctr` | number | Click-through rate value given by TikTok. |
| `url` | string | Creative Center page of the ad. |
| `cost` | integer | Cost level given by TikTok. |
| `ad_id` | string | Identifier of the ad. |
| `format` | string | Format of the ad, always video. |
| `source` | string | Source of the ad as given by TikTok. |
| `duration` | number | Length of the video, in seconds. |
| `headline` | string | Ad text, or null. |
| `countries` | string[] | Country codes where the ad ran. |
| `image_url` | string | Temporary URL of the video cover. |
| `objective` | string | Main campaign objective label. |
| `video_url` | string | Temporary URL of the video file. |
| `like_count` | integer | Number of likes. |
| `objectives[]` | object[] | Campaign objectives, each with a label and a numeric value. |
| `objectives[].label` | string |  |
| `objectives[].value` | integer |  |
| `voice_over` | boolean | Whether the video has a voice-over, or null. |
| `share_count` | integer | Number of shares. |
| `industry_key` | string | TikTok industry label of the ad. |
| `keyword_list` | null | Keywords of the ad, or null. |
| `landing_page` | string | URL the ad sends to. |
| `comment_count` | integer | Number of comments. |
| `advertiser_name` | string | Advertiser name as published by TikTok, or null. |

## TikTok Top Ads Search API

Search TikTok Creative Center top ads by region, objective, period or keyword: advertiser, headline, CTR, likes, video preview and pagination.

`GET | POST https://api.piloterr.com/v2/tiktoktopads/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Top Ads search URL, or free text used as keyword. |
| `keyword` | string | — | Brand or product keyword. |
| `region` | string | — | Two-letter country code. |
| `objective` | string | — | Numeric campaign objective id, as in the `objectives` values of the ad endpoint. |
| `period` | string | — | Lookback window in days: `7`, `30` or `180`. |
| `order_by` | string | — | Sort order: `for_you`, `reach`, `impression`, `ctr` or `like`. `ctr` and `like` both sort by likes. |
| `industry` | string | — | TikTok industry id: the number found in `industry_key`. |
| `page` | number | — | Page number, starting at 1. |
| `per_page` | number | — | Results per page, at most 20. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tiktoktopads/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en?period=30&region=US",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TiktokTopAdsSearch = {
  results?: {
    ctr?: number;
    url?: string;
    cost?: number;
    ad_id?: string;
    format?: string;
    headline?: string;
    image_url?: string;
    objective?: string;
    video_url?: string;
    like_count?: number;
    industry_key?: string;
    advertiser_name?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    cursor?: string;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en?period=30&region=US",
});

const response = await fetch(`https://api.piloterr.com/v2/tiktoktopads/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TiktokTopAdsSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tiktoktopads/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en?period=30&region=US"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "ctr": 0.16,
      "url": "https://ads.tiktok.com/business/creativecenter/topads/7539904751544598536/pc/en?period=180",
      "cost": 2,
      "ad_id": "7539904751544598536",
      "format": "video",
      "headline": "Team up with your running partner in new Nike.",
      "image_url": "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/o8AUgsBAWKExQi2jK5zsHYAIbzIjdAEWMiiva~tplv-noop.image",
      "objective": "campaign_objective_conversion",
      "video_url": "https://v16m-default.tiktokcdn.com/2d4ab04c08ea0a8022cf4f9abc603d12/6b32cd1b/video/tos/alisg/tos-alisg-ve-51c800-sg/oksdQoB5UlYHAB2oOEvA8…",
      "like_count": 1864,
      "industry_key": "label_30101000000",
      "advertiser_name": "JD Sports"
    },
    {
      "ctr": 0.14,
      "url": "https://ads.tiktok.com/business/creativecenter/topads/7298743349665923073/pc/en?period=180",
      "cost": 2,
      "ad_id": "7298743349665923073",
      "format": "video",
      "headline": "Produtos raros e originais das maiores marcas de moda streetwear, nike, adidas e muito mais.",
      "image_url": "https://p19-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/oIxaKzUiKYBZEo8R7ZA6AsC6WGAKiIUprdYvA~tplv-noop.image",
      "objective": "campaign_objective_traffic",
      "video_url": "https://v16m-default.tiktokcdn.com/80a6a5ece4f37c91d1085c25fc627621/6b32cd25/video/tos/alisg/tos-alisg-ve-51c800-sg/ocdApBE6RrDXNlgzNjOiF…",
      "like_count": 10185,
      "industry_key": "label_30101000000",
      "advertiser_name": "Droper"
    }
  ],
  "pagination": {
    "next": "https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en?period=180&keyword=nike&page=2",
    "page": 1,
    "cursor": "2",
    "per_page": 10,
    "total_pages": 30,
    "total_results": 300
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ad cards: ad_id, url, advertiser_name, headline, format, image_url, video_url, like_count, ctr, cost, objective and industry_key. |
| `results[].ctr` | number |  |
| `results[].url` | string |  |
| `results[].cost` | integer |  |
| `results[].ad_id` | string |  |
| `results[].format` | string |  |
| `results[].headline` | string |  |
| `results[].image_url` | string |  |
| `results[].objective` | string |  |
| `results[].video_url` | string |  |
| `results[].like_count` | integer |  |
| `results[].industry_key` | string |  |
| `results[].advertiser_name` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages, next (Creative Center URL of the next page) and cursor. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.cursor` | string |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Brand monitoring** — Follow public mentions and engagement around your brand.
- **Social listening** — Analyse public conversations and trends.
- **Influencer research** — Qualify public creator profiles and audience metrics.
- **Ad intelligence** — Study competitors' public ads and creatives.
- **Content analytics** — Benchmark formats and engagement over time.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — TikTok Top Ads plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape TikTok Top Ads?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/tiktoktopads/ad` **100**, `/v2/tiktoktopads/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper) for plans.

### What data does the TikTok Top Ads API return?

Each endpoint returns structured JSON: **TikTok Top Ads Ad** — `ctr`, `url`, `cost`, `ad_id`, `format`, `source`; **TikTok Top Ads Search** — `results[]`, `results[].ctr`, `results[].url`, `results[].cost`, `results[].ad_id`, `results[].format`.

### How do I paginate TikTok Top Ads results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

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

- [Goodreads Scraper API](https://github.com/piloterr/goodreads-scraper)
- [Instagram Scraper API](https://github.com/piloterr/instagram-scraper)
- [Kick Scraper API](https://github.com/piloterr/kick-scraper)
- [Patreon Scraper API](https://github.com/piloterr/patreon-scraper)
- [Pinterest Scraper API](https://github.com/piloterr/pinterest-scraper)
- [Rate My Professors Scraper API](https://github.com/piloterr/ratemyprofessors-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tiktoktopads-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tiktoktopads-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tiktoktopads-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>TikTok Top Ads is a trademark of its respective owner. This repository is not affiliated with or endorsed by TikTok Top Ads. Examples are released under the MIT license.</sub>
