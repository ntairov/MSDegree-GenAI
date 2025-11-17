# Quick Start Guide

This guide will help you get the Data Insights App running in 5 minutes.

## Prerequisites

- Python 3.12+ installed
- OpenAI API key with GPT-4o access
- CSV file: `Global Mobile Prices 2025.csv` in project root

## Step-by-Step Setup

### 1. Install Dependencies (2 minutes)

```bash
cd /Users/nazimtairov/Desktop/MasterDG/GenerativeAI
uv venv python 3.12
uv sync
```

Wait for all packages to install.

### 2. Configure API Key (1 minute)

**Option A: Using .env file (Recommended)**

Create `.env` file:
```bash
cp .env.example .env
```

Edit `.env` and add your OpenAI API key:
```env
OPENAI_API_KEY=sk-your-actual-api-key-here
```

**Option B: Enter in UI**

You can also enter the API key directly in the Streamlit sidebar when you launch the app.

### 3. Verify CSV File (30 seconds)

Make sure `Global Mobile Prices 2025.csv` exists:

```bash
ls -lh "Global Mobile Prices 2025.csv"
```

### 4. Launch Application (30 seconds)

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

### 5. Test the App (1 minute)

1. **Check Dashboard**: You should see business metrics and charts
2. **Try Sample Query**: Click "What are the top 5 most expensive phones?"
3. **Watch Console**: See logs in your terminal
4. **Custom Query**: Type your own question in the chat

## Quick Test Commands

```bash
# Test if CSV loads
python -c "import pandas as pd; df = pd.read_csv('Global Mobile Prices 2025.csv'); print(f'Loaded {len(df)} rows')"

# Test if packages are installed
python -c "import streamlit, openai, pandas, plotly; print('All packages installed!')"

# Run the app
streamlit run app.py
```

## Common Issues

**Issue**: "Module not found"
```bash
# Solution: Install requirements again
pip install -r requirements.txt --upgrade
```

**Issue**: "CSV file not found"
```bash
# Solution: Check file exists
ls -la *.csv
```

**Issue**: "OpenAI API error"
- Check your API key is correct
- Verify you have GPT-4o access
- Check your OpenAI credits

## Optional: Jira Configuration

To enable support tickets (optional):

1. Get Jira API token from https://id.atlassian.com/manage-profile/security/api-tokens
2. Add to `.env`:
```env
JIRA_SERVER=https://your-domain.atlassian.net
JIRA_EMAIL=your_email@example.com
JIRA_API_TOKEN=your_jira_token_here
JIRA_PROJECT_KEY=SUP
```

## Next Steps

- Read the full [README.md](README.md) for detailed documentation
- Try different sample queries
- Take screenshots for documentation
- Explore the codebase to understand the architecture

## Need Help?

- Check console logs for errors
- Review [README.md](README.md) troubleshooting section
- Use the in-app support ticket feature (if Jira configured)

---

**Ready to go! 🚀**

