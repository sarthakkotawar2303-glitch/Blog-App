
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0EA5E9,45:6366F1,100:9333EA&text=SCRIBLESPACE&fontColor=FFFFFF&fontSize=62&fontAlignY=40&desc=WRITE%20%7C%20SHARE%20%7C%20CONNECT&descSize=17&descAlignY=60&animation=twinkling" width="100%" alt="ScribleSpace Banner"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=750&lines=Your+Ideas.+Your+Stories.+Your+Space.;Create+Stories+That+Inspire.;Share+Thoughts.+Connect+With+People.;Every+Writer+Has+A+Story+To+Tell." alt="ScribleSpace Tagline"/>

<br/><br/>

<a href="https://scriblespace-client.onrender.com">
<img src="https://img.shields.io/badge/EXPLORE_PLATFORM-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Application"/>
</a>
<a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
<img src="https://img.shields.io/badge/GITHUB_REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</a>
<a href="./LICENSE">
<img src="https://img.shields.io/badge/MIT_LICENSE-9333EA?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License"/>
</a>

<br/><br/>

**Where ideas become stories and stories bring people together.**

</div>

---

## About The Project

**ScribleSpace** is a modern full-stack blogging platform designed for people who love writing, sharing ideas, and discovering new perspectives.

It provides users with a space to create and publish blog posts, explore content from other writers, and interact through likes, comments, and bookmarks.

Built using the MERN stack, ScribleSpace combines a responsive React frontend with a Node.js and Express backend, MongoDB for data management, and JWT-based authentication.

The goal is to make sharing thoughts and connecting through content simple and engaging.

## Key Features

<table>
<tr>
<td width="50%" valign="top">

### User Authentication

- User registration and login
- Secure password hashing
- JWT-based authentication
- Protected application routes

</td>
<td width="50%" valign="top">

### Blog Management

- Create and publish blog posts
- Edit existing posts
- Delete your own posts
- View individual blog posts

</td>
</tr>
<tr>
<td width="50%" valign="top">

### User Engagement

- Like and unlike blog posts
- Comment on published posts
- Save and bookmark posts
- Explore content from other users

</td>
<td width="50%" valign="top">

### Media & User Experience

- Image upload functionality
- Cloud-based image storage
- Responsive user interface
- Organized content sections
- Smooth application navigation

</td>
</tr>
</table>

---

## Technology Stack

ScribleSpace is developed using the MERN stack and supporting technologies.

### Frontend

<div align="center">

<img src="https://skillicons.dev/icons?i=react,vite,js,html,css,tailwind" alt="Frontend Technologies"/>

</div>

| Technology | Purpose |
|---|---|
| React 19 | Building interactive user interfaces |
| Vite | Frontend development and build tool |
| JavaScript | Application functionality |
| Tailwind CSS | Styling and responsive layouts |
| React Router | Client-side navigation |
| Axios | API communication |

### Backend

<div align="center">

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb" alt="Backend Technologies"/>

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

### Development & Deployment Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,render" alt="Development and Deployment Tools"/>

</div>

- Git and GitHub – Version control
- Visual Studio Code – Development environment
- Postman – API testing
- Render – Application deployment

---

## Project Architecture

ScribleSpace follows a client-server architecture that separates frontend presentation from backend application logic.

### Project Structure

```text
ScribleSpace/
│
├── Frontend/
│   └── blog-web/
│       ├── src/
│       │   ├── Account/
│       │   ├── context/
│       │   ├── header/
│       │   ├── home/
│       │   ├── service/
│       │   └── constants/
│       └── package.json
│
├── Backend/
│   ├── server.js
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middleware/
│       ├── model/
│       ├── routes/
│       └── service/
│
├── .gitignore
├── LICENSE
└── README.md
```

### System Flow

```mermaid
flowchart TD
    A([User]) --> B[React Frontend]
    B --> C[Axios API Request]
    C --> D[Express.js Backend]
    D --> E[JWT Authentication]
    E --> F[Controllers and Services]
    F --> G[(MongoDB)]
    F --> H[Cloudinary]
    G --> I[API Response]
    H --> I
    I --> B
    B --> J([Updated UI])

    style A fill:#312E81,color:#fff
    style B fill:#2563EB,color:#fff
    style D fill:#6D28D9,color:#fff
    style G fill:#166534,color:#fff
    style H fill:#0891B2,color:#fff
    style J fill:#164E63,color:#fff
```

**Workflow:** User interacts with the React frontend → Axios sends API requests → Express backend processes requests and authentication → MongoDB manages application data and Cloudinary stores images → Response is returned to the frontend.

