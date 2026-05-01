# Railway Deployment - Complete Setup Guide

## ✅ Pre-Deployment Checklist

- [x] Environment variables properly configured
- [x] Server listens on all interfaces (0.0.0.0)
- [x] CORS properly configured
- [x] Database connection strings validated
- [x] JWT secrets generated
- [x] Build scripts updated
- [x] .env files properly templated

## 🚀 Step-by-Step Railway Deployment

### Step 1: Prepare Your Repository

Ensure your Git repository is clean and all files are committed:

```bash
git status
git add .
git commit -m "Prepare for Railway deployment"
git push origin main
```

**Important**: Never commit `.env` files with real credentials. Only `.env.example` should be in the repo.

### Step 2: Create MongoDB Database

#### Option A: MongoDB Atlas (Recommended)
1. Go to https://www.mongodb.com/cloud/atlas
2. Create free account or sign in
3. Create a new project and cluster
4. Create database user with strong password
5. Whitelist all IPs (0.0.0.0/0) for Railway
6. Copy connection string: `mongodb+srv://username:password@cluster.mongodb.net/team-task-manager?retryWrites=true&w=majority`

#### Option B: Railway MongoDB Plugin
1. In Railway dashboard, you can add MongoDB plugin directly
2. Railway provides connection string automatically

### Step 3: Sign Up for Railway

1. Go to https://railway.app
2. Sign up with GitHub account
3. Authorize Railway to access your GitHub repositories

### Step 4: Create Backend Service

1. In Railway dashboard, click **"New Project"**
2. Select **"GitHub Repo"**
3. Select your `team-task-manager` repository
4. Railway will detect the project structure

**Configure Backend:**
1. Click on the backend service
2. Go to **"Settings"** tab
3. Set **"Root Directory"**: `backend`
4. Set **"Build Command"**: `npm install`
5. Set **"Start Command"**: `npm start`
6. Click **"Deploy"**

### Step 5: Add Environment Variables (Backend)

1. Go to backend service → **"Variables"** tab
2. Add the following variables:

```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/team-task-manager?retryWrites=true&w=majority
JWT_SECRET=<generate-random-secret>
JWT_EXPIRE=7d
NODE_ENV=production
PORT=5000
HOST=0.0.0.0
```

**Generate JWT Secret** (run in terminal):
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Copy from Railway:**
- Once deployed, Railway generates a public URL for the backend
- Example: `https://team-task-manager-backend-production-xxxx.railway.app`

### Step 6: Create Frontend Service

1. In the same Railway project, click **"New"** → **"Service"**
2. Select **"GitHub Repo"**
3. Select the repository again
4. Configure frontend:
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`

### Step 7: Add Environment Variables (Frontend)

1. Go to frontend service → **"Variables"** tab
2. Add:

```
REACT_APP_API_URL=https://your-backend-url-from-railway
```

Replace `your-backend-url-from-railway` with the actual backend URL from Step 5.

### Step 8: Deploy Services

1. Commit and push all changes to GitHub
2. Railway will automatically redeploy both services when you push

### Step 9: Test the Deployment

1. Go to frontend service → **"Deploy"** tab
2. Copy the frontend URL (example: `https://team-task-manager-frontend-production-xxxx.railway.app`)
3. Open in browser and test:
   - Register a new account
   - Login
   - Create a project
   - Add tasks
   - Check dashboard
   - Logout

## 🔍 Troubleshooting

### Backend not connecting to MongoDB
- ✅ Check MONGODB_URI is correct
- ✅ Verify MongoDB Atlas IP whitelist includes 0.0.0.0/0
- ✅ Check JWT_SECRET is set
- ✅ View logs: Railway Dashboard → Backend Service → Logs

### Frontend showing API errors
- ✅ Check REACT_APP_API_URL is correct in frontend variables
- ✅ Verify backend is deployed and running
- ✅ Check browser console for CORS errors
- ✅ Ensure backend CORS allows frontend domain

### Build failures
- ✅ Check Node version (requires >= 16)
- ✅ Verify package.json has all dependencies
- ✅ Check for syntax errors: `npm run build` locally first
- ✅ View Railway build logs for detailed errors

### Service keeps restarting
- ✅ Check for application errors in logs
- ✅ Verify all environment variables are set
- ✅ Ensure server listens on port 5000

## 📊 Monitoring

### View Logs
1. Railway Dashboard → Service → Logs tab
2. See real-time application output

### Check Status
1. Railway Dashboard → Deployments tab
2. See deployment history and status

### Metrics
1. Railway Dashboard → Metrics tab
2. Monitor CPU, memory, and other metrics

## 🔐 Security Checklist

- [x] Real credentials never in `.env.example`
- [x] JWT_SECRET is strong (32+ characters)
- [x] MongoDB whitelist restricts access
- [x] HTTPS enforced (Railway default)
- [x] Environment variables secured
- [x] Sensitive logs not exposed
- [x] CORS configured properly

## 📞 Getting Help

- Railway Docs: https://docs.railway.app
- MongoDB Atlas: https://docs.atlas.mongodb.com
- GitHub Actions: https://docs.github.com/en/actions

## 🎉 Success Indicators

✅ Backend service shows "Active" status
✅ Frontend service shows "Active" status
✅ Both services have public URLs
✅ Application loads without errors
✅ Database operations work
✅ Authentication flows work correctly
