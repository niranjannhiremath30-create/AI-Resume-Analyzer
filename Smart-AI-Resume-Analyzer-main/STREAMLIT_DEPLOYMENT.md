# Streamlit Cloud Deployment Guide

## Overview
This Smart AI Resume Analyzer app is optimized for **Streamlit Community Cloud**, which is the official platform for hosting Streamlit applications.

## Why Streamlit Cloud?
- ✅ **Built for Streamlit** - Perfect compatibility with all Streamlit features
- ✅ **Free tier available** - Deploy at no cost
- ✅ **Easy deployment** - Connect your GitHub repo and deploy in minutes
- ✅ **Automatic updates** - Changes pushed to GitHub automatically deploy
- ✅ **Secrets management** - Secure storage for API keys
- ✅ **Fast performance** - Optimized infrastructure for Streamlit

## Deployment Steps

### 1. Prepare Your GitHub Repository
Your code is already pushed to GitHub. Ensure your repository is public so Streamlit Cloud can access it.

**Repository:** https://github.com/niranjannhiremath30-create/AI-Resume-Analyzer

### 2. Sign Up for Streamlit Cloud
1. Go to https://streamlit.io/cloud
2. Click **"Start free"** or **"Sign up"**
3. Sign in with your GitHub account (this gives Streamlit Cloud access to your repos)

### 3. Deploy Your App
1. In Streamlit Cloud dashboard, click **"New app"**
2. Select your repository: `niranjannhiremath30-create/AI-Resume-Analyzer`
3. Choose the main branch
4. Set the main file path to: `app.py`
5. Click **"Deploy"**

### 4. Configure Secrets (Important!)
After deployment starts:

1. Click on your app's menu (⋯) → **"Settings"**
2. Go to **"Secrets"** tab
3. Add your API keys in TOML format:

```toml
GOOGLE_API_KEY = "your_actual_google_api_key"
GEMINI_API_KEY = "your_actual_google_api_key"
```

To get your Google API Key:
1. Visit https://aistudio.google.com/app/apikey
2. Click **"Create API Key"**
3. Copy the key and paste it into Streamlit Cloud Secrets

### 5. Wait for Deployment
- First deployment takes 2-5 minutes
- Your app will be live at: `https://share.streamlit.io/niranjannhiremath30-create/AI-Resume-Analyzer/main/app.py`

## File Structure for Streamlit Cloud

```
.
├── app.py                    # Main application entry point
├── requirements.txt          # Python dependencies
├── packages.txt             # System-level dependencies (for OCR, etc.)
├── .streamlit/
│   ├── config.toml          # Streamlit configuration
│   └── secrets.toml         # Secrets template (don't commit real secrets!)
├── config/                  # Configuration modules
├── utils/                   # Utility modules
├── style/                   # CSS styling
├── dashboard/               # Dashboard components
└── jobs/                    # Job search modules
```

## Troubleshooting

### Issue: "ModuleNotFoundError" or "No module named 'X'"
**Solution:** Check that all dependencies are in `requirements.txt`

### Issue: OCR/PDF extraction not working
**Solution:** Ensure `packages.txt` contains system dependencies:
- `tesseract-ocr` (for OCR)
- `poppler-utils` (for PDF processing)
- `chromium` (for web scraping)

### Issue: API key not recognized
**Solution:** In Streamlit Cloud Secrets, use exact key names:
- `GOOGLE_API_KEY` or `GEMINI_API_KEY`

### Issue: App crashes after deployment
**Solution:** 
1. Check the deployment logs (click **"Logs"** tab in your app)
2. Verify all required secrets are set
3. Check browser console for errors

## Performance Tips

1. **Cache expensive operations** using `@st.cache_data`:
   ```python
   @st.cache_data
   def load_model():
       return load_expensive_thing()
   ```

2. **Limit PDF size** - Set a reasonable file upload limit

3. **Use session state** for better state management (already implemented)

## Updating Your Deployed App

Simply push changes to your GitHub repository, and Streamlit Cloud will automatically redeploy your app within seconds!

## Support

- **Streamlit Docs:** https://docs.streamlit.io
- **Streamlit Cloud Docs:** https://docs.streamlit.io/streamlit-community-cloud
- **GitHub Issues:** https://github.com/niranjannhiremath30-create/AI-Resume-Analyzer/issues

---

**That's it!** Your app will be live on Streamlit Cloud and accessible to everyone on the internet.
