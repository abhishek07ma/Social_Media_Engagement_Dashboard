# Social Media Engagement Dashboard

A Power BI dashboard for analyzing social media engagement across **Instagram, LinkedIn, Twitter (X), and Facebook** — covering post performance, audience demographics, sentiment, and global reach.

![Dashboard Preview](Dashboard_Screenshot.jpeg)

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Social_Media_Engagement_Dashboard.pbix` | Power BI dashboard file |
| `Social_Media_Engagement.csv` | Raw dataset (~19,800 records) |
| `Dashboard_Screenshot.jpeg` | Preview of the dashboard |

---

## 📈 Dashboard Overview

The dashboard provides a multi-faceted view of social media performance with the following key sections:

### KPI Cards
- **Total Likes** — 9,937K
- **Total Comments** — 4,959K
- **Total Shares** — 1,990K
- **Total Engagements** — 16,886K

### Visualizations
- **Engagement by Platform** — Horizontal bar chart comparing total engagement across Instagram, Twitter, LinkedIn, and Facebook
- **Engagement over Time** — Line chart tracking monthly engagement trends (Aug 2021 – Mar 2024)
- **Engagement by Post Type** — Donut chart breaking down Video, Image, and Link post performance (~33% each)
- **Top Post Details** — Table of highest-performing posts with Likes, Comments, Shares, and Total Engagement
- **Platforms × Post Type** — Matrix showing engagement breakdown per platform per post type
- **Global Engagement Distribution** — Bing Maps visualization of worldwide audience reach

### Filters (Slicers)
- Date Range
- Platform
- Post Type
- Sentiment
- Audience Gender

---

## 🗂️ Dataset Schema

The CSV dataset contains **~19,800 rows** with the following columns:

| Column | Description |
|--------|-------------|
| `Platform` | Social media platform (Instagram, Facebook, Twitter, LinkedIn) |
| `Post ID` | Unique identifier (UUID) for each post |
| `Post Type` | Content format — Video, Image, or Link |
| `Post Content` | Text content of the post |
| `Post Timestamp` | Date and time of publication |
| `Likes` | Number of likes |
| `Comments` | Number of comments |
| `Shares` | Number of shares |
| `Impressions` | Total number of times the post was displayed |
| `Reach` | Unique accounts that saw the post |
| `Engagement Rate` | Engagement as a percentage of reach |
| `Audience Age` | Age of the engaging audience |
| `Audience Gender` | Gender of the engaging audience (Male, Female, Other) |
| `Audience Location` | Country of the engaging audience |
| `Audience Interests` | Primary interest category of the audience |
| `Campaign ID` | Associated campaign identifier (if applicable) |
| `Sentiment` | Post sentiment — Positive, Neutral, or Negative |
| `Influencer ID` | Associated influencer identifier (if applicable) |

**Date Range:** April 2021 – March 2024

---

## 🚀 Getting Started

### Prerequisites
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/social-media-engagement-dashboard.git
   cd social-media-engagement-dashboard
   ```

2. **Open the dashboard**
   - Launch Power BI Desktop
   - Open `Social_Media_Engagement_Dashboard.pbix`

3. **Refresh the data** *(optional — if you want to use a modified CSV)*
   - In Power BI, go to **Home → Transform Data → Data Source Settings**
   - Update the file path to point to your local copy of `Social_Media_Engagement.csv`
   - Click **Refresh**

---

## 🔍 Key Insights

- **Platform parity** — All four platforms show nearly equal total engagement (~4.2M each), suggesting a well-distributed content strategy
- **Post type balance** — Video, Image, and Link posts each account for roughly one-third of total engagement
- **Engagement peak** — Monthly engagement peaked around mid-2021 to mid-2022 (~0.5M/month) before stabilizing around 0.43–0.49M
- **Late 2023 drop** — Noticeable decline in engagement toward early 2024 (down to ~0.11M), which may warrant further investigation

---

## 🛠️ Customization

To adapt this dashboard for your own data:
1. Replace `Social_Media_Engagement.csv` with your own dataset, keeping the same column structure
2. Refresh the data model in Power BI
3. Adjust date filters and slicers as needed

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- Dashboard built with [Microsoft Power BI](https://powerbi.microsoft.com/)
- Map tiles provided by [Bing Maps](https://www.bing.com/maps)
