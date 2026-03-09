# Real-Time Chat Application

A full-stack real-time chat application built with React, Node.js, Express, MongoDB, and Socket.io featuring JWT authentication, one-to-one chat, and group chat capabilities.

## 🎨 Theme

Dark theme with green accents matching the provided design aesthetic - professional, modern, and easy on the eyes.

## ✨ Features

### Authentication
- **User Registration** - Create account with name, email, and password
- **User Login** - Secure login with JWT tokens
- **Protected Routes** - Chat page accessible only to authenticated users
- **Password Security** - Bcrypt hashing for all passwords

### Chat Features
- **One-to-One Chat** - Private messaging between users
- **Group Chat** - Create groups with multiple participants
- **Real-time Messaging** - Instant message delivery via Socket.io
- **Message History** - All messages stored in MongoDB
- **Emoji Support** - Built-in emoji picker
- **Notifications** - Unread message badges
- **User Search** - Find users quickly

### UI Features
- **Modern Dark Theme** - Green gradient accents on dark background
- **Responsive Design** - Works on desktop and mobile
- **Auto-scroll** - Automatically scrolls to latest messages
- **Typing Indicators** - See when users are typing (ready to implement)
- **Online Status** - User presence indicators

## 🛠️ Tech Stack

### Frontend
- React 18
- React Router DOM v6
- Socket.io Client
- Axios
- Context API for state management

### Backend
- Node.js
- Express
- MongoDB with Mongoose
- Socket.io
- JWT (jsonwebtoken)
- Bcrypt

## 📁 Project Structure

```
chat-app/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Chat.js
│   │   └── Message.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── chatRoutes.js
│   │   └── messageRoutes.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── chatwindow.jsx
    │   │   ├── creategroupmodel.jsx
    │   │   ├── emojipicker.jsx
    │   │   ├── message.jsx
    │   │   ├── messageinput.jsx
    │   │   ├── newchatmodel.jsx
    │   │   ├── notification.jsx
    │   │   ├── protectedroute.jsx
    │   │   └── sidebar.jsx
    │   ├── context/
    │   │   ├── authcontext.jsx
    │   │   ├── chatcontext.jsx
    │   │   └── socketcontext.jsx
    │   ├── pages/
    │   │   ├── chat.jsx
    │   │   ├── login.jsx
    │   │   └── register.jsx
    │   ├── App.js
    │   ├── App.css
    │   ├── index.js
    │   └── index.css
    └── package.json
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Step 1: Clone or Extract the Project
```bash
cd chat-app
```

### Step 2: Set Up Backend

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
```

Edit the `.env` file:
```env
MONGO_URI=mongodb://localhost:27017/chatapp
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
PORT=5000
```

**For MongoDB Atlas:**
```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/chatapp?retryWrites=true&w=majority
```

### Step 3: Set Up Frontend

```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install
```

## 🎬 Running the Application

### Start MongoDB (if using local)
```bash
# On macOS with Homebrew
brew services start mongodb-community

# On Linux
sudo systemctl start mongod

# On Windows
net start MongoDB
```

### Start Backend Server
```bash
# From backend directory
cd backend
npm run dev
# or
npm start
```

Backend will run on `http://localhost:5000`

### Start Frontend
```bash
# From frontend directory (in a new terminal)
cd frontend
npm start
```

Frontend will run on `http://localhost:3000`

## 📖 Usage Guide

### 1. Register a New Account
- Navigate to `http://localhost:3000`
- Click "Sign up" link
- Enter your name, email, and password (min 6 characters)
- Click "Sign Up"

### 2. Login
- Enter your email and password
- Click "Sign In"

### 3. Start a New Chat
- Click "➕ New Chat" button
- Search for a user
- Click on the user to start chatting

### 4. Create a Group
- Click "👥 New Group" button
- Enter group name
- Select 2 or more participants
- Click "Create Group"

### 5. Send Messages
- Select a chat from the sidebar
- Type your message in the input field
- Click the send button or press Enter
- Use emoji picker by clicking 😊 button

## 🔐 Security Features

- **Password Hashing** - All passwords hashed with bcrypt (10 salt rounds)
- **JWT Authentication** - Secure token-based authentication
- **Protected Routes** - Middleware verification on all protected endpoints
- **Input Validation** - Server-side validation for all inputs
- **CORS** - Configured for frontend-backend communication

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)
- `GET /api/auth/users` - Get all users (protected)

### Chats
- `POST /api/chats/create` - Create one-on-one chat (protected)
- `POST /api/chats/group/create` - Create group chat (protected)
- `GET /api/chats` - Get all user chats (protected)
- `GET /api/chats/:chatId` - Get specific chat (protected)

### Messages
- `POST /api/messages/send` - Send message (protected)
- `GET /api/messages/:chatId` - Get chat messages (protected)
- `PUT /api/messages/read/:chatId` - Mark messages as read (protected)

## 🔌 Socket Events

### Client → Server
- `join` - User joins their room
- `sendMessage` - Send real-time message
- `typing` - User is typing
- `stopTyping` - User stopped typing

### Server → Client
- `receiveMessage` - Receive new message
- `messageSent` - Confirmation of sent message
- `userTyping` - Another user is typing
- `userStoppedTyping` - User stopped typing

## 🎨 Color Scheme

- **Background**: `#0a0a0a` (Dark black)
- **Cards**: `#1a1a1a` (Dark gray)
- **Borders**: `#2a2a2a` (Medium gray)
- **Primary**: `#4ade80` → `#3ec970` (Green gradient)
- **Text**: `#e5e5e5` (Light gray)
- **Secondary Text**: `#a0a0a0` (Medium gray)

## 🐛 Troubleshooting

### MongoDB Connection Error
```bash
# Check if MongoDB is running
# For local MongoDB:
mongod --dbpath /path/to/data

# Or check MongoDB Atlas connection string
```

### CORS Error
- Ensure backend URL in frontend matches: `http://localhost:5000`
- Check CORS configuration in `server.js`

### Socket.io Not Connecting
- Verify backend is running on port 5000
- Check browser console for connection errors
- Ensure WebSocket is not blocked by firewall

### Port Already in Use
```bash
# Kill process on port 5000 (backend)
lsof -ti:5000 | xargs kill -9

# Kill process on port 3000 (frontend)
lsof -ti:3000 | xargs kill -9
```

## 📝 Environment Variables

### Backend (.env)
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key_min_32_characters
PORT=5000
```

### Frontend
No environment variables needed (API URL is hardcoded for development)

For production, create `.env` in frontend:
```env
REACT_APP_API_URL=https://your-backend-url.com
REACT_APP_SOCKET_URL=https://your-backend-url.com
```

## 🚀 Deployment

### Backend (Heroku/Railway/Render)
1. Set environment variables in platform
2. Ensure MongoDB Atlas is configured
3. Deploy from Git repository

### Frontend (Vercel/Netlify)
1. Build the frontend: `npm run build`
2. Deploy the `build` folder
3. Set environment variables for API URLs

## 🔄 Future Enhancements

- [ ] File/Image sharing
- [ ] Voice messages
- [ ] Video calls
- [ ] Read receipts
- [ ] Message reactions
- [ ] User profiles with avatars
- [ ] Dark/Light theme toggle
- [ ] Message search
- [ ] Chat export
- [ ] Push notifications

**Happy Chatting! 💬**
