# Quick Deploy Guide - SmartTracker

## Your Repository
- **GitHub:** https://github.com/unknownT12/SmartTracker.git
- **Username:** unknownT12
- **Repo Name:** SmartTracker

---

## Step 1: Push Code to GitHub

Run these commands in your project directory:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit your files
git commit -m "Initial commit - Smart Expense Tracker ready for deployment"

# Set main branch
git branch -M main

# Add your GitHub repository as remote
git remote add origin https://github.com/unknownT12/SmartTracker.git

# Push to GitHub
git push -u origin main
```

**If you get "remote origin already exists" error:**
```bash
git remote set-url origin https://github.com/unknownT12/SmartTracker.git
git push -u origin main
```

**If you get authentication errors:**
- Make sure you're logged into GitHub
- You may need to use a Personal Access Token instead of password
- Or use GitHub Desktop app

---

## Step 2: Deploy on Render

### 2.1 Create Account
1. Go to [render.com](https://render.com)
2. Sign up (use "Sign up with GitHub" for easiest setup)

### 2.2 Create Web Service
1. Click **"New +"** → **"Web Service"**
2. Click **"Connect account"** if GitHub isn't connected
3. Select repository: **unknownT12/SmartTracker**

### 2.3 Configure Settings
Fill in these exact values:

- **Name:** `smarttracker` (or your choice)
- **Region:** Choose closest to you
- **Branch:** `main`
- **Root Directory:** (leave empty)
- **Environment:** `Python 3`
- **Build Command:** 
  ```
  pip install -r requirements.txt
  ```
- **Start Command:**
  ```
  gunicorn app:app
  ```
- **Instance Type:** `Free`

### 2.4 Add Environment Variable
1. Scroll down to **"Environment Variables"**
2. Click **"Add Environment Variable"**
3. **Key:** `FLASK_SECRET_KEY`
4. **Value:** Generate one by running:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
   Copy the output and paste as the value
5. Click **"Add"**

### 2.5 Deploy
1. Click **"Create Web Service"**
2. Wait 2-3 minutes for deployment
3. You'll see build logs in real-time
4. When it says "Your service is live", click the URL!

---

## Your App URL
After deployment, your app will be at:
```
https://smarttracker.onrender.com
```
(Or whatever name you chose)

---

## Troubleshooting

### Build Fails
- Check that `requirements.txt` exists and has all dependencies
- Make sure `Procfile` exists with `web: gunicorn app:app`
- Check build logs in Render dashboard

### App Crashes
- Check logs in Render dashboard (click on your service → "Logs")
- Make sure `FLASK_SECRET_KEY` is set
- Verify database folder exists (it will be created automatically)

### Static Files Not Loading
- Make sure `static/` folder is in root directory
- Check that files are committed to GitHub

### Database Errors
- The database will be created automatically on first run
- Make sure `database/` folder exists in your repo structure

---

## Updating Your App

After making changes:

```bash
git add .
git commit -m "Your update message"
git push origin main
```

Render will automatically redeploy! (takes 1-2 minutes)

---

## Need Help?

- Check Render logs: Dashboard → Your Service → Logs
- Verify environment variables are set correctly
- Make sure all files are pushed to GitHub

