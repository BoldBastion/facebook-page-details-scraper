[Facebook Page Details Scraper](https://apify.com/alpha-scraper/facebook-page-details-scraper?fpr=data)

# Facebook Page Details Scraper — Apify Actor

![Apify Actor](https://img.shields.io/badge/Apify-Actor-blue) ![No login required](https://img.shields.io/badge/Login-Not%20Required-green) ![JSON output](https://img.shields.io/badge/Output-JSON-orange)

> Extract structured public data from Facebook Pages at scale — perfect for marketers, analysts, researchers, and data teams.

## 🔎 Short Overview

**Facebook Page Details Scraper** is an Apify actor that extracts comprehensive, publicly available data from **public Facebook Pages**. Provide page URLs and get back clean, normalized **JSON output** ready for analytics, CRM enrichment, lead generation, competitive research, brand monitoring, or dashboard ingestion.

**Primary keywords (for discovery):** Facebook Page scraper, Facebook page details extractor, Apify actor, social media data scraper, Facebook public data, bulk Facebook page scraping, Facebook page JSON, no-login Facebook scraper.

---

## 🚀 Why use this actor

- Collect consistent Facebook Page metadata across multiple pages in one run.
- No Facebook login required — works only with public pages.
- Outputs ready-to-use JSON for pipelines, dashboards, and automation.
- Reliable for use-cases like competitor analysis, influencer discovery, lead enrichment, and social media research.

---

## ✅ Key features

- Extracts full page identity and metadata (name, ID, username).
- Downloads profile and cover image URLs and other branding assets.
- Collects public `about` and `bio` text, category, contact info, and external links.
- Detects linked social profiles (Instagram, X/Twitter, YouTube, LinkedIn, TikTok, Pinterest).
- Returns followers and following counts where publicly visible.
- Accepts multiple URLs (batch mode) and returns a single combined JSON array.
- Clean schema and field-level normalization for easy ingestion.

---

## 📥 Installation & Run (Apify)

1. Add this actor to your Apify account or marketplace.
2. Provide a valid input (see examples below) and run the actor.
3. Download JSON output or push to Apify storage/workflow.

> Note: This actor is designed to run on Apify platform with recommended memory and proxy settings for large lists.

---

## 🧾 Input format (example)

Provide one or more public Facebook Page URLs in `startUrls`:

```
{
  "startUrls": [
    { "url": "https://www.facebook.com/barackobama" },
    { "url": "https://www.facebook.com/eminem/" },
    { "url": "https://www.facebook.com/virat.kohli" }
  ]
}
```

---

## 📊 Output Example (example)

```
[
  {
    "page_id": "100044322825129",
    "ad_page_id": "100044322825129",
    "page_name": "Barack Obama",
    "profile_url": "https://www.facebook.com/barackobama",
    "username": "barackobama",
    "profile_picture_url": "https://scontent.fbgw41-6.fna.fbcdn.net/v/t39.30808-1/250690662_437398757747548_5868572553327609292_n.jpg?stp=dst-jpg_tt6&cstp=mx1428x1428&ctp=s720x720&_nc_cat=1&ccb=1-7&_nc_sid=3ab345&_nc_ohc=nOgXy7JgmEIQ7kNvwF7kPJe&_nc_oc=AdnXZvR94sB8sCCXvDhMN_rIG5LaZExvhnaUUKKbyMfdg7PnVGaX3Fh2swiQO2HZiOU&_nc_zt=24&_nc_ht=scontent.fbgw41-6.fna&_nc_gid=-rKjzoR3vROHO9LWeAVkbQ&oh=00_Afrcgm4d5teCuDqKAgE2HBUFdODe8DtoFbQqmCIjy-8uVw&oe=69799994",
    "cover_photo_url": "https://scontent.fbgw41-1.fna.fbcdn.net/v/t39.30808-6/480365304_1187204736100276_4451644832586206452_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=111&ccb=1-7&_nc_sid=cc71e4&_nc_ohc=rsN5_JjIZTMQ7kNvwEik4HH&_nc_oc=AdmBTpAu72LfQ60zKywaNSrPZhcVE_Uzk6TnkIxxNFltCAXf9receY-N4F8p16G7taA&_nc_zt=23&_nc_ht=scontent.fbgw41-1.fna&_nc_gid=iYKDG7QpsHpiBmV7r8bYuQ&oh=00_Afpx0dx57pHVA0cJBl5HRj-yDuGOrMV8b88Ite1lkXL5Kw&oe=697992B7",
    "about": "Barack Obama. 56,542,526 likes · 2,076,551 talking about this. Dad, husband, former President, citizen.",
    "bio": "Barack Obama. 56,542,526 likes · 2,076,551 talking about this. Dad, husband, former President, citizen.",
    "category": "Politician",
    "website_url": "N/A",
    "website": "N/A",
    "contact info": "",
    "Social media info": {
      "instagram": "https://www.instagram.com/barackobama",
      "x": "https://x.com/barackobama",
      "linkedin": "https://linkedin.com/in",
      "youtube": "https://www.youtube.com/watch?v=f1J38FlDKxo",
      "pinterest": "https://pinterest.com/barackobama"
    },
    "email": "N/A",
    "phone": "N/A",
    "address": "N/A",
    "followers_count": "56M",
    "following_count": "9"
  },
  {
    "page_id": "100044534585203",
    "ad_page_id": "100044534585203",
    "page_name": "Eminem",
    "profile_url": "https://www.facebook.com/eminem/",
    "username": "eminem",
    "profile_picture_url": "https://scontent.fbgw41-3.fna.fbcdn.net/v/t39.30808-1/533044149_1345890886905385_825553454994677322_n.jpg?stp=dst-jpg_tt6&cstp=mx1000x1000&ctp=s720x720&_nc_cat=107&ccb=1-7&_nc_sid=3ab345&_nc_ohc=rdPuF1gxotwQ7kNvwGwbd4s&_nc_oc=Adn5Zkf5_oxXmOKkvfUFUF1rpg0h7hoKstSEn7LkiAVWq-gh-iy66wzCvZBiI2foi0A&_nc_zt=24&_nc_ht=scontent.fbgw41-3.fna&_nc_gid=GMnPr1ctI6747ajAKVzcJg&oh=00_AfolzDwpGX032Xv93KDiGie8va2g9cdwCH3b1Ixdf1ISqQ&oe=69797A00",
    "cover_photo_url": "https://scontent.fbgw41-1.fna.fbcdn.net/v/t39.30808-6/539278613_1356477842513356_5607304786593738613_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=111&ccb=1-7&_nc_sid=cc71e4&_nc_ohc=sdfrjaG2i44Q7kNvwHdfJP7&_nc_oc=AdnZRZmxdeaAJlpgvGKZFVJdh3PFNS6hHDVuK2wu-FC0y_4w9y2RqCkkwfGqxPJok4o&_nc_zt=23&_nc_ht=scontent.fbgw41-1.fna&_nc_gid=fRjneQhG1tkaz3ayRBSdoA&oh=00_Afp331W9tWCxte3YaaUlKc2RNSuV822Q5bHNuwaDIO1SnQ&oe=6979722C",
    "about": "Eminem. 93,570,749 likes · 12,398 talking about this. www.eminem.com\nwww.twitter.com/eminem\nwww.instagram.com/eminem",
    "bio": "Eminem. 93,570,749 likes · 12,398 talking about this. www.eminem.com\nwww.twitter.com/eminem\nwww.instagram.com/eminem",
    "category": "Musician/band",
    "website_url": "N/A",
    "website": "N/A",
    "contact info": "",
    "Social media info": {
      "instagram": "http://www.instagram.com/eminem",
      "twitter": "http://www.twitter.com/eminem",
      "youtube": "https://www.youtube.com/watch?v=f1J38FlDKxo"
    },
    "email": "N/A",
    "phone": "N/A",
    "address": "N/A",
    "followers_count": "93M",
    "following_count": "0"
  },
  {
    "page_id": "100044473084573",
    "ad_page_id": "100044473084573",
    "page_name": "Virat Kohli",
    "profile_url": "https://www.facebook.com/virat.kohli",
    "username": "virat.kohli",
    "profile_picture_url": "https://scontent.fbgw41-4.fna.fbcdn.net/v/t39.30808-1/301509805_627780922047672_6062793317280586582_n.jpg?stp=dst-jpg_tt6&cstp=mx1080x1080&ctp=s720x720&_nc_cat=105&ccb=1-7&_nc_sid=3ab345&_nc_ohc=tOcSn0BwXsIQ7kNvwHh7JeJ&_nc_oc=Adk4xx1AU4KuIYmGqR_ic8PXXN4t5XY3y_krzd4CptNIqqx3OEJ6VVnhwSSoXM2d6ic&_nc_zt=24&_nc_ht=scontent.fbgw41-4.fna&_nc_gid=7iAQE_hWGfzBWtva603JSw&oh=00_AfrheRi-Gc3OnicH9QtAVHFI6vcWnx_Kyn-4L2u-S6Zx2A&oe=69798464",
    "cover_photo_url": "https://scontent.fbgw41-4.fna.fbcdn.net/v/t1.6435-9/184351189_318239023001865_8766737625842569301_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=101&ccb=1-7&_nc_sid=cc71e4&_nc_ohc=WlamN5sY9S0Q7kNvwGFrxdu&_nc_oc=Adn9rmM84sRzEEU5w-ed7IVkHkJefA-itxpcxckEBjhitsk_Kec6ubm9sRxBF_c5icE&_nc_zt=23&_nc_ht=scontent.fbgw41-4.fna&_nc_gid=mlqHlKaHG9p8Xn0ZzMaigw&oh=00_Afr8ZnW45oAuLedNgIyP_V3pftxPrxILpJYuvfKfkhpKUw&oe=699B19D3",
    "about": "Virat Kohli. 51,903,585 likes · 828,190 talking about this. Athlete",
    "bio": "Virat Kohli. 51,903,585 likes · 828,190 talking about this. Athlete",
    "category": "Athlete",
    "website_url": "N/A",
    "website": "N/A",
    "contact info": "",
    "Social media info": {
      "instagram": "https://www.instagram.com/virat.kohli",
      "youtube": "https://www.youtube.com/watch?v=f1J38FlDKxo"
    },
    "email": "N/A",
    "phone": "N/A",
    "address": "N/A",
    "followers_count": "51M",
    "following_count": "25"
  }
]
```

---

## 📤 Output schema (normalized JSON)

The actor returns a JSON array where each element represents a Facebook Page. Example fields:

- `page_id` — Unique Facebook Page ID
- `ad_page_id` — Advertising-related Page ID (often same as `page_id`)
- `page_name` — Official Facebook Page name
- `profile_url` — Canonical Facebook Page URL
- `username` — Page username or handle
- `profile_picture_url` — URL of profile image
- `cover_photo_url` — URL of cover image
- `about` — Public "About" section text
- `bio` — Short bio or meta description
- `category` — Page category (e.g., Musician, Brand, Politician)
- `website_url` / `website` — External website linked on the page
- `contact_info` — Aggregated contact fields (email, phone, address if visible)
- `social_media_info` — Object containing detected external social links (instagram, x, youtube, linkedin, tiktok, pinterest)
- `email`, `phone`, `address` — Public contact details when available
- `followers_count`, `following_count` — Follower/following metrics (string or number)

> Fields that are not publicly available will be set to `"N/A"` or an empty string depending on configuration.

---

## 📌 Full output example

A short sample of the output is saved with the actor (see example run). The schema is designed for easy mapping into CRMs, analytics tools, and BI dashboards.

---

## ✅ Best Practices for Best Results

- ✔ Use **valid public Facebook Page URLs**
- ✔ Prefer **official pages** (brands, creators, businesses)
- ✔ Avoid private or restricted pages
- ✔ Run in batches for large lists
- ✔ Always validate URLs before running

---

## 🛠 Best practices & recommendations

- Use valid, public Facebook Page URLs only (no user profiles or private pages).
- For large lists, run the actor in batches to lower the risk of partial results.
- Use residential or high-quality proxies for high-volume runs to reduce block risks.
- Validate URLs before running — malformed URLs cause errors.
- If a page returns limited data, it usually means the page owner restricted public fields.

---

## ⚠️ Limitations & legal note

- This actor **only** scrapes **public** page information. It does not log in or access private content.
- Data availability depends on what the page owner has chosen to make public.
- Always ensure your usage complies with Facebook’s [terms of service] and local laws governing web scraping and data usage.

---

## 🐞 Troubleshooting & common issues

| Problem | Likely cause | Fix |
| --- | --- | --- |
| No data returned | Page is private or blocked | Confirm the URL is public and accessible from your location/proxy |
| Missing fields | Page does not expose that field publicly | None — field is not available for that page |
| Page not found | URL typo or removed page | Double-check URL, try opening in a browser |
| Partial output | Network/proxy issues or rate limits | Re-run in smaller batch or switch proxies |

---

## 🎯 Use cases & who benefits

- **Marketing teams** — competitor tracking, campaign planning, influencer discovery
- **Data analysts & researchers** — social media research, audience size comparison
- **Sales & BizDev** — lead enrichment, partner research, outreach lists
- **Automation engineers** — feed outputs into workflows, CRMs, and dashboards

---

## 🔧 Integration & automation

- Use Apify storage to save JSON output and connect to downstream systems.
- Combine with Apify tasks/workflows to schedule regular data pulls.
- Post-process followers or social links for enrichment with other APIs.

---

## ⚙️ Configuration & advanced options

- Batch size — control how many pages are processed per run.
- Timeout and retry settings — tune for reliability on flaky networks.
- Proxy configuration — recommended for high-throughput runs.

---

## 📚 Frequently Asked Questions (FAQ)

**Q: Do I need a Facebook account?**

A: No — this actor only reads **public** page data and does not require logging into Facebook.

**Q: Can it scrape private profiles?**

A: No — only public Facebook Pages are supported.

**Q: Can I run thousands of URLs?**

A: Yes, but use batching, proper proxies, and monitor for partial results. Consider distributing runs over time.

---

## 📝 License & attribution

This actor’s README and code are provided under the repository license (see LICENSE file). Attribution and credit where applicable.

---

## 📎 Discovery keywords

facebook page scraper, facebook page data extractor, facebook page details, apify actor, social media scraper, public facebook data, facebook page json, bulk facebook scraping, instagram linked from facebook, facebook followers count extractor

---

## 🔁 Changelog

- **v1.0** — Initial release with basic page fields, images, contact info, and social link detection.

---

## 🔖  Keywords (Implicitly Optimized)

- Facebook Page Scraper
- Facebook Page Data Extractor
- Facebook Page Metadata API
- Apify Facebook Scraper
- Facebook Business Page Data
- Facebook Public Page Information

---

---

# Here my another actors:

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)