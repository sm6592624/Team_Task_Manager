# Deployment Guide - Railway

## Prerequisites

- GitHub account
- Railway.app account (free tier available)
- Node.js 16+ installed locally

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Create a repository named `team-task-manager`
3. In your terminal, add the remote and push:

```bash
cd "c:\Users\sm659\New folder (10)\team-task-manager"
git remote add origin https://github.com/YOUR_USERNAME/team-task-manager.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Step 2: Setup MongoDB

Railway offers a MongoDB add-on, or you can use MongoDB Atlas:

### Option A: MongoDB Atlas (Recommended)
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free account
3. Create a new cluster
4. Get your connection string
5. Save it for later (e.g., `mongodb+srv://user:password@cluster.mongodb.net/team-task-manager`)

### Option B: Railway MongoDB
1. In Railway dashboard, click "New Project"
2. Select "Add Plugin"
3. Choose "MongoDB"
4. Railway will provide a MONGODB_URI automatically

## Step 3: Deploy Backend on Railway

1. Go to https://railway.app and sign in with GitHub
2. Click "New Project"
3. Select "GitHub Repo"
4. Choose your `team-task-manager` repository
5. Select "Deploy from GitHub"

6. Configure Backend Service:
   - Click "New" → "Service"
   - Select "GitHub Repo"
   - Select the repository
   - In "Root Directory", set: `backend`
   - In "Start Command", set: `npm start`

7. Add Environment Variables:
   - Go to Variables tab
   - Add:
     - `MONGODB_URI`: Your MongoDB connection string
     - `JWT_SECRET`: Generate a random secret (e.g., using `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)
     - `NODE_ENV`: `production`
     - `PORT`: `5000`

8. Click "Deploy"

## Step 4: Deploy Frontend on Railway

1. In the same Railway project, create another service:
   - Click "New" → "Service"
   - Select "GitHub Repo"
   - Select the repository
   - In "Root Directory", set: `frontend`
   - In "Build Command", set: `npm run build`
   - In "Start Command", set: `npx serve -s build -l 3000`

2. Add Environment Variables:
   - Get your backend URL from the backend service (it's in the service settings)
   - Add: `REACT_APP_API_URL`: `https://your-backend-url`

3. Click "Deploy"

## Step 5: Update Frontend API URL

Once both services are deployed:

1. Copy your backend service URL from Railway
2. Go to frontend service settings
3. Update `REACT_APP_API_URL` to your backend URL
4. Redeploy the frontend

## Step 6: Test the Application

1. Go to your frontend URL provided by Railway
2. Create an account
3. Test the following:
   - ✅ Login/Logout
   - ✅ Create a project
   - ✅ Add a task
   - ✅ View dashboard
   - ✅ Update task status

## Troubleshooting

### MongoDB Connection Error
- Verify `MONGODB_URI` is correct
- Check whitelist IP if using MongoDB Atlas (add `0.0.0.0/0` for Railway)

### CORS Issues
- Verify `REACT_APP_API_URL` is correctly set
- Check backend `server.js` has CORS enabled

### Frontend Blank Page
- Check browser console for errors (F12)
- Verify API URL is reachable
- Check backend service is running

### Backend 502 Error
- Check service logs in Railway dashboard
- Verify environment variables are set
- Ensure MongoDB connection string is valid

## Deploy Updates

When you push changes to GitHub:

1. Push your code to main branch:
```bash
git add .
git commit -m "Your message"
git push origin main
```

2. Railway will automatically redeploy both services

## Accessing Your Application

After successful deployment:

- **Frontend URL**: https://your-railway-domain.up.railway.app
- **Backend API**: https://your-railway-domain.up.railway.app/api
- **Health Check**: https://your-railway-domain.up.railway.app/api/health

## Important Notes

- All environment variables must be set before deployment
- MongoDB needs network access enabled (MongoDB Atlas: set IP to 0.0.0.0/0 for free tier)
- Railway provides free tier with limits - monitor usage
- Keep `JWT_SECRET` secure and unique
- Use strong database passwords

## Additional Resources

- Railway Docs: https://docs.railway.app
- MongoDB Atlas: https://www.mongodb.com/docs/atlas
- React Deployment: https://create-react-app.dev/deployment

---

**Live Application**: [Your deployed URL]
**GitHub Repository**: https://github.com/YOUR_USERNAME/team-task-manager
