# 🚀 Deployment Checklist

## Before You Start

### Required Accounts (all free tier available):
- [ ] GitHub account with code pushed ✅
- [ ] Render.com account
- [ ] Vercel.com account
- [ ] Firebase project
- [ ] SerpAPI account
- [ ] Gmail app password

---

## Step-by-Step Deployment

### 1️⃣ Backend on Render (15 minutes)

#### Create PostgreSQL Database
- [ ] Sign up at https://render.com with GitHub
- [ ] Click "New +" → "PostgreSQL"
- [ ] Name: `ip-platform-db`
- [ ] Select free tier → Create Database
- [ ] **Copy "Internal Database URL"** (you'll need this!)

#### Deploy Backend Service
- [ ] Click "New +" → "Web Service"
- [ ] Connect repository: `Vikasyadav068/IP_platform`
- [ ] Configure:
  - Root Directory: `backend`
  - Runtime: Java
  - Build: `./mvnw clean install -DskipTests`
  - Start: `java -jar target/backend-0.0.1-SNAPSHOT.jar`

#### Set Environment Variables
Add these in Render dashboard:
- [ ] `DATABASE_URL` = [Your Internal Database URL]
- [ ] `SPRING_DATASOURCE_URL` = [Same as DATABASE_URL]
- [ ] `SPRING_DATASOURCE_USERNAME` = `ip_platform_user`
- [ ] `SPRING_DATASOURCE_PASSWORD` = [From database URL]
- [ ] `SERPAPI_KEY` = [From https://serpapi.com/]
- [ ] `MAIL_USERNAME` = [Your Gmail]
- [ ] `MAIL_PASSWORD` = [Gmail App Password]
- [ ] `ADMIN_EMAIL` = [Your email]
- [ ] `SERVER_PORT` = `8080`

#### Deploy & Test
- [ ] Click "Create Web Service"
- [ ] Wait for deployment (5-10 minutes)
- [ ] **Copy your backend URL**: `https://[your-service].onrender.com`
- [ ] Test: Visit `https://[your-backend-url]/api/health`

---

### 2️⃣ Frontend on Vercel (10 minutes)

#### Import Project
- [ ] Sign up at https://vercel.com with GitHub
- [ ] Click "Add New..." → "Project"
- [ ] Select `Vikasyadav068/IP_platform`
- [ ] Root Directory: `frontend`
- [ ] Framework: Vite (auto-detected)

#### Set Environment Variables
Add these in Vercel dashboard:
- [ ] `VITE_API_URL` = [Your Render backend URL]
- [ ] `VITE_FIREBASE_API_KEY` = [From Firebase Console]
- [ ] `VITE_FIREBASE_AUTH_DOMAIN` = [From Firebase Console]
- [ ] `VITE_FIREBASE_PROJECT_ID` = [From Firebase Console]
- [ ] `VITE_FIREBASE_STORAGE_BUCKET` = [From Firebase Console]
- [ ] `VITE_FIREBASE_MESSAGING_SENDER_ID` = [From Firebase Console]
- [ ] `VITE_FIREBASE_APP_ID` = [From Firebase Console]
- [ ] `VITE_FIREBASE_MEASUREMENT_ID` = [From Firebase Console]

#### Deploy & Test
- [ ] Click "Deploy"
- [ ] Wait for deployment (2-5 minutes)
- [ ] **Copy your frontend URL**: `https://[your-app].vercel.app`
- [ ] Visit your app and test!

---

### 3️⃣ Final Configuration (5 minutes)

#### Update CORS
- [ ] Go back to Render backend service
- [ ] Add environment variable:
  - `CORS_ALLOWED_ORIGINS` = `https://[your-vercel-app].vercel.app`
- [ ] Save and wait for auto-redeploy

#### Test Everything
- [ ] Open frontend URL
- [ ] Register a new user
- [ ] Login works
- [ ] Search patents
- [ ] Submit feedback
- [ ] All features working

---

## 🎉 Deployment Complete!

**Your URLs:**
- Frontend: `https://[your-app].vercel.app`
- Backend: `https://[your-backend].onrender.com`

**Auto-Deploy Enabled:**
- Every push to `main` branch will auto-deploy to both platforms

---

## 📚 Documentation Files

- **Detailed Guide**: See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
- **Quick Steps**: See [QUICK_DEPLOY_STEPS.md](./QUICK_DEPLOY_STEPS.md)

---

## ⚠️ Important Notes

1. **Free Tier Limitations**:
   - Render: Backend sleeps after 15 min inactivity (first request may take 30-60s)
   - Vercel: 100GB bandwidth/month
   - PostgreSQL: 1GB storage

2. **Environment Variables**:
   - Never commit `.env` files to Git
   - Set them in platform dashboards (Render/Vercel)

3. **Database Password**:
   - Extract from the database URL: `postgres://user:PASSWORD@host:port/db`

4. **Gmail App Password**:
   - Regular Gmail password won't work
   - Must generate app-specific password at https://myaccount.google.com/apppasswords

---

## 🆘 Troubleshooting

**Backend won't start?**
- Check Render logs for errors
- Verify all environment variables are set
- Ensure database is running

**Frontend can't connect?**
- Check VITE_API_URL is correct
- Verify CORS settings
- Check browser console for errors

**Database connection failed?**
- Verify DATABASE_URL is correct
- Check username/password
- Ensure database is active

---

## ✅ Final Checklist

- [ ] Backend deployed on Render
- [ ] Database created and connected
- [ ] Frontend deployed on Vercel
- [ ] All environment variables configured
- [ ] CORS configured
- [ ] Health endpoint accessible
- [ ] User registration works
- [ ] Login works
- [ ] Patent search works
- [ ] All features tested

**Deployment Date**: _______________

**Frontend URL**: _________________________________

**Backend URL**: _________________________________
