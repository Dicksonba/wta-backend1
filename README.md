# World Talent Arena - Frontend

React frontend for the World Talent Arena platform.

## Deploy to Railway via GitHub

### Step 1: Push to GitHub
```bash
# Create new repo on GitHub, then:
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/wta-frontend.git
git push -u origin main
```

### Step 2: Connect to Railway
1. Go to [railway.app](https://railway.app)
2. Open your **existing project** (where backend is deployed)
3. Click **"+ New"** → **"GitHub Repo"**
4. Select your `wta-frontend` repository

### Step 3: Set Environment Variable
Click frontend service → **Variables** → Add:

| Variable | Value |
|----------|-------|
| `REACT_APP_BACKEND_URL` | `https://your-backend.up.railway.app` |

> **Important:** Use your actual backend URL from Railway!

### Step 4: Generate Public URL
1. Click frontend service → **Settings**
2. Scroll to **"Networking"**
3. Click **"Generate Domain"**

### Step 5: Update Backend CORS
Go back to your backend service → Variables:
```
CORS_ORIGINS=https://your-frontend.up.railway.app
```

### Step 6: Test
Visit your frontend URL and try logging in!

## Local Development
```bash
yarn install
cp .env.example .env
# Edit .env with your backend URL
yarn start
```

## Features
- User authentication (login/register)
- Tournament brackets
- Video competitions
- User search
- Messaging system
- Trivia games
- Virtual gifts
- Admin dashboard

## Default Admin
- Email: `admin@worldtalentarena.com`
- Password: `admin123`
