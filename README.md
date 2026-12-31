
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=230&color=0:2563EB,50:8B5CF6,100:06B6D4&text=ScribleSpace&fontColor=FFFFFF&fontSize=58&fontAlignY=50&animation=fadeIn" width="100%" alt="ScribleSpace Banner"/>

### A Modern Full-Stack Blogging Platform

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1000&color=06B6D4&center=true&vCenter=true&width=650&lines=Write.+Share.+Connect.;Your+Space+for+Ideas+and+Stories;Create.+Discover.+Engage." alt="Typing SVG"/>

<br/>

<a href="https://scriblespace-client.onrender.com">
  <img src="https://img.shields.io/badge/LIVE_DEMO-Visit_ScribleSpace-2563EB?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo"/>
</a>
<a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
  <img src="https://img.shields.io/badge/GITHUB-View_Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</a>
<img src="https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License"/>

<br/><br/>

**ScribleSpace** is a full-stack blogging platform where users can create, publish, explore, and interact with blog posts. It provides a simple and engaging space for sharing ideas, expressing thoughts, and connecting through content.

</div>

---

## About The Project

ScribleSpace is designed to make blogging simple and accessible. Users can create their own posts, discover content from others, interact through likes and comments, and save posts they want to revisit.

The application combines a responsive React frontend with a Node.js and Express backend, using MongoDB for data storage and JWT-based authentication.

## Key Features

<table>
<tr>
<td width="50%">

### User Authentication
- User registration and login
- Secure password hashing
- JWT-based authentication
- Protected application routes

</td>
<td width="50%">

### Blog Management
- Create and publish blog posts
- Edit existing posts
- Delete your own posts
- View individual blog posts

</td>
</tr>
<tr>
<td width="50%">

### User Interaction
- Like and unlike posts
- Comment on blog posts
- Save and bookmark posts
- Explore published content

</td>
<td width="50%">

### User Experience
- Responsive user interface
- Smooth navigation
- Organized content sections
- Image upload and cloud storage

</td>
</tr>
</table>

## Technology Stack

The project uses the MERN stack along with supporting libraries and services.

### Frontend

<div align="center">

<img src="https://skillicons.dev/icons?i=react,vite,js,html,css,tailwind&theme=light" alt="Frontend Technologies"/>

</div>

| Technology | Purpose |
|---|---|
| React 19 | Building the user interface |
| Vite | Frontend development and build tool |
| JavaScript | Application functionality |
| Tailwind CSS | Styling and responsive layouts |
| React Router | Client-side navigation |
| Axios | API communication |

### Backend

<div align="center">

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb&theme=light" alt="Backend Technologies"/>

</div>

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication and authorization |
| Bcrypt | Password hashing |
| Multer | File upload handling |
| Cloudinary | Cloud-based image storage |

### Development Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman&theme=light" alt="Development Tools"/>

</div>

- Git and GitHub for version control
- Visual Studio Code for development
- Postman for API testing
- Render for deployment

---

## Project Architecture

ScribleSpace follows a client-server architecture.

```text
ScribleSpace
│
├── Frontend
│   └── blog-web
│       └── src
│           ├── Account
│           ├── context
│           ├── header
│           ├── home
│           ├── service
│           └── constants
│
├── Backend
│   ├── server.js
│   └── src
│       ├── config
│       ├── controllers
│       ├── middleware
│       ├── model
│       ├── routes
│       └── service
│
└── README.md
```

### How It Works

1. Users interact with the React frontend.
2. The frontend communicates with backend APIs using Axios.
3. Express.js handles incoming API requests.
4. Authentication middleware verifies protected requests.
5. Mongoose interacts with MongoDB to manage application data.
6. Cloudinary handles cloud-based image storage.

---

## Getting Started

