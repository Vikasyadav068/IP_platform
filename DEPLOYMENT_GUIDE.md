# Complete Deployment Guide for IP Platform

This guide will walk you through deploying your full-stack application:
- **Backend** (Spring Boot) → Render
- **Frontend** (React/Vite) → Vercel

---

## 📋 Prerequisites

Before starting, make sure you have:
- [x] GitHub account with your code pushed
- [ ] Render account (sign up at https://render.com)
- [ ] Vercel account (sign up at https://vercel.com)
- [ ] PostgreSQL database (will be created on Render)
- [ ] Firebase project credentials
- [ ] SerpAPI key
- [ ] Gmail app password for email sending

---

## Part 1: Deploy Backend to Render (Spring Boot)

### Step 1: Create Render Account
1. Go to https://render.com
2. Click **"Get Started for Free"**
3. Sign up with your GitHub account
4. Authorize Render to access your GitHub repositories

### Step 2: Create PostgreSQL Database
1. From Render Dashboard, click **"New +"** → **"PostgreSQL"**
2. Configure database:
   - **Name**: `ip-platform-db`
   - **Database**: `ip_platform`
   - **User**: `ip_platform_user`
   - **Region**: Choose closest to your location (e.g., Oregon for US West)
   - **Plan**: Select **Free** tier
3. Click **"Create Database"**
4. Wait for database to be created (2-3 minutes)
5. **Important**: Copy the following from the database page:
   - **Internal Database URL** (starts with `postgres://`)
   - **External Database URL** (for local testing if needed)
   - Keep this page open - you'll need these values!

### Step 3: Create Web Service for Backend
1. From Render Dashboard, click **"New +"** → **"Web Service"**
2. Connect your GitHub repository: `Vikasyadav068/IP_platform`
3. Configure the service:
   - **Name**: `ip-platform-backend`
   - **Region**: Same as your database
   - **Branch**: `main`
   - **Root Directory**: `backend`
   - **Runtime**: `Java`
   - **Build Command**: 
     ```bash
     ./mvnw clean install -DskipTests
     ```
   - **Start Command**:
     ```bash
     java -jar target/backend-0.0.1-SNAPSHOT.jar
     ```
   - **Plan**: Select **Free** tier

### Step 4: Configure Environment Variables
In the **Environment Variables** section, add these variables:

#### Database Configuration
```
DATABASE_URL = [Your Internal Database URL from Step 2]
SPRING_DATASOURCE_URL = [Your Internal Database URL from Step 2]
SPRING_DATASOURCE_USERNAME = ip_platform_user
SPRING_DATASOURCE_PASSWORD = [Password from database connection string]
```

#### SerpAPI Configuration
```
SERPAPI_KEY = [Your SerpAPI key from https://serpapi.com/]
```

#### Email Configuration (Gmail)
```
MAIL_USERNAME = [Your Gmail address]
MAIL_PASSWORD = [Your Gmail App Password - see instructions below]
ADMIN_EMAIL = [Your admin email address]
```

#### Application Configuration
```
SERVER_PORT = 8080
SPRING_JPA_HIBERNATE_DDL_AUTO = update
SPRING_JPA_SHOW_SQL = false
APP_EMAIL_ENABLED = true
```

**How to get Gmail App Password:**
1. Go to https://myaccount.google.com/apppasswords
2. Sign in to your Google account
3. Click "Select app" → choose "Mail"
4. Click "Select device" → choose "Other" → enter "IP Platform"
5. Click "Generate"
6. Copy the 16-character password (use this for MAIL_PASSWORD)

### Step 5: Deploy Backend
1. Click **"Create Web Service"** at the bottom
2. Render will start building your application
3. Wait for deployment (5-10 minutes for first deployment)
4. Look for **"Deploy succeeded"** message
5. **Copy your backend URL** (e.g., `https://ip-platform-backend.onrender.com`)
6. Test your backend: Open `https://your-backend-url.onrender.com/api/health` in browser
   - You should see a health check response

### Step 6: Update Backend application.properties for Production
You need to create `application.properties` file in backend:

1. Copy `application.properties.template` to `application.properties`
2. Update with production values (most will come from environment variables)
3. Add this to your `.gitignore` if not already there

---

## Part 2: Deploy Frontend to Vercel (React)

### Step 1: Create Vercel Account
1. Go to https://vercel.com
2. Click **"Sign Up"**
3. Sign up with your GitHub account
4. Authorize Vercel to access your repositories

### Step 2: Import Your Project
1. From Vercel Dashboard, click **"Add New..."** → **"Project"**
2. Select **"Import Git Repository"**
3. Find and select `Vikasyadav068/IP_platform`
4. Click **"Import"**

### Step 3: Configure Project Settings
1. **Framework Preset**: Should auto-detect as **Vite**
2. **Root Directory**: Click "Edit" and enter `frontend`
3. **Build Command**: `npm run build` (should be auto-detected)
4. **Output Directory**: `dist` (should be auto-detected)
5. **Install Command**: `npm install` (should be auto-detected)

### Step 4: Configure Environment Variables
Click on **"Environment Variables"** and add:

```
VITE_API_URL = [Your Render Backend URL from Part 1, Step 5]
```

Example: `https://ip-platform-backend.onrender.com`

**Firebase Configuration** (from your Firebase console):
```
VITE_FIREBASE_API_KEY = [Your Firebase API Key]
VITE_FIREBASE_AUTH_DOMAIN = [Your Firebase Auth Domain]
VITE_FIREBASE_PROJECT_ID = [Your Firebase Project ID]
VITE_FIREBASE_STORAGE_BUCKET = [Your Firebase Storage Bucket]
VITE_FIREBASE_MESSAGING_SENDER_ID = [Your Firebase Messaging Sender ID]
VITE_FIREBASE_APP_ID = [Your Firebase App ID]
VITE_FIREBASE_MEASUREMENT_ID = [Your Firebase Measurement ID]
```

**How to get Firebase credentials:**
1. Go to https://console.firebase.google.com/
2. Select your project (or create a new one)
3. Click gear icon → Project Settings
4. Scroll down to "Your apps" section
5. If no web app exists, click "Add app" → Web icon
6. Copy all the config values

### Step 5: Deploy Frontend
1. Click **"Deploy"**
2. Vercel will build and deploy your app (2-5 minutes)
3. Wait for **"Deployment succeeded"** message
4. **Copy your frontend URL** (e.g., `https://ip-platform-xyz.vercel.app`)
5. Click "Visit" to see your live app!

---

## Part 3: Update Backend CORS Configuration

Your backend needs to allow requests from your Vercel frontend URL.

### Option 1: Update via Render Environment Variable
Add this environment variable to your Render backend:
```
CORS_ALLOWED_ORIGINS = https://your-vercel-app.vercel.app
```

### Option 2: Update WebConfig.java (Recommended)
Update `backend/src/main/java/com/example/backend/config/WebConfig.java`:

```java
@Value("${cors.allowed.origins:http://localhost:5173,http://localhost:3000}")
private String allowedOrigins;
```

Then in Render, add environment variable:
```
CORS_ALLOWED_ORIGINS = https://your-vercel-app.vercel.app,http://localhost:5173
```

After making changes, commit and push to GitHub - both platforms will auto-redeploy.

---

## Part 4: Post-Deployment Testing

### Test Backend:
1. Open `https://your-backend-url.onrender.com/api/health`
2. Should return health status
3. Test other endpoints like `/api/patents/search`

### Test Frontend:
1. Open your Vercel URL
2. Test user registration and login
3. Try searching for patents
4. Check all features work properly

### Common Issues:

**Backend won't start:**
- Check Render logs for errors
- Verify all environment variables are set correctly
- Ensure database connection string is correct

**Frontend can't connect to backend:**
- Verify VITE_API_URL is set correctly in Vercel
- Check browser console for CORS errors
- Ensure backend CORS allows your frontend domain

**Database connection errors:**
- Verify DATABASE_URL in Render environment variables
- Check database is running on Render
- Ensure Spring datasource properties are correct

---

## Part 5: Enable Auto-Deploy

Both platforms support automatic deployments:

### Render:
- Already enabled by default
- Every push to `main` branch will trigger deployment
- Check "Auto-Deploy" is set to "Yes" in service settings

### Vercel:
- Already enabled by default
- Every push to `main` branch will trigger deployment
- You can configure this in Project Settings → Git

---

## 📝 Important URLs to Save

After deployment, save these URLs:

```
Frontend URL: https://your-app.vercel.app
Backend URL: https://your-backend.onrender.com
Database: [Render Database Dashboard URL]
```

---

## 🎉 You're Live!

Congratulations! Your full-stack application is now deployed and accessible worldwide.

### Next Steps:
1. **Custom Domain**: Both Render and Vercel support custom domains
2. **Monitoring**: Set up monitoring for uptime and errors
3. **SSL**: Both platforms provide free SSL certificates automatically
4. **Scaling**: Upgrade plans as your user base grows

### Free Tier Limitations:
- **Render Free**: Spins down after 15 minutes of inactivity (first request may be slow)
- **Vercel Free**: 100GB bandwidth per month
- **PostgreSQL Free**: 1GB storage, 97 hours/month runtime

---

## 🆘 Need Help?

- **Render Docs**: https://render.com/docs
- **Vercel Docs**: https://vercel.com/docs
- **Spring Boot on Render**: https://render.com/docs/deploy-spring-boot

---

## 📌 Checklist

- [ ] Render account created
- [ ] PostgreSQL database created on Render
- [ ] Backend deployed to Render
- [ ] All backend environment variables configured
- [ ] Backend health check endpoint working
- [ ] Vercel account created
- [ ] Frontend deployed to Vercel
- [ ] All frontend environment variables configured (API URL + Firebase)
- [ ] CORS configuration updated
- [ ] Frontend can connect to backend
- [ ] User registration/login working
- [ ] Patent search functionality working
- [ ] All features tested

**Deployment Date**: _______________
**Frontend URL**: _______________
**Backend URL**: _______________
