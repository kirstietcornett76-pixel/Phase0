## 🚀 Live Demo

**Project 6 - Interactive AI Learning Dashboard**

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://YOUR-APP-NAME.streamlit.app)

Try it live → **[Open Dashboard](https://YOUR-APP-NAME.streamlit.app)**

*(Deployed with Streamlit Community Cloud - Free)*

---

## 📸 Screenshots

**Dashboard Overview:**
```
[Screenshots will be added after first deployment]
- Main dashboard with key metrics
- Interactive charts and analytics
- Goal tracking visualization
- Data entry form
- History & export view
```

---

## 🎯 How to Deploy Your Own

### Option 1: Streamlit Community Cloud (Recommended - Free)

1. **Push your code to GitHub** (you've already done this! ✅)
2. Go to [streamlit.io/cloud](https://streamlit.io/cloud)
3. Click "New app"
4. Connect your GitHub repo (`Phase0`)
5. Select branch: `main`
6. Set main file path: `projects/project6/app.py`
7. Click "Deploy" 🚀

Your app will be live in minutes!

### Option 2: Heroku Deployment

1. Add `Procfile` to root:
```
web: streamlit run projects/project6/app.py --logger.level=error
```

2. Deploy:
```bash
heroku login
heroku create YOUR-APP-NAME
git push heroku main
```

### Option 3: Run Locally

```bash
cd projects/project6
streamlit run app.py
```

Open `http://localhost:8501` in your browser

---

## 📊 What the Dashboard Does

| Feature | Description |
|---------|-------------|
| **Overview** | 4 key metrics + weekly progress charts |
| **Analytics** | Topic breakdown + cumulative progress |
| **Goals** | Weekly goal tracking + milestones |
| **Log Entry** | Add new learning sessions in real-time |
| **History** | View all sessions + export to CSV |

---

## 🔗 Share Your Dashboard

Once deployed, share the link:
- **GitHub:** Add to README as a badge
- **LinkedIn:** Post your AI learning progress
- **Portfolio:** Show interactive projects
- **Job Applications:** Demonstrate full-stack skills

---

**Next Step:** Deploy your dashboard and share the live link! 🎉