Follow these instructions to run ScribleSpace locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/sarthakkotawar2303-glitch/Blog-App.git
```

Navigate to the project directory:

```bash
cd Blog-App
```

### 2. Setup Backend

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `Backend` directory.

Add the following environment variables:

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

Start the backend server using the development script:

```bash
npm run dev
```

### 3. Setup Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd Frontend/blog-web
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

### 4. Open The Application

Visit the local development URL:

```text
http://localhost:5173
```

The frontend and backend should now be running locally.

---

## Application Routes

| Route | Description |
|---|---|
| `/` | Home page |
| `/login` | User login |
| `/feed` | Explore blog posts |
| `/create` | Create a new post |
| `/posts/:id` | View a specific post |
| `/edit-post/:id` | Edit a post |
| `/myPosts` | View your posts |
| `/savedPosts` | View saved posts |
| `/likedPosts` | View liked posts |

## API Overview

The backend provides REST APIs for authentication, blog management, comments, likes, and bookmarks.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/posts/allPosts` | Get all posts |
| POST | `/posts/create` | Create a post |
| GET | `/posts/getPost/:id` | Get a specific post |
| PUT | `/posts/:id/updatePost` | Update a post |
| DELETE | `/posts/deletePost/:id` | Delete a post |
| PUT | `/posts/:id/like` | Like or unlike a post |
| POST | `/posts/:id/comments` | Add a comment |
| GET | `/posts/:id/comments` | Get post comments |
| PUT | `/auth/bookmark/:id` | Save or remove a bookmark |
| GET | `/auth/savedPosts` | Get saved posts |
| GET | `/auth/likedPosts` | Get liked posts |

---

## Security Implementation

Security is an important part of ScribleSpace.

- **JWT Authentication:** Used to authenticate users and protect private routes.
- **Password Hashing:** Bcrypt helps securely store passwords.
- **Protected Routes:** Restricts access to authorized users.
- **Environment Variables:** Keeps sensitive configuration values outside the source code.
- **Backend Validation:** Helps manage and validate incoming requests.

---

## Deployment

ScribleSpace is deployed using Render.

<div align="center">

<a href="https://scriblespace-client.onrender.com">
  <img src="https://img.shields.io/badge/Frontend-View_Live-8B5CF6?style=for-the-badge&logo=render&logoColor=white" alt="Live Frontend"/>
</a>

<a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
  <img src="https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source Code"/>
</a>

</div>

**Live Application:**  
https://scriblespace-client.onrender.com

---

## Future Improvements

Some features that can be considered for future development:

- User profile customization
- Search and filter functionality
- Categories and tags for blog posts
- Rich text editor for writing blogs
- Notifications for user interactions
- Improved content discovery
- Pagination and performance optimization

---

## What I Learned

Working on ScribleSpace helped me gain practical experience in:

- Developing full-stack applications using the MERN stack.
- Building RESTful APIs using Node.js and Express.js.
- Integrating MongoDB with Mongoose.
- Implementing JWT authentication and password hashing.
- Managing frontend and backend communication.
- Handling image uploads and cloud storage.
- Organizing application code into reusable components and modules.
- Deploying a full-stack application.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork this repository.
2. Create a new branch.

```bash
git checkout -b feature/your-feature
```

3. Commit your changes.

```bash
git commit -m "Add: your feature"
```

4. Push your branch.

```bash
git push origin feature/your-feature
```

5. Open a Pull Request.

---

## Author

<div align="center">

### Sarthak Kotawar

Full Stack Developer | Computer Science Student

<a href="https://github.com/sarthakkotawar2303-glitch">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<a href="https://www.linkedin.com/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>

</div>

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](./LICENSE) file for more information.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:2563EB,50:8B5CF6,100:06B6D4" width="100%" alt="Gradient Divider"/>

### ScribleSpace

**Write. Share. Connect.**

If you like this project, consider giving it a star on GitHub.

<a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
  <img src="https://img.shields.io/badge/Star_This_Project-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub"/>
</a>

</div>
