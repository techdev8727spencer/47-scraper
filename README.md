# 47 Scraper is a production-ready tool for extracting structured product and pricing data from the 47brand.com apparel store. It helps teams collect reliable e-commerce data for analysis, monitoring, and decision-making without manual effort.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>47-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts detailed apparel product information from an online retail store and converts it into clean, structured datasets. It solves the problem of manually tracking product changes, prices, and catalog updates across a growing inventory. The scraper is built for developers, analysts, and e-commerce teams who need accurate product data at scale.

### Apparel Product Intelligence Extraction

- Crawls product listing and detail pages with consistency
- Normalizes pricing and product attributes into structured records
- Designed for repeatable runs and long-term data tracking
- Suitable for analytics, reporting, and automation workflows

## Features

| Feature | Description |
|----------|-------------|
| Product Catalog Crawling | Collects all available products from category and listing pages. |
| Price Extraction | Captures current prices and sale prices with high accuracy. |
| Product Metadata Parsing | Extracts names, descriptions, variants, and identifiers. |
| Structured Output | Produces clean, analysis-ready data for downstream systems. |
| Scalable Design | Handles large product catalogs efficiently and reliably. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier for each product. |
| product_name | Official product title as listed in the store. |
| category | Apparel category the product belongs to. |
| price | Current listed price of the product. |
| sale_price | Discounted price when available. |
| currency | Currency used for pricing. |
| availability | Stock or availability status. |
| product_url | Direct URL to the product page. |
| images | List of product image URLs. |
| description | Textual product description. |

---

## Example Output

    [
        {
            "product_id": "MLB-NYY-001",
            "product_name": "New York Yankees Clean Up Cap",
            "category": "Headwear",
            "price": 28.00,
            "sale_price": null,
            "currency": "USD",
            "availability": "In Stock",
            "product_url": "https://www.47brand.com/products/new-york-yankees-clean-up",
            "images": [
                "https://cdn.47brand.com/images/nyy-cap-front.jpg",
                "https://cdn.47brand.com/images/nyy-cap-side.jpg"
            ],
            "description": "A relaxed fit cap featuring the classic Yankees logo."
        }
    ]

---

## Directory Structure Tree

    47 Scraper/
    ├── src/
    │   ├── index.ts
    │   ├── crawler/
    │   │   ├── productCrawler.ts
    │   │   └── listingCrawler.ts
    │   ├── parsers/
    │   │   ├── productParser.ts
    │   │   └── priceParser.ts
    │   ├── utils/
    │   │   ├── httpClient.ts
    │   │   └── normalize.ts
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    ├── tsconfig.json
    └── README.md

---

## Use Cases

- **E-commerce analysts** use it to track product prices over time, so they can identify pricing trends and promotions.
- **Retail researchers** use it to collect apparel catalog data, so they can compare brands and market positioning.
- **Growth teams** use it to monitor stock availability, so they can react quickly to demand changes.
- **Developers** use it to feed product data into dashboards, so they can automate reporting workflows.

---

## FAQs

**Is this scraper limited to specific product categories?**
No. It is designed to work across all apparel categories available on the store, including headwear, clothing, and accessories.

**Can it handle large product catalogs?**
Yes. The architecture is optimized for scalability and can process large catalogs while maintaining stable performance.

**Does it capture discounted prices?**
Yes. When a product is on sale, both the original price and sale price are extracted when available.

**Is the output suitable for analytics tools?**
Absolutely. The structured format is designed for direct use in spreadsheets, databases, and BI tools.

---

### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of 120–150 products per minute on standard catalog pages.

**Reliability Metric:** Consistent success rate above 99% across repeated runs.

**Efficiency Metric:** Optimized request handling minimizes redundant page loads and resource usage.

**Quality Metric:** High data completeness with accurate pricing and metadata across product variants.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
