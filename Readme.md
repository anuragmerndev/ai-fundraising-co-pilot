# 📡 Funding Copilot — AI Agent for Smarter Fundraising

**Built at MumbAI Hack Day 2025**  
By: Anurag Srivastava  

---

## 💡 Overview
Raising capital is one of the hardest challenges for founders.  
- Finding the right investors takes **weeks**  
- Outreach is often **generic and ignored**  
- Customizing pitch decks is **time-consuming**

**Funding Copilot** is an AI Agent that automates this process — helping founders save **80% of the time** spent on early fundraising.

---

## 🚀 What It Does

1. **Funding Radar**  
   - Tracks recent startup funding news (via Perplexity).  
   - Normalizes into structured data in Google Sheets.  

2. **Investor Enrichment**  
   - Builds investor profiles (sectors, stages, geography, thesis).  
   - Saves into `Investors` sheet for reuse.  

3. **Matching Agent**  
   - Compares startup vs investor.  
   - Returns a **Fit Score (0–100)** + reasons + recommended action.  
   - Logs results into `Matches` sheet.  
   - Sends Slack digest (top 3 fits).  

4. **Draft Pitch Decks**  
   - For high-fit matches (≥80), auto-generates a 7-slide draft pitch.  
   - Saves as Google Docs + shares link via Slack.  

---

## 🛠️ Tools Used
- **[Make.com](https://make.com)** — workflow automation  
- **OpenAI API** — matching & pitch generation  
- **Perplexity API** — funding & investor news  
- **Google Sheets** — data backbone  
- **Google Docs** — pitch drafts  
- **Slack** — alerts & digests  
- **GitHub** — blueprint storage & collaboration  

---

## 🎥 Demo & Blueprints
- 📹 **Demo Video:** [Watch here](https://drive.google.com/file/d/1wEI2GoLi1eBI8hejE9EzrBTkBJycrGpE/view?usp=drive_link)  

---

## 🔮 Next Steps
- Multi-startup support  
- Crunchbase / AngelList API integration  
- Automated deck generation via Gamma API  
- Email & LinkedIn outreach flows  

---

## 🙏 Credits
Built during **MumbAI Hack Day 2025**  
By [Anurag Srivastava](https://github.com/anuragmerndev)  

---