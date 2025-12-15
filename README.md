# Mandaue Foam Philippines Scraper
> A focused data extraction tool that collects product listings and pricing from the Mandaue Foam Philippines online store. It helps teams track bed and bath products, monitor prices, and analyze catalog changes using clean, structured data.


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
  If you are looking for <strong>mandaue-foam-philippines-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product information from the Mandaue Foam Philippines website and converts it into structured datasets ready for analysis.
It solves the problem of manually tracking product catalogs and prices across a large e-commerce store.
The scraper is built for analysts, developers, and businesses that need reliable product data for research or monitoring.

### Built for E-commerce Insights
- Collects structured product and pricing data from a Shopify-based store
- Supports repeatable runs for ongoing catalog monitoring
- Outputs data suitable for analytics tools, spreadsheets, and apps
- Designed to scale across multiple product categories
- Focused on bed and bath retail data

## Features
| Feature | Description |
|----------|-------------|
| Product listing extraction | Captures product names, categories, and URLs accurately. |
| Price monitoring | Tracks current prices to support competitive analysis. |
| Category filtering | Focuses on bed and bath product segments. |
| Structured output | Delivers clean JSON-ready data for easy integration. |
| Repeatable runs | Enables consistent data collection over time. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier for each product. |
| product_name | Name of the listed item. |
| category | Product category within the store. |
| price | Current listed price of the product. |
| currency | Currency used for pricing. |
| product_url | Direct link to the product page. |
| availability | Stock or availability status. |
| images | Associated product image URLs. |

---
## Example Output

    [
      {
        "product_id": "MF-10231",
        "product_name": "Premium Cotton Bath Towel",
        "category": "Bath",
        "price": 899,
        "currency": "PHP",
        "product_url": "https://www.mandauefoam.ph/products/premium-cotton-bath-towel",
        "availability": "In Stock",
        "images": [
          "https://www.mandauefoam.ph/images/towel-1.jpg"
        ]
      }
    ]

---
## Directory Structure Tree

    Mandaue Foam Philippines Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_parser.py
    │   │   ├── category_handler.py
    │   │   └── shopify_client.py
    │   ├── exporters/
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track product prices, so they can spot pricing trends quickly.
- **Retail researchers** use it to study bed and bath catalogs, so they can understand market positioning.
- **Developers** use it to feed product data into dashboards, so they can automate reporting.
- **Business owners** use it to monitor competitors, so they can adjust pricing strategies.
- **Data teams** use it to build historical datasets, so they can analyze long-term changes.

---
## FAQs
**Is this scraper limited to bed and bath products only?**
The default configuration focuses on bed and bath categories, but the structure can be extended to other product types if needed.

**What format is the extracted data stored in?**
Data is exported in a structured JSON format that works well with analytics tools and custom applications.

**Can it handle frequent catalog updates?**
Yes, it’s designed for repeatable runs, making it suitable for tracking changes over time.

**Do I need advanced technical skills to run it?**
Basic familiarity with Python and configuration files is enough to get started.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of several hundred product records per minute, depending on category size.

**Reliability Metric:** Consistent success rates across repeated runs with stable output structure.

**Efficiency Metric:** Optimized requests minimize redundant data fetching and reduce runtime overhead.

**Quality Metric:** High data completeness with accurate product names, prices, and URLs across listings.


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
