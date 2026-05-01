# Team Task Manager

A full-stack web application for team task management with role-based access control.

## Features

✅ **Authentication**: Signup/Login with JWT tokens
✅ **Project Management**: Create and manage projects with team members
✅ **Task Tracking**: Create, assign, and track task progress
✅ **Dashboard**: Overview of tasks, status, and overdue items
✅ **Role-Based Access Control**: Admin and Member roles
✅ **Real-time Status Updates**: Track task completion and progress

## Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for data storage
- **JWT** for authentication
- **Bcrypt** for password hashing

### Frontend
- **React 18** for UI
- **React Router** for navigation
- **Axios** for API calls
- **Zustand** for state management

## Project Structure

```
team-task-manager/
├── backend/
│   ├── models/         # MongoDB schemas
│   ├── routes/         # API routes
│   ├── controllers/    # Route handlers
│   ├── middleware/     # Auth & error handling
│   ├── server.js       # Express server
│   └── package.json
├── frontend/
│   ├── public/         # Static files
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── pages/      # Page components
│   │   ├── store/      # Zustand store
│   │   ├── api/        # API client
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js (v16+)
- MongoDB (local or MongoDB Atlas)
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/team-task-manager.git
cd team-task-manager
```

2. **Setup Backend**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB URI and JWT_SECRET
npm start
```

3. **Setup Frontend**
```bash
cd frontend
npm install
npm start
```

## API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Projects Endpoints
- `GET /api/projects` - Get all projects for user
- `POST /api/projects` - Create new project
- `GET /api/projects/:id` - Get project details
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project
- `POST /api/projects/:id/members` - Add member to project
- `DELETE /api/projects/:id/members/:userId` - Remove member from project

### Tasks Endpoints
- `GET /api/tasks` - Get all tasks (with filters)
- `POST /api/tasks` - Create new task
- `GET /api/tasks/:id` - Get task details
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task
- `GET /api/tasks/dashboard/stats` - Get dashboard statistics

## Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb://localhost:27017/team-task-manager
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## Deployment

### Deploy to Railway

1. **Push to GitHub**
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

2. **Create Railway Project**
   - Go to https://railway.app
   - Create new project
   - Connect GitHub repository

3. **Configure Services**
   - Add MongoDB service
   - Deploy backend with environment variables
   - Deploy frontend with build configuration

4. **Set Environment Variables in Railway**
   - Backend: `MONGODB_URI`, `JWT_SECRET`, `NODE_ENV=production`
   - Frontend: `REACT_APP_API_URL=<backend-url>`

## Usage

1. **Create Account**
   - Sign up with email and password

2. **Create Project**
   - Navigate to Projects
   - Click "New Project"
   - Add team members

3. **Manage Tasks**
   - Create tasks within projects
   - Assign to team members
   - Track progress with status updates
   - Filter by status and priority

4. **Monitor Dashboard**
   - View task statistics
   - Track overdue items
   - Monitor in-progress tasks

## User Roles

- **Admin**: Can create projects, manage members, create and assign tasks
- **Member**: Can view assigned tasks, update status, comment on tasks

## Security Features

- ✅ Password hashing with bcrypt
- ✅ JWT-based authentication
- ✅ Role-based access control
- ✅ Protected API routes
- ✅ Input validation

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

For issues and questions, please open an issue on GitHub.

---

**Live Demo**: [Deploy URL from Railway]
**GitHub Repository**: https://github.com/yourusername/team-task-manager
