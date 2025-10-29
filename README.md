# MERN Full Stack Internship Task — Job Dashboard Web Application

A full-stack web application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) for posting and managing job listings.

## Features

- ✅ User Authentication with JWT
- ✅ Dashboard with Sidebar Navigation
- ✅ Job Posting with CRUD operations (Create, Read, Update, Delete)
- ✅ User Profile Display
- ✅ Customer Analysis with Interactive Charts (Recharts)
- ✅ Responsive UI with Tailwind CSS
- ✅ Protected Routes

## Project Structure

```
Cargofirst_Task/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Job.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── jobs.js
│   │   └── profile.js
│   ├── middleware/
│   │   └── auth.js
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── JobPosted.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── CustomerAnalysis.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn

## Installation & Setup

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/jobdashboard
JWT_SECRET=your_super_secret_jwt_key_change_in_production_minimum_32_chars
NODE_ENV=development
```

Start MongoDB service (if using local MongoDB):

**Windows:**
```bash
# Start MongoDB service
net start MongoDB
```

**Linux/Mac:**
```bash
# Start MongoDB service
sudo systemctl start mongod
# Or
mongod
```

Start the backend server:

```bash
npm start
# Or for development with nodemon
npm run dev
```

The backend will run on `http://localhost:5000`

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will run on `http://localhost:3000` (or the port Vite assigns)

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Jobs
- `GET /api/jobs` - Get all jobs (protected)
- `GET /api/jobs/:id` - Get single job (protected)
- `POST /api/jobs` - Create new job (protected)
- `PUT /api/jobs/:id` - Update job (protected)
- `DELETE /api/jobs/:id` - Delete job (protected)

### Profile
- `GET /api/profile` - Get user profile (protected)

All protected routes require a JWT token in the Authorization header:
```
Authorization: Bearer <token>
```

## Usage

1. **Register/Login**: Start by registering a new account or logging in with existing credentials
2. **Dashboard**: After login, you'll be redirected to the dashboard
3. **Post Jobs**: Click "Post New Job" to create a new job listing
4. **Manage Jobs**: View, edit, or delete your posted jobs
5. **View Profile**: Check your profile information
6. **Analytics**: View customer analysis and job statistics with interactive charts

## Technologies Used

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing
- CORS for cross-origin requests

### Frontend
- React.js
- React Router DOM for navigation
- Axios for API requests
- Recharts for data visualization
- Tailwind CSS for styling
- Vite as build tool

## Demo User (Example)

You can create a new user through the registration form, or use these example credentials after registration:

- **Email**: demo@example.com
- **Password**: demo123

## Notes

- Make sure MongoDB is running before starting the backend
- The JWT_SECRET in `.env` should be changed in production
- Customer Analysis uses dummy data for demonstration
- All dates use ISO format for consistency

## Troubleshooting

1. **MongoDB Connection Error**: Ensure MongoDB is running and the connection string in `.env` is correct
2. **CORS Errors**: The backend has CORS enabled, but ensure both servers are running
3. **Token Expired**: Log out and log in again to get a new token
4. **Port Already in Use**: Change the PORT in `.env` or kill the process using the port

## License

This project is created as part of an internship task.


