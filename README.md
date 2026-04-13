# todo-app
Full Stack Todo Application using React, Node.js, MongoDB, Firebase

■ Todo Application (Full Stack)
A full-stack Todo Application that allows users to manage their daily tasks efficiently. Users can sign in using Email/Password or Google Authentication, create tasks, update them, mark them as completed, and delete them.
The project uses a React frontend, Node.js + Express backend, MongoDB Atlas database, and Firebase Authentication for secure login.
Features
Authentication:
-	Email and password login- Google sign-in using Firebase
User-specific tasks:
-	Each user sees only their own tasks- Tasks are linked to the user’s Firebase UID
Task Management:
-	Add new tasks
-	Edit existing tasks
-	Delete tasks
-	Mark tasks as completed
-	Filter tasks
Modern UI:
-	Glassmorphism design
-	Animated gradient background
-	Responsive layout
Tech Stack Frontend:
-	React.js
-	Axios
-	Firebase Authentication
-	Custom CSS
Backend:
-	Node.js
-	Express.js
-	MongoDB Atlas
-	Mongoose
-	JWT Authentication
Database: - MongoDB Atlas
Authentication:
-	Firebase Google Authentication
Requirements
-	Node.js (v16 or later)
-	npm or yarn
-	MongoDB Atlas Account
-	Firebase Project
-	Git (optional)
Installation Clone the repository:
git clone https://github.com/yourusername/todo-app.git
Go to project folder: cd todo-app Backend Setup cd backend npm install
Create .env file:
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
Run backend server: node server.js
Backend runs on: http://localhost:5000
Frontend Setup cd frontend npm install npm start
Frontend runs on: http://localhost:3000
Firebase Setup
Go to https://console.firebase.google.com
Create a new project
Enable Google Authentication
Add Firebase config to src/firebase.js
Running the Application Start backend: cd backend node server.js
Start frontend: cd frontend npm start
Open browser: http://localhost:3000
API Endpoints
Authentication:
POST /api/auth/register
POST /api/auth/login
Tasks:
POST /api/tasks/create
GET /api/tasks/:userId
PUT /api/tasks/:id
DELETE /api/tasks/:id
Security
-	Passwords are hashed using bcrypt
-	Authentication handled using JWT tokens
-	Google login secured via Firebase Authentication
Future Improvements
-	Dark mode
-	Drag and drop tasks
-	Task categories
-	Due date reminders
-	Notifications
-	Mobile responsive UI
Author
Developed by Rahul
License
MIT License

