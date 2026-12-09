# StudentStack 🎓

**Your All-in-One Launchpad for Tech Success**

StudentStack is a comprehensive dashboard for Computer Science students, aggregating internships, hackathons, grants, and community resources in one place. Built with vanilla JavaScript, Firebase, and powered by daily automated scrapers.

## ✨ Features

### 📊 **Live Opportunities**
- **Tech Jobs** - Internships, placements, spring weeks and graduate roles from Trackr
- **UK Hackathons** - Curated events from Luma
- **Grants & Scholarships** - Funding opportunities from UCAS

### 👥 **Community**
- **University Notes** - Share and verify module notes
- **Team Formation** - Find hackathon/project teammates
- **Moderation System** - Report and review content

### 🔐 **User Roles**
- **Basic Users** - Upload notes, create posts, set notifications
- **Moderators** - Verify content, manage reports
- **Admins** - Full platform control

### ⚡ **Smart Features**
- Personalised notification preferences
- Real-time content updates
- Role-based UI
- Daily data refresh

## 🛠️ **Tech Stack**

| Frontend | Backend | Automation |
|----------|---------|------------|
| HTML5 | Firebase Auth | GitHub Actions |
| Tailwind CSS | Cloud Firestore | Python Scrapers |
| Vanilla JavaScript | Firebase Storage | Daily 6AM UTC cron |
| | | Trackr, Luma, UCAS APIs |

## 🚀 **Live Site**

[https://mhmiah8.github.io/StudentStack/index.html](https://mhmiah8.github.io/StudentStack/index.html)

## 🔧 **Local Development**

1. **Clone the repo**
   ```bash
   git clone https://github.com/Mhmiah8/StudentStack.git
   cd StudentStack
   ```

2. **Firebase**
   - `js/firebase-config.js` holds the web config for the live Firebase project. Firebase web API keys are public by design; access is controlled by `firestore.rules`.
   - To run against your own Firebase project, replace the values in `js/firebase-config.js`.

3. **Run locally**
   ```bash
   python -m http.server 8000
   # Visit http://localhost:8000/index.html
   ```

## 🤖 **Automated Scrapers**

Three scrapers run daily at 6 AM UTC via GitHub Actions:

- **Trackr Scraper** (`trackr_scraper_final.py`) - tech jobs across four categories
- **Luma Scraper** (`luma/luma_api_scraper.py`) - UK hackathons
- **UCAS Scraper** (`ucas_scraper.py`) - scholarships and bursaries

The workflow is `.github/workflows/daily-scrape.yml`. Results are written to `data/` and committed back to the repo, and GitHub Pages redeploys the site with the fresh data. It can also be run by hand from the Actions tab (**Run workflow**).

## 👑 **User Roles & Permissions**

| Role | Permissions |
|------|-------------|
| **User** | Upload notes, create team posts, set notifications |
| **Mod** | Verify notes, manage reports, remove content |
| **Admin** | Grant mod status, ban users, full access |

## 📝 **Environment Variables**

Copy `.env.example` to `.env` for local scraper development. Every setting has a sensible default, for example:
```env
UCAS_PAGES=5
LUMA_LATITUDE=51.50853
LUMA_LONGITUDE=-0.12574
```

In GitHub Actions the same names can be set as repository variables to override the defaults.

## 🤝 **Contributing**

Want to add a feature or fix a bug? 
1. Fork the repo
2. Create a branch
3. Submit a PR

## 📄 **License**

MIT. See [LICENSE](LICENSE).

## 🙏 **Acknowledgments**

- Data sourced from Trackr, Luma, and UCAS
- Built for CS students, by students
