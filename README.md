# Task Management Application

A modern, server-side rendered task management application built with Next.js, featuring user authentication, real-time task management, and optimized performance.

## 📋 Table of Contents

- [Features](#features)
- [Technical Requirements](#technical-requirements)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Performance Optimization](#performance-optimization)

## ✨ Features

### 1. Task Management

- **Create Task**: Add new tasks with title, description, and optional due date
- **View Tasks**: SSR-rendered task list for fast initial page load
- **Update Task**: Edit task details including title, description, status, and due date
- **Delete Task**: Remove tasks from your list with confirmation
- **Status Toggle**: Mark tasks as complete or incomplete with a single click
- **Filter & Sort**:
  - Filter by status (All, Completed, Pending)
  - Sort by creation date or due date

### 2. User Management (Authentication & Authorization)

- **Authentication**:
  - Email/password registration and login
  - OAuth integration support
  - Secure login/logout functionality
- **Session Management**:
  - Server-side session storage for SSR compatibility
  - Token-based (JWT) or cookie-based authentication
- **Role-Based Access** (Optional):
  - **Admin**: Manage all users and tasks
  - **Regular User**: Manage personal tasks only

### 3. Server-Side Rendering (SSR)

- **Initial Page Load**: All main pages (Dashboard, Task List, Task Details) are server-rendered for SEO and faster load times
- **Data Fetching on Server**: Fetch user tasks before sending HTML to the browser with secure API requests on the server
- **Client Hydration**: Seamless transition to interactive React/Angular components once HTML is delivered
- **SEO Optimization**: Fully crawlable pages with proper meta tags and titles per page

## 🛠 Technical Requirements

### Backend API

The application uses a RESTful or GraphQL API with the following endpoints:

#### Task Endpoints
- `POST /api/tasks` - Create a new task
- `GET /api/tasks` - Retrieve all tasks for the authenticated user
- `PUT /api/tasks/:id` - Update a specific task
- `DELETE /api/tasks/:id` - Delete a specific task

#### Authentication Endpoints
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Authenticate a user

#### Validation & Error Handling
- Ensure consistent response structure across all endpoints
- Proper error messages and status codes

### Database Schema

#### Tasks Table
```
- id (primary key)
- user_id (foreign key)
- title (string)
- description (text)
- status (enum: pending, completed)
- due_date (datetime, nullable)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Users Table
```
- id (primary key)
- name (string)
- email (string, unique)
- password_hash (string)
- role (enum: admin, user)
- created_at (timestamp)
- updated_at (timestamp)
```

## 🎨 UI/UX Requirements

- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Dashboard View**: Comprehensive overview of tasks and their status
- **Task Details Page**: Detailed SSR-supported view for individual tasks
- **Form Validations**: Real-time inline validation for title, description, and other fields
- **Loading & Error States**: Graceful loading indicators and error handling for both SSR and client-side operations

## 🏗 Architecture

### Server-Side Rendering Flow

1. **Request**: User requests a page
2. **Server Processing**: Next.js server fetches required data
3. **HTML Generation**: Server renders complete HTML with data
4. **Response**: Server sends fully rendered HTML to client
5. **Hydration**: React/Angular takes over for interactivity

### Security Features

- Password hashing with bcrypt
- JWT token validation
- CSRF protection
- Input sanitization and validation
- Secure HTTP-only cookies

## 🚀 Getting Started

### Prerequisites

```bash
- Node.js 18.x or higher
- npm or yarn
- Database (PostgreSQL/MySQL/MongoDB)
```

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd taskmanaget

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

### Environment Variables

```env
DATABASE_URL=your_database_url
JWT_SECRET=your_jwt_secret
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:3000
```

## 📡 API Documentation

### Request/Response Format

All API responses follow a consistent structure:

```json
{
  "success": true,
  "data": {},
  "error": null,
  "message": "Success message"
}
```

### Error Handling

Errors are returned with appropriate HTTP status codes:
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error

## ⚡ Performance & Caching

### Server-Side Caching
- Cache rendered pages or task lists for logged-in users
- Smart cache invalidation on data updates

### Client-Side Caching
- Use SWR or React Query for efficient data fetching and cache management
- Optimistic UI updates for better UX
- Request deduplication and automatic retries

### Static Generation (Optional)
- Static pages for About, Help, and other non-dynamic content
- Incremental Static Regeneration (ISR) for semi-dynamic pages

## 🧪 Testing

```bash
# Run unit tests
npm run test

# Run integration tests
npm run test:integration

# Run end-to-end tests
npm run test:e2e
```

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines before submitting a pull request.

## 📞 Support

For issues and questions, please open an issue on the GitHub repository.