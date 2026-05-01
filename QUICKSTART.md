# Quick Start Guide

## Local Development Setup

### Prerequisites
- Node.js 16+ installed
- MongoDB running locally (or MongoDB Atlas)
- Git

### Step 1: Install Dependencies

**Backend:**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env file with your MongoDB URI
```

**Frontend:**
```bash
cd frontend
npm install
```

### Step 2: Configure Environment

**Backend .env:**
```
MONGODB_URI=mongodb://localhost:27017/team-task-manager
JWT_SECRET=your_secret_key_here_change_in_production
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

**Frontend .env (optional):**
```
REACT_APP_API_URL=http://localhost:5000/api
```

### Step 3: Start Development Servers

**Terminal 1 - Backend:**
```bash
cd backend
npm start
# Backend runs on http://localhost:5000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm start
# Frontend runs on http://localhost:3000
```

### Step 4: Test the Application

1. Open browser to http://localhost:3000
2. Click "Sign up"
3. Create an account with email and password
4. After login, you'll see the dashboard
5. Navigate to Projects and Tasks

## Available Scripts

### Backend
- `npm start` - Start server
- `npm run dev` - Start with nodemon (auto-reload)

### Frontend
- `npm start` - Start development server
- `npm run build` - Build for production
- `npm run dev` - Same as start

### Root
- `npm run dev` - Start both backend and frontend (requires concurrently installed)

## Features to Test

### Authentication
- [ ] Register new account
- [ ] Login with credentials
- [ ] Logout
- [ ] View profile

### Projects
- [ ] Create new project
- [ ] View all projects
- [ ] Update project
- [ ] Delete project
- [ ] Add members to project

### Tasks
- [ ] Create new task
- [ ] View all tasks
- [ ] Filter tasks by status
- [ ] Update task status
- [ ] Delete task

### Dashboard
- [ ] View task statistics
- [ ] See total tasks count
- [ ] See completed tasks
- [ ] See overdue tasks

## MongoDB Local Setup

### Using MongoDB Community
1. Download from https://www.mongodb.com/try/download/community
2. Install and start the service
3. Default connection: `mongodb://localhost:27017`

### Using MongoDB Atlas (Cloud)
1. Go to https://www.mongodb.com/cloud/atlas
2. Create free account and cluster
3. Get connection string
4. Update `MONGODB_URI` in `.env`

## Troubleshooting

### Port Already in Use
```bash
# Find process using port 5000
lsof -i :5000
kill -9 <PID>
```

### CORS Error in Frontend
- Check backend CORS is enabled in `server.js`
- Verify `REACT_APP_API_URL` in frontend

### MongoDB Connection Error
- Check MongoDB is running
- Verify connection string in `.env`
- Check firewall settings

### Cannot Find Module
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## Project Structure Quick Reference

```
team-task-manager/
├── backend/
│   ├── models/          # Database schemas (User, Project, Task, Team)
│   ├── routes/          # API endpoints (auth, projects, tasks)
│   ├── controllers/     # Business logic
│   ├── middleware/      # Authentication & error handling
│   └── server.js        # Express app
├── frontend/
│   ├── src/
│   │   ├── components/  # Reusable components (Layout)
│   │   ├── pages/       # Page components (Login, Dashboard, Projects, Tasks)
│   │   ├── store/       # Zustand state (authStore)
│   │   ├── api/         # API client (axios)
│   │   ├── App.js       # Main app routing
│   │   └── index.js     # React entry point
│   └── public/          # Static files
└── README.md            # Full documentation
```

## API Quick Reference

### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
```

### Projects
```
GET    /api/projects
POST   /api/projects
GET    /api/projects/:id
PUT    /api/projects/:id
DELETE /api/projects/:id
POST   /api/projects/:id/members
DELETE /api/projects/:id/members/:userId
```

### Tasks
```
GET    /api/tasks
POST   /api/tasks
GET    /api/tasks/:id
PUT    /api/tasks/:id
DELETE /api/tasks/:id
GET    /api/tasks/dashboard/stats
```

## Next Steps

1. Deploy to Railway (see DEPLOYMENT.md)
2. Setup GitHub repository
3. Configure CI/CD (optional)
4. Add more features (notifications, comments, etc.)

## Need Help?

- Check backend logs: `npm start` output
- Check frontend console: Open DevTools (F12)
- Review API responses in Network tab
- Check MongoDB connection string format
