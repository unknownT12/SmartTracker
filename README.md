# Smart Expense Tracker

A modern web application for tracking expenses, managing budgets, and monitoring financial transactions.

## Features

- 📊 Budget Management
- 💰 Expense Tracking
- 📈 Visual Charts and Analytics
- 🎯 SETCoins Reward System
- 📱 Responsive Modern UI
- 🔐 Secure User Authentication

## Local Development

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd SmartEX-tracker-main
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   
   # On macOS/Linux:
   source venv/bin/activate
   
   # On Windows:
   venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create a `.env` file in the root directory:
   ```
   FLASK_SECRET_KEY=your_secret_key_here
   ```
   
   Generate a secret key:
   ```python
   import secrets
   print(secrets.token_hex(32))
   ```

5. **Run the application:**
   ```bash
   python app.py
   ```

6. **Access the application:**
   Open your browser and go to: `http://localhost:5000`

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions.

### Quick Deploy to Render (Recommended):

1. Push your code to GitHub
2. Go to [render.com](https://render.com) and create a new Web Service
3. Connect your GitHub repository
4. Set environment variable: `FLASK_SECRET_KEY`
5. Deploy!

## Project Structure

```
SmartEX-tracker-main/
├── app.py                 # Main Flask application
├── models.py              # User model
├── requirements.txt       # Python dependencies
├── Procfile              # For Heroku/Render deployment
├── runtime.txt           # Python version specification
├── .gitignore           # Git ignore file
├── database/            # SQLite database folder
├── static/              # CSS, images, etc.
│   ├── styles.css
│   └── images/
└── templates/           # HTML templates
    ├── index.html
    ├── login.html
    ├── signup.html
    ├── dashboard.html
    └── ...
```

## Technologies Used

- **Backend:** Flask, Flask-Login
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Charts:** Chart.js
- **Icons:** Font Awesome

## License

© 2025 Smart Expense Tracker. All rights reserved.