---

## Getting Started

Follow these steps to run ScribleSpace locally.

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

Navigate into the project directory:

```bash
cd Blog-App
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `Backend` directory.

Configure the environment variables:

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

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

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

Start the frontend development server:

```bash
npm run dev
```

### 4. Open the Application

Visit the following URL in your browser:

```text
http://localhost:5173
```

Your frontend and backend should now be running locally.

---

## Application Routes

The following routes provide access to the main application sections.

| Route | Description |
|---|---|
| `/` | Home page |
| `/login` | User login |
| `/feed` | Explore blog posts |
| `/create` | Create a new post |
| `/posts/:id` | View a specific blog post |
| `/edit-post/:id` | Edit an existing post |
| `/myPosts` | View your posts |
| `/savedPosts` | View bookmarked posts |
| `/likedPosts` | View liked posts |

## API Overview

The backend provides REST APIs for authentication, blog management, comments, likes, and bookmarks.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/posts/allPosts` | Retrieve all posts |
| POST | `/posts/create` | Create a blog post |
| GET | `/posts/getPost/:id` | Retrieve a specific post |
| PUT | `/posts/:id/updatePost` | Update an existing post |
| DELETE | `/posts/deletePost/:id` | Delete a post |
| PUT | `/posts/:id/like` | Like or unlike a post |
| POST | `/posts/:id/comments` | Add a comment |
| GET | `/posts/:id/comments` | Retrieve post comments |
| PUT | `/auth/bookmark/:id` | Save or remove a bookmark |
| GET | `/auth/savedPosts` | Retrieve saved posts |
| GET | `/auth/likedPosts` | Retrieve liked posts |

---

## Security Implementation

Security is an important part of ScribleSpace.

- **JWT Authentication:** Used to authenticate users and protect private routes.
- **Password Hashing:** Bcrypt helps securely hash passwords before storing them.
- **Protected Routes:** Restricts access to authorized users.
- **Environment Variables:** Keeps sensitive configuration values outside the source code.
- **Backend Validation:** Helps validate incoming application requests.

---

## Deployment

ScribleSpace is deployed using Render.

<div align="center">

<a href="https://scriblespace-client.onrender.com">
<img src="https://img.shields.io/badge/OPEN_LIVE_APPLICATION-0EA5E9?style=for-the-badge&logo=render&logoColor=white" alt="Live Application"/>
</a>

<br/><br/>

**Live Application**

<a href="https://scriblespace-client.onrender.com">https://scriblespace-client.onrender.com</a>

</div>

---

## What I Learned

Developing ScribleSpace provided practical experience in full-stack application development.

- Building full-stack applications using the MERN stack.
- Developing RESTful APIs using Node.js and Express.js.
- Integrating MongoDB with Mongoose.
- Implementing JWT authentication and password hashing.
- Managing frontend and backend communication.
- Handling image uploads and cloud storage.
- Structuring applications using reusable components and modules.
- Testing APIs using Postman.
- Deploying a full-stack application.

## Future Improvements

Some potential enhancements for ScribleSpace include:

- User profile customization.
- Search and filter functionality.
- Categories and tags for blog posts.
- Rich text editor for writing blogs.
- Notifications for user interactions.
- Improved content discovery.
- Pagination and performance optimization.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork this repository.
2. Create a new branch:

```bash
git checkout -b feature/your-feature
```

3. Make your changes and commit:

```bash
git commit -m "Add: your feature description"
```

4. Push your branch:

```bash
git push origin feature/your-feature
```

5. Open a Pull Request.

---

## Author

<div align="center">

### Sarthak Kotawar

**Computer Science Engineering Student | Full Stack Developer**

<a href="https://github.com/sarthakkotawar2303-glitch">
<img src="https://img.shields.io/badge/GitHub-VIEW_PROFILE-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile"/>
</a>

</div>

## License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project under the terms of the license.

See the [LICENSE](./LICENSE) file for complete details.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=160&color=0:0EA5E9,45:6366F1,100:9333EA&text=Keep%20Writing.%20Keep%20Creating.&fontColor=FFFFFF&fontSize=24&animation=twinkling" width="100%" alt="ScribleSpace Footer"/>

**ScribleSpace — Your Space for Ideas and Stories.**

<a href="https://github.com/sarthakkotawar2303-glitch/Blog-App">
<img src="https://img.shields.io/badge/⭐_STAR_THIS_PROJECT-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star this project"/>
</a>

</div>
