# API Documentation

## Base URL
- **Local Development**: `http://localhost:5000/api`
- **Production**: `https://your-railway-domain.up.railway.app/api`

## Authentication

All protected endpoints require a Bearer token in the Authorization header:
```
Authorization: Bearer <JWT_TOKEN>
```

---

## Authentication Endpoints

### Register User
**POST** `/auth/register`

Register a new user account.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "token": "eyJhbGc...",
  "user": {
    "id": "507f...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "member"
  }
}
```

### Login User
**POST** `/auth/login`

Authenticate user with email and password.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "token": "eyJhbGc...",
  "user": {
    "id": "507f...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "member"
  }
}
```

### Get Current User
**GET** `/auth/me`

Get authenticated user information.

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "507f...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "member"
  }
}
```

---

## Projects Endpoints

### Get All Projects
**GET** `/projects`

Retrieve all projects where user is owner or member.

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "_id": "507f...",
      "name": "Website Redesign",
      "description": "Redesign company website",
      "owner": {
        "_id": "507f...",
        "name": "John Doe",
        "email": "john@example.com"
      },
      "members": [
        {
          "user": { "_id": "507f...", "name": "Jane Doe" },
          "role": "admin",
          "joinedAt": "2024-01-01T00:00:00Z"
        }
      ],
      "status": "active",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### Create Project
**POST** `/projects`

Create a new project.

**Headers:** Authorization required

**Request Body:**
```json
{
  "name": "Mobile App",
  "description": "Develop iOS app",
  "dueDate": "2024-12-31"
}
```

**Response:** (201 Created)
```json
{
  "success": true,
  "data": {
    "_id": "507f...",
    "name": "Mobile App",
    "description": "Develop iOS app",
    "owner": { "_id": "507f..." },
    "members": [{ "user": "507f...", "role": "admin" }],
    "status": "active",
    "dueDate": "2024-12-31",
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

### Get Project
**GET** `/projects/:id`

Get project details.

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "data": { /* project object */ }
}
```

### Update Project
**PUT** `/projects/:id`

Update project (owner only).

**Headers:** Authorization required

**Request Body:**
```json
{
  "name": "Updated Name",
  "description": "Updated description",
  "status": "completed"
}
```

**Response:**
```json
{
  "success": true,
  "data": { /* updated project */ }
}
```

### Delete Project
**DELETE** `/projects/:id`

Delete project and all associated tasks (owner only).

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "message": "Project deleted"
}
```

### Add Project Member
**POST** `/projects/:id/members`

Add user to project (owner only).

**Headers:** Authorization required

**Request Body:**
```json
{
  "userId": "507f...",
  "role": "member"
}
```

**Response:**
```json
{
  "success": true,
  "data": { /* updated project with members */ }
}
```

### Remove Project Member
**DELETE** `/projects/:id/members/:userId`

Remove user from project (owner only).

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "data": { /* updated project */ }
}
```

---

## Tasks Endpoints

### Get All Tasks
**GET** `/tasks?projectId=xxx&status=xxx&assignedTo=xxx`

Get tasks with optional filters.

**Headers:** Authorization required

**Query Parameters:**
- `projectId` (optional) - Filter by project ID
- `status` (optional) - Filter by status (todo, in-progress, review, completed)
- `assignedTo` (optional) - Filter by assigned user ID

**Response:**
```json
{
  "success": true,
  "count": 5,
  "data": [
    {
      "_id": "507f...",
      "title": "Fix Login Button",
      "description": "Button not responding on mobile",
      "project": { "_id": "507f...", "name": "Website Redesign" },
      "assignedTo": { "_id": "507f...", "name": "Jane Doe" },
      "status": "in-progress",
      "priority": "high",
      "dueDate": "2024-01-15",
      "createdBy": { "_id": "507f...", "name": "John Doe" },
      "completedAt": null,
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### Create Task
**POST** `/tasks`

Create new task in a project.

**Headers:** Authorization required

**Request Body:**
```json
{
  "title": "Database optimization",
  "description": "Optimize queries for performance",
  "project": "507f...",
  "assignedTo": "507f...",
  "priority": "high",
  "dueDate": "2024-01-31"
}
```

**Response:** (201 Created)
```json
{
  "success": true,
  "data": { /* new task */ }
}
```

### Get Task
**GET** `/tasks/:id`

Get task details.

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "data": { /* task object */ }
}
```

### Update Task
**PUT** `/tasks/:id`

Update task status, priority, or assignment.

**Headers:** Authorization required

**Request Body:**
```json
{
  "status": "completed",
  "priority": "medium",
  "assignedTo": "507f..."
}
```

**Response:**
```json
{
  "success": true,
  "data": { /* updated task */ }
}
```

### Delete Task
**DELETE** `/tasks/:id`

Delete task (creator or project owner only).

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "message": "Task deleted"
}
```

### Get Dashboard Statistics
**GET** `/tasks/dashboard/stats`

Get user's task statistics.

**Headers:** Authorization required

**Response:**
```json
{
  "success": true,
  "data": {
    "totalTasks": 10,
    "completedTasks": 3,
    "tasksInProgress": 4,
    "overdueTasks": 2
  }
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "message": "Please provide all required fields"
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```

### 403 Forbidden
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```

### 404 Not Found
```json
{
  "success": false,
  "message": "Resource not found"
}
```

### 500 Server Error
```json
{
  "success": false,
  "message": "Server Error"
}
```

---

## Task Status Values
- `todo` - Not started
- `in-progress` - Currently being worked on
- `review` - Under review
- `completed` - Finished

## Task Priority Values
- `low` - Low priority
- `medium` - Medium priority (default)
- `high` - High priority

## User Role Values
- `admin` - Administrator (can manage projects/members)
- `member` - Team member (can view/update assigned tasks)

---

## Example Workflows

### Register and Create Project
1. POST `/auth/register` - Get JWT token
2. POST `/projects` - Create new project
3. GET `/projects` - View all projects

### Create and Assign Task
1. POST `/tasks` - Create task
2. PUT `/tasks/:id` - Assign to team member
3. PUT `/tasks/:id` - Update status to in-progress
4. PUT `/tasks/:id` - Mark as completed

### View Dashboard
1. GET `/tasks/dashboard/stats` - Get statistics
2. GET `/tasks?assignedTo=userId` - Get assigned tasks
3. GET `/tasks?status=in-progress` - Get in-progress tasks

---

## Rate Limiting

No rate limiting implemented in this version. Consider adding in production.

## CORS

CORS is enabled for all origins in development. In production, update to specific domain.

## Authentication Token

JWT tokens expire after 7 days (configurable via `JWT_EXPIRE` environment variable).
