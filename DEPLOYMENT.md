# Deployment Guide for Smart Expense Tracker

This guide covers multiple deployment options for your Flask application.

## Prerequisites

1. Make sure you have a `FLASK_SECRET_KEY` environment variable set
2. Your database file should be in the `database/` folder
3. All dependencies are listed in `requirements.txt`

---

## Option 1: Render (Recommended - Free Tier Available)

Render is one of the easiest platforms to deploy Flask apps.

### Steps:

1. **Create a Render account** at [render.com](https://render.com)

2. **Create a new Web Service:**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository (or use manual deploy)

3. **Configure the service:**
   - **Name:** smart-expense-tracker (or your choice)
   - **Environment:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
   - **Instance Type:** Free tier

4. **Add Environment Variables:**
   - Go to "Environment" tab
   - Add: `FLASK_SECRET_KEY` = (generate a random secret key)

5. **Deploy:**
   - Click "Create Web Service"
   - Render will automatically deploy your app

### Update requirements.txt for Render:
Add gunicorn to requirements.txt:
```
gunicorn==21.2.0
```

---

## Option 2: Railway (Easy & Modern)

Railway offers a simple deployment process.

### Steps:

1. **Create account** at [railway.app](https://railway.app)

2. **Install Railway CLI** (optional):
   ```bash
   npm i -g @railway/cli
   ```

3. **Deploy:**
   - Click "New Project" → "Deploy from GitHub repo"
   - Select your repository
   - Railway auto-detects Flask apps

4. **Add Environment Variables:**
   - Go to "Variables" tab
   - Add: `FLASK_SECRET_KEY` = (your secret key)

5. **Configure:**
   - Railway will auto-detect Python
   - Make sure `requirements.txt` includes `gunicorn`

---

## Option 3: Heroku (Classic Option)

### Steps:

1. **Install Heroku CLI:**
   ```bash
   # macOS
   brew tap heroku/brew && brew install heroku
   
   # Or download from: https://devcenter.heroku.com/articles/heroku-cli
   ```

2. **Login to Heroku:**
   ```bash
   heroku login
   ```

3. **Create Heroku app:**
   ```bash
   heroku create your-app-name
   ```

4. **Set environment variable:**
   ```bash
   heroku config:set FLASK_SECRET_KEY=your_secret_key_here
   ```

5. **Deploy:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git push heroku main
   ```

6. **Open your app:**
   ```bash
   heroku open
   ```

### Update requirements.txt for Heroku:
Make sure `gunicorn` is in requirements.txt

---

## Option 4: PythonAnywhere (Free Tier Available)

Good for beginners, offers free hosting.

### Steps:

1. **Create account** at [pythonanywhere.com](https://www.pythonanywhere.com)

2. **Upload your files:**
   - Go to "Files" tab
   - Upload all your project files
   - Or use Git: `git clone https://github.com/yourusername/yourrepo.git`

3. **Create Web App:**
   - Go to "Web" tab
   - Click "Add a new web app"
   - Choose Flask and Python 3.10

4. **Configure WSGI file:**
   - Edit the WSGI file
   - Point it to your app:
   ```python
   import sys
   path = '/home/yourusername/yourproject'
   if path not in sys.path:
       sys.path.append(path)
   
   from app import app as application
   ```

5. **Set environment variables:**
   - In the Web app configuration, add:
   ```
   FLASK_SECRET_KEY=your_secret_key
   ```

6. **Reload the web app**

---

## Option 5: DigitalOcean App Platform

### Steps:

1. **Create account** at [digitalocean.com](https://www.digitalocean.com)

2. **Create App:**
   - Go to "Apps" → "Create App"
   - Connect your GitHub repository

3. **Configure:**
   - Select Python as the environment
   - Build command: `pip install -r requirements.txt`
   - Run command: `gunicorn app:app`

4. **Add Environment Variables:**
   - Add `FLASK_SECRET_KEY`

5. **Deploy**

---

## Important Notes for All Platforms:

### 1. Update requirements.txt
Make sure your `requirements.txt` includes:
```
Flask==3.0.0
Flask-Login==0.6.3
Werkzeug==3.0.1
python-dotenv==1.0.0
gunicorn==21.2.0
```

### 2. Generate a Secret Key
You can generate a secure secret key using Python:
```python
import secrets
print(secrets.token_hex(32))
```

### 3. Database Considerations
- SQLite works for small apps, but for production consider PostgreSQL
- The database file will be created automatically if it doesn't exist
- For production, consider using a managed database service

### 4. Static Files
Make sure your `static/` folder is included in deployment

### 5. Debug Mode
Make sure `debug=True` is removed or set to `False` in production:
```python
if __name__ == '__main__':
    app.run(debug=False)  # or use environment variable
```

---

## Quick Start (Render - Easiest):

1. Add `gunicorn==21.2.0` to `requirements.txt`
2. Push code to GitHub
3. Go to render.com → New Web Service
4. Connect GitHub repo
5. Set environment variable: `FLASK_SECRET_KEY`
6. Deploy!

Your app will be live at: `https://your-app-name.onrender.com`

---

## Troubleshooting:

- **Database errors:** Make sure the `database/` folder exists and is writable
- **Static files not loading:** Check that `static/` folder is in the root directory
- **500 errors:** Check logs in your hosting platform's dashboard
- **Secret key errors:** Make sure `FLASK_SECRET_KEY` environment variable is set

