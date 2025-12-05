# LinkedIn Company Ads Count Scraper
>This scraper counts how many ads a given company is running on LinkedIn by scanning the publicly available LinkedIn Ad Library. It’s designed for marketers, analysts, and agencies who want a quick way to estimate advertising activity and monitor competitors’ ad presence.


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
  If you are looking for <strong>LinkedIn Company Ads Count Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
The LinkedIn Company Ads Count Scraper fetches data about active (or recent) ads tied to a company — returning ad counts and related metadata. It’s useful for competitive intelligence, ad spend estimation, and campaign monitoring without manual inspection.

### What It Helps You Do
- Automatically fetch total number of LinkedIn ads for a target company.  
- Gauge advertising activity and market presence of your competitors.  
- Build datasets to track ad volume trends over time.  
- Integrate ad-count data into marketing dashboards or lead scoring.  

---
## Features
| Feature | Description |
|---------|-------------|
| **Company-level Ad Count** | Returns the number of ads associated with a company page. |
| **Automated Scraping** | No manual browsing — the scraper runs automatically. |
| **Proxy & Retry Support** | Handles rate limiting and ensures stable scraping. |
| **Structured JSON Output** | Clean data ready for analysis or export. |

---
## What Data This Scraper Extracts
| Field Name | Description |
|------------|-------------|
| companyName | Name of the LinkedIn company. |
| companyUrl | URL of the LinkedIn company page. |
| totalAds | Total number of ads detected in the LinkedIn Ad Library for this company. |
| dateChecked | Timestamp when the scrape was performed. |

---
## Example Output
    
    [
      {
        "companyName": "Tech Innovators LLC",
        "companyUrl": "https://www.linkedin.com/company/tech-innovators-llc",
        "totalAds": 27,
        "dateChecked": "2025-12-05T14:22:30Z"
      }
    ]

---
## Directory Structure Tree
    
    linkedin-company-ads-count-scraper/
    ├── src/
    │   ├── main.js
    │   ├── scraper/
    │   │   ├── ad_library_fetcher.js
    │   │   ├── company_parser.js
    │   │   └── count_aggregator.js
    │   ├── utils/
    │   │   ├── request_handler.js
    │   │   └── proxy_manager.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Marketing firms** monitor how often competitors advertise on LinkedIn.  
- **Ad agencies** build ad-volume trend reports for clients or industry sectors.  
- **Growth teams** prioritize outreach based on competitor ad intensity.  
- **Analysts** combine ad counts with other metrics for market intelligence.  
- **Media buyers** identify companies with high ad frequency for B2B opportunities.  

---
## FAQs

**Does this require LinkedIn login or cookies?**  
No — the scraper uses publicly available data from LinkedIn’s ad library.

**Does it show active ads only or historical ads too?**  
It counts all ads currently listed; historical visibility depends on what LinkedIn ad library retains.

**How accurate is the ad count?**  
Accuracy depends on LinkedIn’s public ad listing visibility; it reflects what is publicly accessible at the time of scraping.

**Can I monitor multiple companies automatically?**  
Yes — you can supply a list of company URLs and let the scraper iterate over them.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Counts company ads within seconds per request (assuming stable response).

**Reliability Metric:**  
Handles pagination and retries; success rate > 95% in typical runs.

**Efficiency Metric:**  
Minimal resource usage since only ad count metadata is fetched — fast and low-overhead.

**Quality Metric:**  
Outputs clean, standardized JSON suitable for dashboards, CRM data, or analytics.


---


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
