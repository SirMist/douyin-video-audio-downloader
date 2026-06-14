[Douyin Video Audio Downloader](https://apify.com/apple_yang/douyin-video-audio-downloader?fpr=data)

# 🎵 Douyin Video & Audio Downloader API

A **fast, stable, and developer-friendly API** for downloading **video and audio** from **Douyin (抖音)** using **video URLs only**.

Designed for **automation, batch processing, and production use**.

---

## 🚀 Overview

The **Douyin Video & Audio Downloader API** allows you to extract **reliable video and audio playback/download URLs** directly from Douyin video links.

### ✨ Key Highlights

- Supports **multiple video URLs in a single request**
- Returns **both video and audio download URLs**
- Includes **creator profile & engagement metrics**
- No browser automation, no UI scraping
- Built for **API products, SaaS, bots, and data pipelines**

If your workflow already contains Douyin video URLs, this API gives you **structured, production-ready media data** with minimal effort.

---

## 🎁 What You Can Get From This API

For **each Douyin video URL**, the API provides:

- 🎬 **Direct video playback & download URL**
- 🎧 **Direct audio-only download URL (MP3)**
- 📝 **Full video title / caption**
- ⏱️ **Accurate video duration (seconds)**
- 🕒 **Video publish time (Unix timestamp)**
- 📊 **Engagement metrics**

- Likes
- Comments
- Shares
- Collections
- Recommendation count
- 👤 **Creator profile data**

- Nickname
- Avatar URL
- Follower count
- Total likes received
- 🧾 **Request metadata**

- Error message (if any)
- API response timestamp

This makes the API ideal for **media downloading**, **content analysis**, **creator analytics**, and **automation workflows**.

---

## 💡 Typical Use Cases

### 📱 Content & Media Platforms

- Download and archive Douyin videos
- Extract audio tracks for reuse
- Build structured media libraries

### 🤖 Automation & Bots

- Telegram / Discord download bots
- Internal content ingestion pipelines
- No-code tools (Zapier, Make, n8n)

### 🧠 AI & Data Processing

- Speech-to-text pipelines
- Video summarization
- Audio analysis or music tagging

### 📊 Marketing & Research

- Engagement and trend analysis
- Creator performance tracking
- Campaign asset collection

---

## 🔌 Input Parameters

### Required Parameters

- **`videoUrls`** (array of strings)

A list of **Douyin video URLs** to process.

### Notes

- Multiple URLs can be submitted in one request
- Each URL is processed independently
- Invalid or unavailable videos will return an error message per item

---

## 📤 Output

The API returns an **array of result objects**, one for each processed Douyin video URL.

Each object contains media URLs, creator information, engagement metrics, and request metadata.

---

## 📋 Output Parameters

| Field | Type | Description |
| --- | --- | --- |
| `url` | string | Original Douyin video page URL |
| `title` | string | Video title / caption |
| `videoUrl` | string | Direct video playback or download URL |
| `audioUrl` | string | Direct audio-only download URL (MP3) |
| `createTime` | number | Video publish time (Unix timestamp, seconds) |
| `playCount` | number | Video play count |
| `commentCount` | number | Number of comments |
| `diggCount` | number | Number of likes |
| `shareCount` | number | Number of shares |
| `collectCount` | number | Number of collections (favorites) |
| `recommendCount` | number | Recommendation count (Douyin internal metric) |
| `nickname` | string | Creator nickname |
| `avatarUri` | string | Creator avatar URL |
| `followerCount` | number | Creator follower count |
| `totalFavorited` | number | Total likes received by the creator |
| `duration` | number | Video duration in seconds |
| `errMsg` | string | Error message (empty string if successful) |
| `timestamp` | string | API response timestamp (ISO 8601 format) |

---

## 📦 Output Example

```
[
  {
    "url": "https://www.douyin.com/video/7534679152504376595",
    "title": "雨天开车秒变“睁眼瞎”？玻璃起雾别慌！3步极速除雾法， 新手必存#雨天开车除雾正确方法 #新手司机 #新手开车 #青年创作者成长计划 @抖音汽车",
    "videoUrl": "https://www.douyin.com/aweme/v1/play/?file_id=038848bc80a74afcb2b5e7d9d68763fb&is_play_url=1&line=0&sign=80ba1979680fbc76608581591adeec52&source=PackSourceEnum_AWEME_DETAIL&video_id=v0200fg10000d288r6vog65gb1sarnig",
    "audioUrl": "https://sf5-hl-cdn-tos.douyinstatic.com/obj/ies-music/7534679156710247206.mp3",
    "createTime": 1754304200,
    "playCount": 0,
    "commentCount": 163,
    "diggCount": 3489,
    "shareCount": 1495,
    "collectCount": 4289,
    "recommendCount": 91,
    "nickname": "懂车小彬",
    "avatarUri": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_d3d9c772518cb0a6b28375ad865ac23f.jpeg?from=327834062",
    "followerCount": 286465,
    "totalFavorited": 2479119,
    "duration": 67.756,
    "errMsg": "",
    "timestamp": "2025-12-29T07:50:24.402Z"
  }
]
```

---

## ⭐ Why This API Is Different

### ⚡ Built for Batch & Scale

Most Douyin APIs focus on single-URL demos.
This API is designed for batch processing from day one.

### 🧼 Clean & Predictable Output

- Stable field names
- No redundant or unused fields
- Easy to map into databases and pipelines

### 🔒 No Login, No Cookies

- No Douyin account required
- No fragile cookie-based scraping
- Safer for long-term automation

### 🛠️ API-First, Product-Ready

- Designed for real production usage
- Suitable for SaaS products and internal systems

### 🇨🇳 Built by a Team from China, Native to Douyin & Chinese Content

Our team comes from **China**,, with deep, first-hand experience of **Douyin’s ecosystem and Chinese-language content**.

- We understand how Douyin actually works in real usage scenarios
- We accurately handle **Chinese titles, hashtags, emojis, and creator metadata**
- We stay closer to **platform changes, formats, and behaviors** than generic global scrapers

---

## ⚠️ Notes

- The response is always an array, even for a single video
- createTime is a Unix timestamp in seconds, not milliseconds
- When successful, errMsg is an empty string ("")
- If processing fails, errMsg will contain the error reason
- Download URLs may expire; store media files if long-term access is required
- Private or restricted videos are not supported

---

## 🧑‍💻 Support

Need help or custom solutions?

- 💬 Fast technical support
- 🧩 Custom API features available
- 🚀 Bulk usage & enterprise plans supported

👉 Reach out anytime — we’re happy to help you build faster.
Email:[support@apismith.online](mailto:support@apismith.online)