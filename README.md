# Das Örtliche Scraper

![banner](https://i.ibb.co/fzCg57Xm/Screenshot-2025-10-28-at-8-04-36.png)

👋 Welcome to the Das Örtliche Scraper! This actor extracts business listings and detailed information from the German directory service (dasoertliche.de). With this actor, you can easily gather comprehensive data about businesses, professionals, and services across Germany with contact information, addresses, phone numbers, and business categories.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-bJ7z3FxW8X6s0jqqZ-6QJeklTBjM-images.jpeg" alt="Dasoertliche.de Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/dasoertliche-de-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.3` |
| **Last Update** | Dec 1, 2025 |

---



The Das Örtliche Scraper is a web scraping tool that extracts business directory data from the official German directory service. It is useful for lead generation, market research, competitive analysis, and anyone interested in analyzing business opportunities in the German market.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `dasoertliche-de-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

- **Lead Generation**: Collect comprehensive business data including contact information, addresses, and phone numbers.
- **Market Research**: Analyze businesses by location, industry, and customer ratings.
- **Business Intelligence**: Study market trends, business categories, and service offerings.
- **Competitive Analysis**: Monitor businesses in specific industries or locations.

## Input 📥

To use this actor, provide the following input fields:

- **startUrls** (array, required): Direct URLs to scrape from dasoertliche.de. These should be search result pages or business listing pages.
- **maxItems** (integer, optional): Maximum number of business listings to extract. Example: `100`
- **proxyConfiguration** (object, optional): Apify proxy configuration. Default: `{ "useApifyProxy": false }`

**Important Notes:**

- The scraper requires `startUrls` to be provided as it needs specific search result pages to begin scraping.
- URLs should be from dasoertliche.de search results or business detail pages.
- The scraper will automatically follow pagination and extract business details.

Example input:

```json
{
  "startUrls": [
    {
      "url": "https://www.dasoertliche.de/Ergebnisse/M%C3%B6beltransporte/Aachen.html"
    }
  ],
  "maxItems": 50,
  "proxyConfiguration": { "useApifyProxy": true }
}
```

## Output 📤

The output is a dataset of business listing objects with the following key fields:

```json
{
  "title": "a&b Möbeltransport GmbH",
  "url": "https://www.dasoertliche.de/?form_name=detail&id=0001004012900500934628&recuid=5O2XOQEL6XKM3V6LKFQVKNNWCYJRCWSMHLVFCPLGOETSXNYC&niceid=a-b-M%C3%B6beltransport-GmbH-Aachen-Richterich-Schlo%C3%9F-Sch%C3%B6nau-Str&buc=1&verlNr=103&kw=a&ci=Aachen&recFrom=1&pagePos=1&lastFormName=search_nat&kgs=05334002&zvo_ok=1&hitno=0",
  "address": "Schloß-Schönau-Str. 4 52072 Aachen - Richterich Zum Kartenausschnitt Routenplaner",
  "telephone": ["0241 46 35 71 17", "0179 5 01 29 01"],
  "telefax": ["0241 46 35 94 81"],
  "website": "http://www.umzug-in-aachen.de",
  "email": null,
  "category": ["Möbeltransporte in Aachen"],
  "categoryUrl": [
    "https://www.dasoertliche.de/Themen/Möbeltransporte/Aachen.html"
  ],
  "openClosed": null,
  "totalRating": 1,
  "rating": "5/5 Sternen",
  "imagesFromOwner": [],
  "imagesFromOtherSources": [],
  "videos": [],
  "openingHours": [],
  "practiceDescription": null,
  "keywordDescription": null,
  "reviewSources": [
    {
      "source": "golocal",
      "total": 1,
      "url": "https://www.golocal.de/aachen/umzuege/a-b-moebeltransport-gmbh-ZD7nk/?utm_campaign=golocal_export&utm_medium=export_bpp&utm_source=dasoertliche"
    }
  ],
  "reviews": [
    {
      "date": "06.12.2016",
      "name": "abecker6",
      "via": "golocal",
      "urlVia": "https://www.golocal.de/aachen/umzuege/a-b-moebeltransport-gmbh-ZD7nk/?utm_campaign=golocal_export&utm_medium=export_bpp&utm_source=dasoertliche",
      "review": "„Mein Umzug verlief reibungslos.Das Team von a”",
      "urlFullReview": null
    }
  ],
  "externalReviews": []
}
```

## How many business listings can the Das Örtliche Scraper extract?

The scraper paginates through business listings and will extract up to the number specified in `maxItems`. If you want all available business listings, set a high value for `maxItems`.

## Why use the Das Örtliche Scraper?

- ⚡️ **Fast**: Quickly gather comprehensive business data for your needs.
- 🤙 **Easy to use**: No coding required—just input your search URLs and run.
- ☑️ **Well-Maintained**: Maintained by the Lexis Solutions team for reliability and updates.
- 🎯 **Flexible**: Support for various business categories and locations across Germany.
- 🔍 **Comprehensive**: Extracts detailed business information including contact details, ratings, and reviews.
- 🌍 **German Market Focus**: Specialized for the German business directory market.

## FAQ 💬

- **Can I scrape specific business categories?**

  - Yes, use search result URLs from dasoertliche.de that filter by specific categories or locations.

- **How do I get the right start URLs?**

  - Visit dasoertliche.de, perform your search with desired filters, and copy the resulting URL as a startUrl.

- **What if the website changes?**
  - If Das Örtliche changes its website structure, the scraper may need to be updated. Please report issues or request updates as needed.

## Need to scrape other business directories?

Explore related actors on Apify:

- [Herold.at Scraper](https://apify.com/lexis-solutions/herold-at-scraper) - Austrian business directory
- [Holidaycheck Scraper](https://apify.com/lexis-solutions/holidaycheck-scraper) - German travel reviews
- [Kununu Scraper](https://apify.com/lexis-solutions/kununu-scraper) - German employer reviews

---

👀 Need help or want a custom solution?

Lexis Solutions is a certified Apify Partner. We can help you with custom data extraction projects.

Contact us via [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)
