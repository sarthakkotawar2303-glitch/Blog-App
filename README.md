<div align="center">

# ✍️ ScribleSpace

### A Modern Full-Stack Blogging Platform

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Write.+Share.+Connect.;Your+Space+for+Ideas+and+Stories;Create+Blogs.+Discover+Stories.+Engage." alt="Typing SVG" />
</p>

<p>
  A full-stack blogging platform where users can discover articles,
  publish their thoughts, interact with posts, and build their own reading library.
</p>

<p>
  <a href="https://scriblespace-client.onrender.com">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit_ScribleSpace-0EA5E9?style=for-the-badge" alt="Live Demo"/>
  </a>
  <a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
    <img src="https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudinary-Image_Storage-3448C5?style=flat-square&logo=cloudinary&logoColor=white" />
</p>

</div>

---

## 🌐 Live Application

Explore the deployed application:

**[https://scriblespace-client.onrender.com](https://scriblespace-client.onrender.com)**

ScribleSpace provides a simple and interactive environment for creating, discovering, and managing blog posts.

---

## 📖 About the Project

**ScribleSpace** is a full-stack blogging application built to make sharing ideas and reading content easier.

Users can create an account, publish blog posts, explore articles, interact with other writers, and manage their personal reading library.

The application combines a responsive React frontend with a Node.js and Express backend, using MongoDB for data storage and Cloudinary for image management.

The project focuses on practical full-stack development concepts such as REST API development, authentication, database integration, file uploads, and frontend-backend communication.

---

## ✨ Key Features

### 👤 User Authentication
- User registration and login.
- JWT-based authentication.
- Protected API requests.
- Password hashing using bcrypt.

### 📝 Blog Management
- Create and publish blog posts.
- Add titles, excerpts, descriptions, categories, and cover images.
- Edit and delete your own posts.
- View individual blog posts.

### 🔍 Discover Content
- Browse available blog posts.
- Search and filter posts by category.
- Explore content through the blog feed.

### ❤️ User Interaction
- Like and unlike blog posts.
- Bookmark posts for later reading.
- Add comments to blog posts.
- Edit and delete comments.

### 📚 Personal Library
- View your published posts.
- Access saved/bookmarked posts.
- View liked posts.
- Manage your own content.

### 📱 Responsive Interface
- Modern React-based interface.
- Responsive layouts.
- Loading states and notifications.
- Organized navigation and user profile menu.

---

## 🛠️ Technology Stack

<div align="center">

### Frontend

<img src="https://skillicons.dev/icons?i=react,vite,tailwind,js,html,css,axios" alt="Frontend Technologies"/>

### Backend & Database

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb" alt="Backend Technologies"/>

### Tools & Services

<img src="https://skillicons.dev/icons?i=git,github,cloudflare,vscode" alt="Development Tools"/>

</div>

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router |
| Styling | Tailwind CSS |
| HTTP Client | Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Image Upload | Multer, Cloudinary |
| Development Tools | Git, GitHub, VS Code |
| Deployment | Render |

---

## 🏗️ Project Architecture

The application follows a client-server architecture.

```text
Blog-App/
│
├── Backend/
│   ├── server.js
│   └── src/
│       ├── config/
│       │   └── MongoDB and Cloudinary configuration
│       │
│       ├── controllers/
│       │   └── Authentication, posts, and comments
│       │
│       ├── middleware/
│       │   └── Authentication and image upload
│       │
│       ├── model/
│       │   └── Mongoose schemas
│       │
│       ├── routes/
│       │   └── API routes
│       │
│       └── service/
│           └── Token helpers
│
├── Frontend/
│   └── blog-web/
│       └── src/
│           ├── Account/
│           ├── context/
│           ├── header/
│           ├── home/
│           ├── service/
│           └── constants/
│
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run ScribleSpace locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm
- [MongoDB](https://www.mongodb.com/)
- [Cloudinary Account](https://cloudinary.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/sarthakkotawar2303-glitch/Blog-App.git
```

```bash
cd Blog-App
```

### 2. Setup the Backend

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `Backend` directory:

```env
PORT=8000
CLIENT_URL=http://localhost:5173

MONGO_URL=mongodb://127.0.0.1:27017/scriblespace

JWT_SECRET_KEY=your_jwt_secret
REFRESH_SECRET_KEY=your_refresh_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Start the backend server:

```bash
npm run dev
```

The backend API will run at:

```text
http://localhost:8000
```

### 3. Setup the Frontend

Open another terminal and navigate to:

```bash
cd Frontend/blog-web
```

Install dependencies:

```bash
npm install
```

Create a `.env` file if you want to configure a different backend URL:

```env
VITE_API_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

Open the URL displayed by Vite, usually:

```text
http://localhost:5173
```

---

## 🔐 Environment Variables

### Backend Configuration

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `CLIENT_URL` | Frontend application URL |
| `MONGO_URL` | MongoDB connection string |
| `JWT_SECRET_KEY` | Access token secret |
| `REFRESH_SECRET_KEY` | Refresh token secret |
| `CLOUDINARY_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

### Frontend Configuration

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend API base URL |

**Security Note:** Never upload `.env` files, API keys, database credentials, or authentication secrets to GitHub.

---

## 🧭 Main Application Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/login` | Login and signup |
| `/feed` | Browse and search blog posts |
| `/create` | Create a new blog post |
| `/posts/:id` | View a post and interact with it |
| `/edit-post/:id` | Edit an existing post |
| `/myPosts` | Manage your published posts |
| `/savedPosts` | View bookmarked posts |
| `/likedPosts` | View liked posts |

---

## 🔌 API Overview

The backend exposes REST APIs for authentication, blog management, comments, likes, and bookmarks.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/signup` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/posts/allPosts` | Fetch all posts |
| POST | `/posts/create` | Create a blog post |
| GET | `/posts/getPost/:id` | Fetch a single post |
| PUT | `/posts/:id/updatePost` | Update a post |
| DELETE | `/posts/deletePost/:id` | Delete a post |
| PUT | `/posts/:id/like` | Toggle a post like |
| POST / GET / PUT | `/posts/:id/comments` | Manage comments |
| DELETE | `/posts/delete/:id` | Delete a comment |
| PUT | `/auth/bookmark/:id` | Toggle a bookmark |
| GET | `/auth/savedPosts` | Fetch saved posts |
| GET | `/auth/likedPosts` | Fetch liked posts |

Most account and post-management operations require authentication.

---

## 📸 Application Preview

<p align="center">
  <i>Add screenshots of your actual application here.</i>
</p>

<!--
Example:

<p align="center">
  <img src="screenshots/home.png" width="80%" alt="ScribleSpace Home Page"/>
</p>
-->

---

## 💡 What I Learned

Building ScribleSpace helped me gain practical experience in:

- Developing a full-stack application using the MERN stack.
- Designing and integrating REST APIs.
- Implementing JWT-based authentication.
- Managing application data using MongoDB and Mongoose.
- Handling image uploads with Multer and Cloudinary.
- Connecting frontend components with backend services.
- Managing application state and navigation in React.
- Deploying a full-stack application.

---

## 🚀 Future Improvements

Some ideas for future development:

- Rich text editor for blog creation.
- User profiles and author pages.
- Follow and follower functionality.
- Advanced search and sorting.
- Reading time estimation.
- Improved content recommendations.
- Notifications for user interactions.

---

## 🤝 Contributing

Contributions and suggestions are welcome!

1. Fork the repository.
2. Create a new branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request.

---

## 👨‍💻 Author

**Sarthak Kotawar**

Computer Science Engineering Student | Full Stack Developer

<p>
  <a href="https://github.com/sarthakkotawar2303-glitch">
    <img src="https://img.shields.io/badge/GitHub-Visit_Profile-181717?style=for-the-badge&logo=github" alt="GitHub Profile"/>
  </a>
</p>

---

<div align="center">

### ⭐ If you like ScribleSpace, consider giving this repository a star!

**Share your ideas. Discover stories. Keep writing. ✍️**

</div>
