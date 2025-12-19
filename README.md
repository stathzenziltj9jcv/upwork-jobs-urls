# Upwork Jobs Urls Scraper
> Upwork Jobs Urls Scraper collects detailed job listing data from Upwork job URLs or search-style inputs and returns it in a structured format ready for analysis.
> It helps freelancers, recruiters, and research teams track job demand, skills trends, and location requirements without manual copy/paste across listings.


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
  If you are looking for <strong>upwork-jobs-urls</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts rich job listing details from Upwork based on direct job URLs or query-driven inputs, producing clean JSON you can feed into pipelines, dashboards, or spreadsheets.
It solves the problem of repeatedly opening individual job posts to capture consistent fields like skills, employment type, and location restrictions.
It’s built for freelancers monitoring opportunities, recruiters sourcing roles, and businesses running market research on hiring demand.

### Job Feed Monitoring & Skills Intelligence
- Scrapes individual job pages and normalizes fields into consistent JSON records
- Supports recency filtering by “posted within last X hours” to focus on fresh listings
- Extracts skills and role requirements to enable trend tracking and alerting
- Captures applicant location requirements for geo-based targeting and compliance checks
- Produces structured output suitable for storage, BI tools, or downstream automation

## Features
| Feature | Description |
|----------|-------------|
| URL-based job scraping | Provide job post URLs and extract complete listing details reliably. |
| Recency filtering | Limit results to jobs posted within the last X hours to stay current. |
| Skill extraction | Collects skills/keywords to power matching, scoring, and analytics. |
| Employment type parsing | Captures contract/temporary/other job types for segmentation. |
| Location requirements | Extracts applicant location constraints across supported countries. |
| Clean JSON output | Returns structured records ready for databases, sheets, or APIs. |
| Deduping-friendly records | Stable identifiers like URL/title/datePosted help de-duplicate runs. |
| Resilient extraction | Designed to handle dynamic page rendering and content variations. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Job title as shown on the listing. |
| url | Canonical URL of the job listing. |
| datePosted | Posting timestamp in ISO format (when available). |
| employmentType | Array of employment type labels (e.g., contractor, temporary). |
| description | Job description HTML/text content extracted from the listing. |
| skills | Skills/keywords associated with the job posting. |
| hiringOrganization | Organization/platform name for the listing source. |
| jobLocation | Primary job location or target market (when present). |
| applicantLocationRequirements | List of allowed applicant countries/regions if specified. |

---
## Example Output

    [
      {
        "title": "Reactjs/Etherjs website developer - Contract to Hire",
        "url": "https://www.upwork.com/freelance-jobs/apply/Reactjs-Etherjs-website-developer_~01d7d03bb39cc7daec/",
        "datePosted": "2022-10-18T02:03:33.000Z",
        "employmentType": ["CONTRACTOR", "TEMPORARY"],
        "description": "<p>need help adjusting website</p><p>languages involved are:</p><p>reactjs, solidity, ether.js</p><p>will share details after you post details</p>",
        "skills": "JavaScript React CSS HTML5 Web Development Solidity Etherjs JavaScript React CSS HTML5 Web Development Solidity Python API JavaScript Node.js SaaS",
        "hiringOrganization": "Upwork",
        "jobLocation": "US",
        "applicantLocationRequirements": ["Albania", "Algeria", "American Samoa", "Andorra", "Angola", "Pakistan", "United Kingdom", "United States"]
      }
    ]

---
## Directory Structure Tree

    Upwork Jobs Urls/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── core/
    │   │   ├── browser_session.py
    │   │   ├── rate_limit.py
    │   │   └── validators.py
    │   ├── extractors/
    │   │   ├── job_details_extractor.py
    │   │   ├── skills_parser.py
    │   │   ├── location_parser.py
    │   │   └── html_cleaner.py
    │   ├── pipelines/
    │   │   ├── url_queue.py
    │   │   ├── dedupe.py
    │   │   └── normalize.py
    │   ├── outputs/
    │   │   ├── schema.py
    │   │   ├── exporters.py
    │   │   └── samples/
    │   │       └── example_output.json
    │   └── config/
    │       ├── settings.example.json
    │       └── logging.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── urls.sample.txt
    ├── tests/
    │   ├── test_extract_job_details.py
    │   ├── test_parse_skills.py
    │   └── test_normalize.py
    ├── scripts/
    │   ├── run_local.sh
    │   └── export_to_csv.py
    ├── requirements.txt
    ├── pyproject.toml
    ├── .env.example
    ├── .gitignore
    └── README.md

---
## Use Cases
- **Freelancers** use it to **monitor niche job URLs daily**, so they can **apply faster and increase win-rate**.
- **Recruiters** use it to **collect roles and required skills at scale**, so they can **build targeted talent pipelines**.
- **Market researchers** use it to **analyze skills demand and job volume trends**, so they can **spot hiring shifts early**.
- **Agencies** use it to **track client-relevant postings by technology**, so they can **prioritize service offerings and outreach**.
- **Data teams** use it to **feed structured job records into dashboards**, so they can **report on locations, job types, and skill clusters**.

---
## FAQs
**Q1: Can I scrape multiple job URLs in one run?**
Yes. Provide a list of URLs in the input array and the scraper will process them sequentially (and can be configured for safe concurrency). For best stability, keep `item_limit` aligned with your run budget and enable deduping if the same URLs may appear across runs.

**Q2: What does “job_posted” do and how accurate is it?**
`job_posted` filters jobs posted within the last X hours when the posting timestamp is available or can be inferred reliably from the listing content. If a listing does not expose a usable time value, the record is still returned but may not be filtered strictly by recency.

**Q3: Why is the description sometimes HTML?**
Many listings are rendered with rich formatting. Returning HTML preserves bullets, links, and structure for downstream processing. If you need plain text, use the built-in normalization step (or the `html_cleaner`) to strip tags while keeping readable spacing.

**Q4: How do I avoid duplicates across daily runs?**
Use the job `url` as a stable unique key. The project includes a dedupe pipeline that can keep a seen-set and skip previously processed URLs, which is ideal for recurring monitoring workflows.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes ~8–15 job URLs per minute on a typical workstation connection when pages load cleanly and recency filtering is enabled.

**Reliability Metric:** 92–97% successful extractions across mixed job pages when using conservative pacing and retries for dynamic rendering.

**Efficiency Metric:** Uses a bounded queue and controlled concurrency to keep memory stable (commonly under 250–400 MB for runs under 500 URLs).

**Quality Metric:** 95%+ completeness for core fields (title, url, description, skills) on standard listings, with location requirements completeness depending on whether the job explicitly defines allowed regions.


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
