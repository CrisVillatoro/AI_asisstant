# 🚀 Deployment Guide

## Quick GitHub Deployment Steps

### 1. Push to GitHub
```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: AI Knowledge Assistant demo"

# Add remote repository (replace with your GitHub username)
git remote add origin https://github.com/your-username/AI_asisstant.git

# Push to GitHub
git push -u origin main
```

### 2. Deploy to Streamlit Cloud
1. Go to [https://streamlit.io/cloud](https://streamlit.io/cloud)
2. Click "New app"
3. Connect your GitHub account
5. Select your repository: `AI_asisstant`
5. Main file path: `streamlit_app.py`
6. Click "Deploy!"

### 3. Your Live Demo URL
Your app will be available at:
`https://ai-asisstant-your-username.streamlit.app`

### 4. Alternative Deployment Platforms

**Heroku:**
- Add `setup.sh` file for Heroku-specific configuration
- Use the included `Procfile` for process management

**Railway/Render:**
- Works directly with the current `requirements.txt`
- Auto-deploys from GitHub commits

**Docker:**
```bash
# Build Docker image
docker build -t ai-assistant .

# Run locally
docker run -p 8501:8501 ai-assistant
```

### 5. Environment Variables (Optional)
If you want to add real AI integration later:
- `OPENAI_API_KEY` - For GPT integration
- `AZURE_OPENAI_ENDPOINT` - For Azure OpenAI
- `AZURE_OPENAI_API_KEY` - For Azure OpenAI

### 6. Custom Domain (Optional)
After deployment, you can set up a custom domain through:
- Streamlit Cloud settings
- Your DNS provider
- CNAME record pointing to your Streamlit app