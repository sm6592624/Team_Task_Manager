# Railway Deployment - Verification Checklist

## ✅ Pre-Deployment Requirements

### Environment Files
- [x] `.env.example` exists in backend with placeholder values (no real credentials)
- [x] `.env.example` exists in frontend with correct configuration
- [x] Real `.env` files are in `.gitignore`
- [x] All sensitive information uses environment variables

### Backend Configuration
- [x] `server.js` listens on `0.0.0.0` and `PORT` environment variable
- [x] CORS is properly configured for production
- [x] Environment variables required: `MONGODB_URI`, `JWT_SECRET`
- [x] Error handling middleware is implemented
- [x] Health check endpoint exists (`/health` and `/api/health`)
- [x] `package.json` has all dependencies
- [x] `package.json` has proper Node.js version requirement (>=16)
- [x] `railway.json` is properly configured
- [x] Procfile has correct start command

### Frontend Configuration
- [x] API client uses `REACT_APP_API_URL` environment variable
- [x] `package.json` has all dependencies including `react-scripts`
- [x] `package.json` scripts: `build`, `start`, `dev`
- [x] `.env.example` has `REACT_APP_API_URL` placeholder
- [x] Procfile runs build then starts serve
- [x] React Router is properly configured
- [x] Protected routes require authentication

### Database
- [x] MongoDB models are properly defined
- [x] User authentication model is complete
- [x] Project management model is complete
- [x] Task management model is complete
- [x] Mongoose schemas have proper validation
- [x] Database indexes are set up (Task model)

### API Routes
- [x] Authentication routes: register, login, getMe
- [x] Project routes: CRUD operations
- [x] Project member routes: add/remove members
- [x] Task routes: CRUD operations
- [x] Dashboard stats route exists
- [x] All routes use proper authentication middleware

### Controllers & Business Logic
- [x] Auth controller validates input
- [x] Auth controller generates JWT tokens
- [x] Project controller handles authorization
- [x] Task controller filters by user
- [x] Error handling in all controllers
- [x] Status codes are appropriate

### Middleware
- [x] Authentication middleware verifies JWT
- [x] Authentication middleware attaches user to request
- [x] Role-based authorization exists
- [x] Error handler catches all exceptions
- [x] CORS middleware allows cross-origin requests

### Documentation
- [x] README.md has complete project description
- [x] QUICKSTART.md has local development setup
- [x] DEPLOYMENT.md has deployment instructions
- [x] API.md has complete API documentation
- [x] PROJECT_SUMMARY.md lists all features
- [x] RAILWAY_DEPLOYMENT.md has step-by-step Railway guide

---

## 🚀 Deployment Steps

### Step 1: Verify Git Repository
```bash
# Check status
git status

# Ensure all files are committed
git add .
git commit -m "Prepare for Railway deployment"

# Verify no .env files are committed
git ls-files | grep "\.env$"  # Should return nothing
```

### Step 2: Test Locally
```bash
# Backend
cd backend
npm install
# Copy .env.example to .env and fill in values
npm start

# Frontend (in new terminal)
cd frontend
npm install
npm run build
npm start

# Test at http://localhost:3000
```

### Step 3: Create Railway Account
- Go to https://railway.app
- Sign up with GitHub
- Authorize Railway

### Step 4: Create MongoDB Database
- Use MongoDB Atlas (free tier)
- Create cluster
- Get connection string
- Whitelist 0.0.0.0/0

### Step 5: Deploy Backend
1. New Project → GitHub Repo → Select repository
2. Configure: Root Directory = `backend`
3. Set environment variables:
   - `MONGODB_URI` = your connection string
   - `JWT_SECRET` = generate random secret
   - `NODE_ENV` = production
   - `PORT` = 5000
   - `HOST` = 0.0.0.0
4. Deploy

### Step 6: Deploy Frontend
1. New Service → GitHub Repo → Select repository
2. Configure: Root Directory = `frontend`
3. Set environment variables:
   - `REACT_APP_API_URL` = backend URL from step 5
4. Deploy

### Step 7: Test Deployment
1. Go to frontend URL
2. Register new account
3. Login
4. Create project
5. Add tasks
6. Verify dashboard

---

## 🔍 Testing Checklist

### Authentication
- [ ] Register new user with valid email
- [ ] Register fails with duplicate email
- [ ] Login with correct credentials
- [ ] Login fails with wrong password
- [ ] JWT token is stored in localStorage
- [ ] Protected routes redirect to login
- [ ] Get current user endpoint works

### Projects
- [ ] Create new project
- [ ] See project in list
- [ ] Update project details
- [ ] Add member to project
- [ ] Remove member from project
- [ ] Delete project
- [ ] Archive project
- [ ] Complete project

### Tasks
- [ ] Create task in project
- [ ] Assign task to user
- [ ] Update task status (todo → in-progress → review → completed)
- [ ] Set task priority
- [ ] Update task details
- [ ] Delete task
- [ ] Filter tasks by status

### Dashboard
- [ ] See dashboard stats
- [ ] Show task count by status
- [ ] Show overdue tasks
- [ ] Show completed tasks

### General
- [ ] No 404 errors
- [ ] No console errors
- [ ] No CORS errors
- [ ] API calls succeed
- [ ] Page load times are reasonable
- [ ] Application is responsive

---

## 🐛 Troubleshooting Guide

### Backend Issues

**MongoDB Connection Error**
```
Error: connect ECONNREFUSED
```
- Check MONGODB_URI is correct
- Check IP whitelist in MongoDB Atlas
- Verify credentials are correct

**JWT Secret Error**
```
Error: Cannot read property 'sign' of undefined
```
- Check JWT_SECRET is set
- Restart services after changing env vars

**CORS Error**
```
Access to XMLHttpRequest blocked by CORS policy
```
- Check CORS configuration in server.js
- Verify frontend URL is allowed
- Check browser console for specific error

### Frontend Issues

**API URL Error**
```
Cannot find module or 404 errors
```
- Check REACT_APP_API_URL is set correctly
- Verify API_BASE_URL in client.js
- Check backend is running

**Build Fails**
```
npm ERR! code ERESOLVE
```
- Update npm: `npm install -g npm@latest`
- Delete node_modules and package-lock.json
- Run `npm install` again

**Port Already in Use**
```
Port 3000 already in use
```
- Kill process: `lsof -ti:3000 | xargs kill -9`
- Or use different port: `PORT=3001 npm start`

### Railway Issues

**Service Won't Start**
- Check logs in Railway dashboard
- Verify environment variables are set
- Check Build Command and Start Command

**Deployment Fails**
- Check GitHub connection
- Verify repository access
- Check for build errors in logs

---

## 📞 Support Resources

- Railway Docs: https://docs.railway.app
- MongoDB Atlas: https://docs.atlas.mongodb.com
- Express.js: https://expressjs.com
- React: https://reactjs.org

