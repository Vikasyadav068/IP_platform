# Quick Deployment Steps - IP Platform

## 🚀 Fast Track Deployment (30 minutes)

### Part 1: Backend on Render (15 min)

1. **Go to Render.com** → Sign up with GitHub
2. **Create PostgreSQL Database**:
   - New + → PostgreSQL → Name: `ip-platform-db` → Create
   - 📋 Copy the "Internal Database URL"
3. **Create Web Service**:
   - New + → Web Service → Connect `Vikasyadav068/IP_platform`
   - Root Directory: `backend`
   - Runtime: Java
   - Build: `./mvnw clean install -DskipTests`
   - Start: `java -jar target/backend-0.0.1-SNAPSHOT.jar`
4. **Add Environment Variables** (in Render):
   ```
   DATABASE_URL = [paste Internal Database URL]
   SPRING_DATASOURCE_URL = [same as above]
   SPRING_DATASOURCE_USERNAME = ip_platform_user
   SPRING_DATASOURCE_PASSWORD = [from database URL]
   SERPAPI_KEY = [get from https://serpapi.com/]
   MAIL_USERNAME = [your Gmail]
   MAIL_PASSWORD = [Gmail App Password]
   ADMIN_EMAIL = [your email]
   SERVER_PORT = 8080
   ```
5. **Deploy** → Wait 5-10 minutes
6. **📋 Copy your backend URL**: `https://ip-platform-backend.onrender.com`

---

### Part 2: Frontend on Vercel (10 min)

1. **Go to Vercel.com** → Sign up with GitHub
2. **Import Project**:
   - Add New → Project → Select `Vikasyadav068/IP_platform`
   - Root Directory: `frontend`
   - Framework: Vite (auto-detected)
3. **Add Environment Variables** (in Vercel):
   ```
   VITE_API_URL = [paste your Render backend URL]
   
   # Firebase (from Firebase Console)
   VITE_FIREBASE_API_KEY = [from Firebase]
   VITE_FIREBASE_AUTH_DOMAIN = [from Firebase]
   VITE_FIREBASE_PROJECT_ID = [from Firebase]
   VITE_FIREBASE_STORAGE_BUCKET = [from Firebase]
   VITE_FIREBASE_MESSAGING_SENDER_ID = [from Firebase]
   VITE_FIREBASE_APP_ID = [from Firebase]
   VITE_FIREBASE_MEASUREMENT_ID = [from Firebase]
   ```
4. **Deploy** → Wait 2-5 minutes
5. **✅ Visit your live app!**

---

### Part 3: Final Setup (5 min)

1. **Update CORS in backend**:
   - Go to Render backend service
   - Add environment variable:
     ```
     CORS_ALLOWED_ORIGINS = https://your-vercel-app.vercel.app
     ```
   - Wait for auto-redeploy

2. **Test Everything**:
   - Open your Vercel URL
   - Try registering a user
   - Test patent search
   - ✅ You're live!

---

## 📋 Required Accounts & Keys

Before starting, get these ready:

1. **GitHub Account** ✅ (you have this)
2. **Render Account** → https://render.com (free)
3. **Vercel Account** → https://vercel.com (free)
4. **Firebase Project** → https://console.firebase.google.com (free)
   - Create project → Get config from Project Settings
5. **SerpAPI Key** → https://serpapi.com (free tier available)
6. **Gmail App Password**:
   - Go to https://myaccount.google.com/apppasswords
   - Generate new app password
   - Copy the 16-character code

---

## 🎯 Key URLs After Deployment

```
Frontend:  https://[your-app].vercel.app
Backend:   https://ip-platform-backend.onrender.com
Database:  (managed by Render)
```

---

## ⚠️ Common Issues & Fixes

**Backend won't start?**
- Check all environment variables are set
- Verify database URL is correct
- Check Render logs for errors

**Frontend can't connect?**
- Verify VITE_API_URL is correct
- Check CORS_ALLOWED_ORIGINS includes your Vercel domain
- Check browser console for errors

**First request slow?**
- Normal! Render free tier spins down after 15 min
- First request wakes it up (30-60 seconds)

---

## 🎉 Done!

Your full-stack application is now live and accessible worldwide!

**Need detailed instructions?** See `DEPLOYMENT_GUIDE.md`
