# Anyphone Scraper (Anyphone - Mobile Phone Numbers)

>The Anyphone Scraper finds publicly accessible mobile phone numbers for leads by scouring the web and validating through multiple sources. Designed for lead generation and contact enrichment workflows, it helps you build contact lists with phone numbers for leads based on name, email or LinkedIn profile data.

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
  If you are looking for <strong>Anyphone Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
Anyphone uses AI-orchestrated web scraping to search public sources for phone numbers associated with provided leads. It merges results across sources, validates numbers, and returns a structured dataset — letting you skip manual, time-consuming searches and focus on outreach, CRM enrichment or lead analysis.

### Why It’s Useful
- Automatically finds phone numbers for leads (name, email, LinkedIn URL).  
- Works across multiple public sources for better coverage and validation.  
- Saves time compared to manual lookup or guesswork.  
- Outputs structured contact data ready for CRM import or analytics.

---
## Features
| Feature | Description |
|---------|-------------|
| Multi-Source Search | Scours public web sources to locate available mobile numbers. |
| AI-Driven Matching & Validation | Uses AI orchestration and heuristics to improve match accuracy and detect mobile lines. |
| Lead-Based Input Handling | Accepts leads with name, email, and/or LinkedIn URL; works with CSV upload or JSON input. |
| Contact Data Output | Returns phone numbers, their confidence score, source list and marks primary number. |
| Region & Proxy Support | Supports regional phone-format validation and optional proxy configuration for scraping. |
| API & SDK Access | Can be used through CLI, HTTP API, or via Apify client libraries (Python/JS). |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| name | Lead’s full name. |
| email | Lead’s email address (if provided). |
| linkedin_url | Lead’s LinkedIn profile URL (if provided). |
| phone_numbers | Array of found phone numbers with metadata (number, confidence, source, is_mobile flag). |
| primary_number | The best-matched phone number (if found). |
| confidence | Confidence score of the match (e.g. 0.85) indicating reliability. |
| sources | List of sources where the number was found (e.g. “linkedin”, “google_search”). |

---
## Example Output
    
    [
      {
        "name": "John Doe",
        "email": "john@example.com",
        "linkedin_url": "https://www.linkedin.com/in/johndoe",
        "phone_numbers": [
          {
            "number": "+15551234567",
            "confidence": 0.85,
            "sources": ["linkedin", "google_search"],
            "is_mobile": true
          }
        ],
        "primary_number": "+15551234567",
        "confidence": 0.85,
        "sources": ["linkedin", "google_search"]
      }
    ]

---
## Directory Structure Tree
    
    anyphone-scraper/
    ├── src/
    │   ├── main.js
    │   ├── search_engine/
    │   │   ├── scraper.js
    │   │   ├── validator.js
    │   │   └── ai_matcher.js
    │   ├── utils/
    │   │   ├── proxy_config.js
    │   │   ├── phone_formatter.js
    │   │   └── logger.js
    │   ├── config/
    │   │   └── input_schema.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Sales/BD teams** enrich lead lists with valid phone numbers for outreach.  
- **Recruiters/Staffing agencies** discover contact numbers for candidate databases.  
- **Marketing teams** build contact-rich lists for campaigns.  
- **Freelancers / Agencies** enhancing CRM records for clients with verified contact info.  
- **Data-driven tools** automating contact enrichment workflows for lead generation.  

---
## FAQs

**What inputs are supported?**  
Name + email + LinkedIn profile URL. CSV upload also supported.

**Does it only find mobile phone numbers?**  
It attempts to find mobile phone numbers and marks `is_mobile: true` when possible; quality depends on public availability.

**Is data collection ethical and compliant?**  
Yes — only publicly available data is used; tool advises compliance with GDPR, CCPA and site terms. :contentReference[oaicite:0]{index=0}

**What is the confidence score?**  
A heuristic score indicating how likely the matched phone number corresponds to the lead; used to pick a primary number.  

**Which formats does output come in?**  
JSON by default, but usable via Apify API; export into CSV/Excel possible via downstream processing.  

---
### Performance Benchmarks and Results

**Primary Metric:**  
About 30–60 seconds per lead search (varies by depth and number of sources). :contentReference[oaicite:1]{index=1}

**Reliability Metric:**  
Claims ≥85% validity for returned mobile numbers. :contentReference[oaicite:2]{index=2}

**Coverage Metric:**  
Targets ≥70% of leads to get at least one phone number (if publicly available). :contentReference[oaicite:3]{index=3}

**Quality Metric:**  
Provides structured phone number data with metadata — ready for CRM/lead-gen workflows with minimal cleanup.  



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
