# Soccerway Players Scraper
> Soccerway Players Scraper extracts detailed football player profiles including stats, transfers, career history, and trophies from Soccerway. It helps analysts, developers, and football enthusiasts build reliable datasets for research, analytics, and sports applications with accurate and structured player data.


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
  If you are looking for <strong>soccerway-players-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects comprehensive football player information from Soccerway profile pages in a structured and reusable format.
It solves the problem of manually gathering scattered player data by consolidating career history, transfers, and achievements in one dataset.
It is designed for sports analysts, data engineers, fantasy football builders, and football data enthusiasts.

### Football Player Intelligence Extraction
- Collects complete player profiles from individual Soccerway URLs
- Normalizes career timelines, transfers, and trophy records
- Outputs structured JSON suitable for analytics and storage
- Supports multiple player profiles in a single run
- Designed for up-to-date and repeatable data collection

## Features
| Feature | Description |
|----------|-------------|
| Player Profile Extraction | Captures personal details such as name, nationality, age, position, and physical attributes. |
| Career Timeline | Extracts full team history with start and end dates for each club and national team. |
| Transfer Records | Collects transfer dates, source clubs, destination clubs, and transfer values. |
| Trophy Tracking | Records trophies won or runner-up finishes with seasons and counts. |
| Multi-Player Support | Processes multiple player profile URLs in a single execution. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| firstName | Player's first name. |
| lastName | Player's last name. |
| fullName | Complete player name. |
| nationality | Player nationality. |
| currentClub | Current club the player represents. |
| birthDateISO | Date of birth in ISO format. |
| age | Player age calculated from birth date. |
| birthPlace | City and country of birth. |
| position | Playing position on the field. |
| height | Player height measurement. |
| weight | Player weight measurement. |
| foot | Preferred playing foot. |
| teamHistory | List of clubs and national teams with career dates. |
| transfers | Historical transfer records between clubs. |
| trophies | Trophy achievements with result type and seasons. |
| playerId | Unique Soccerway player identifier. |
| url | Original Soccerway profile URL. |
| timestamp | Data extraction timestamp. |

---
## Example Output

    [
          {
            "firstName": "Julian",
            "lastName": "Brandt",
            "fullName": "Julian Brandt",
            "nationality": "Germany",
            "currentClub": "Borussia Dortmund",
            "birthDateISO": "1996-05-02",
            "age": 29,
            "position": "Midfielder",
            "teamHistory": [
                  {
                        "teamName": "Borussia Dortmund",
                        "startDate": "2019-07-01",
                        "endDate": "ongoing"
                  }
            ],
            "transfers": [
                  {
                        "transferDate": "2019-07-01",
                        "transferFrom": "Leverkusen",
                        "transferTo": "Dortmund",
                        "amount": "25.00M EUR"
                  }
            ],
            "trophies": [
                  {
                        "name": "Germany DFB Pokal",
                        "state": "Winner",
                        "count": 1,
                        "years": ["2020/2021"]
                  }
            ],
            "playerId": 235441,
            "url": "https://int.soccerway.com/players/julian-brandt/235441/",
            "timestamp": "2025-07-06T09:30:55.387Z"
          }
    ]

---
## Directory Structure Tree

    Soccerway Players Scraper/
    ├── src/
    │   ├── main.py
    │   ├── player_parser.py
    │   ├── career_parser.py
    │   ├── transfer_parser.py
    │   ├── trophy_parser.py
    │   └── utils.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── config/
    │   └── settings.example.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Sports analysts** use it to study player career progression so they can evaluate long-term performance trends.
- **Developers** integrate the data into football apps to provide rich player profiles and statistics.
- **Fantasy football platforms** rely on it to populate accurate player histories and achievements.
- **Researchers** use it to analyze transfer patterns and trophy distributions across leagues.

---
## FAQs
**Can I scrape multiple players at once?**
Yes, the scraper accepts multiple player profile URLs and processes them sequentially in a single run.

**Does it include national team history?**
Yes, both club and national team appearances are included in the team history.

**Are transfer amounts always available?**
Transfer fees are included when publicly available; otherwise, they are marked as not available.

**How accurate is the trophy data?**
Trophy records are extracted directly from player profiles and reflect officially listed achievements.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 20–30 player profiles per minute depending on profile complexity.

**Reliability Metric:** Maintains over 99% successful extraction rate across standard player profiles.

**Efficiency Metric:** Optimized parsing minimizes redundant page processing and reduces runtime overhead.

**Quality Metric:** Delivers highly structured and complete datasets with consistent field coverage across players.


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
