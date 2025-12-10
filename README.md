# Annonce Legal Figaro Scraper
> A powerful tool for extracting legal announcements from Figaro’s public listings. It helps uncover newly registered companies, understand their legal context, and gather structured business intelligence data. Ideal for sales prospecting, compliance checks, and market analysis.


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
  If you are looking for <strong>annonce-legal-figaro-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper automates the extraction of legal announcements published on Le Figaro’s announcement portal. It gathers detailed company information, legal structures, capital data, and announcement content.
It is designed for analysts, business developers, and anyone needing structured insights into new or updated company registrations.

### Legal & Commercial Intelligence Extraction
- Capture rich legal announcement details including denomination, legal form, capital, and headquarters.
- Filter results by city, announcement type, or date for targeted insights.
- Retrieve full raw text plus PDF justification files when available.
- Identify newly registered companies to prioritize outreach.
- Output data is structured and ready for CRM or analytics workflows.

## Features
| Feature | Description |
|----------|-------------|
| Targeted Legal Notice Extraction | Retrieves detailed attributes from company announcements such as name, legal form, capital, and registered address. |
| Multi-Criteria Filtering | Narrow results by date, announcement type, or city for precision targeting. |
| Full Raw Announcement Text | Provides the complete legal notice for verification and deeper analysis. |
| PDF Retrieval | Fetches downloadable PDF documents when available. |
| Optimized Prospecting | Quickly identify newly created or high-capital companies for B2B outreach. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| url | Source URL of the legal announcement. |
| title | Official title of the announcement. |
| siège | The company’s registered headquarters address. |
| forme | Legal structure of the entity (e.g., SAS, SARL). |
| dénomination | Official company name or denomination. |
| capital | Reported registered capital amount. |
| raw | Full raw legal announcement text. |
| pdf | Direct link to the PDF justification file (if available). |
| date | Announcement publication date. |
| city | City associated with the announcement. |
| annonce_type | Type of legal announcement such as constitution, modification, adjudication, etc. |

---
## Example Output


    {
      "url": "https://annonces-legales.lefigaro.fr/annonces-legales/careit-p-treffiagat-immatriculation-constitution/",
      "title": "CAREIT P TREFFIAGAT – Immatriculation – Constitution",
      "siège": "78 Avenue Raymond Poincaré 75116 Paris",
      "forme": "Société par actions simplifiée unipersonnelle",
      "dénomination": "CAREIT P TREFFIAGAT",
      "capital": "1 000 euros",
      "raw": "Suivant acte sous seing privé du 17/04/2025, a été constituée la société présentant les caractéristiques suivantes : ...",
      "pdf": "Télécharger le justificatif PDF"
    }

---
## Directory Structure Tree


    Annonce Legal Figaro Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── figaro_parser.py
    │   │   └── utils_format.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Sales teams** use it to identify newly created companies so they can prioritize outreach to high-value prospects.
- **Market analysts** use it to monitor legal announcements and detect industry trends or emerging business activities.
- **Compliance teams** use it to verify company status, legal form, and registration details for due-diligence workflows.
- **Real estate or financial firms** use it to track capital amounts and pinpoint investment-worthy entities.

---
## FAQs

**Q: Can I filter results by announcement type or city?**
Yes, you can apply filters such as city, date, and announcement type to refine your search results.

**Q: Do all announcements include a downloadable PDF?**
No, only some listings provide PDF justification files. When available, the scraper retrieves the link.

**Q: What format is the output data in?**
Output is delivered as structured JSON, making it easy to import into analytics dashboards or CRM systems.

**Q: Does it handle large volumes of announcements?**
Yes, the workflow is optimized to handle bulk extraction efficiently with stable performance.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction time per record is optimized to deliver results within seconds, even when parsing detailed announcement text.

**Reliability Metric:** Consistently achieves a high success rate across diverse announcement types and cities due to robust parsing logic.

**Efficiency Metric:** Handles batch queries with minimal resource consumption through streamlined data extraction routines.

**Quality Metric:** Produces highly complete and precise datasets, capturing nuanced legal data such as capital amounts, legal forms, and raw announcement details.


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
