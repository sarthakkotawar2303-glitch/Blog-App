# ScribleSpace

A full-stack blogging platform where readers can discover articles and signed-in users can publish, manage, like, save, and discuss posts.

## Contents

- [Features](#features)
- [Technology](#technology)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Available scripts](#available-scripts)
- [Main routes](#main-routes)
- [API overview](#api-overview)

## Features

- User signup and login with JWT-protected API requests
- Browse, search, and filter blog posts by category
- Create posts with a title, excerpt, description, category, and cover image
- View, edit, and delete your own posts
- Like posts and view your liked posts
- Bookmark posts and view or remove saved posts
- Add, edit, and delete comments
- Responsive React interface with loading states and notifications

## Technology

| Area | Tools |
| --- | --- |
| Frontend | React 19, Vite, React Router, Tailwind CSS, Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens (JWT), bcrypt |
| Images | Multer and Cloudinary |

## Project structure

```text
BlogWebApp/
|-- Backend/
|   |-- server.js
|   `-- src/
|       |-- config/          # MongoDB and Cloudinary setup
|       |-- controllers/     # Authentication, posts, and comments
|       |-- middleware/      # Authentication and image upload
|       |-- model/           # Mongoose schemas
|       |-- routes/          # Express API routes
|       `-- service/         # Token helpers
`-- Frontend/
    `-- blog-web/
        `-- src/
            |-- Account/     # Login and signup
            |-- context/     # Shared account state
            |-- header/      # Navigation and profile menu
            |-- home/        # Feed, post, comment, and library screens
            |-- service/     # Axios API client
            `-- constants/   # API endpoint definitions
```

## Getting started

### Requirements

- Node.js and npm
- A MongoDB connection string
- Cloudinary credentials for cover image uploads

### 1. Configure the backend

Create `Backend/.env` using the variables listed below. Set `CLIENT_URL` to the frontend origin (normally `http://localhost:5173`).

Install dependencies and start the API:

```bash
cd Backend
npm install
npm run dev
```

The API listens on port `8000` by default.

### 2. Configure the frontend

In a second terminal:

```bash
cd Frontend/blog-web
npm install
```

Create `Frontend/blog-web/.env` if the API is not running at the default URL:

```env
VITE_API_URL=http://localhost:8000
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## Environment variables

### Backend (`Backend/.env`)

```env
PORT=8000
CLIENT_URL=http://localhost:5173
MONGO_URL=mongodb://127.0.0.1:27017/scriblespace
JWT_SECRET_KEY=replace_with_a_long_random_secret
REFRESH_SECRET_KEY=replace_with_another_long_random_secret
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Use your actual MongoDB and Cloudinary credentials. Keep `.env` files private and do not commit secrets.

### Frontend (`Frontend/blog-web/.env`, optional)

```env
VITE_API_URL=http://localhost:8000
```

When omitted, the frontend defaults to `http://localhost:8000`.

## Available scripts

Run these from the corresponding folder.

### Backend

| Command | Description |
| --- | --- |
| `npm run dev` | Start the API with Nodemon |
| `npm start` | Start the API with Node.js |

### Frontend

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Main routes

| Path | Access | Page |
| --- | --- | --- |
| `/` | Public | Landing page |
| `/login` | Public | Login and signup |
| `/feed` | Signed in | Browse and search posts |
| `/create` | Signed in | Create a post |
| `/posts/:id` | Signed in | Read a post, like/save it, and manage comments |
| `/edit-post/:id` | Signed in | Edit a post |
| `/myPosts` | Signed in | Manage your posts |
| `/savedPosts` | Signed in | View saved posts |
| `/likedPosts` | Signed in | View liked posts |

## API overview

The Express API is mounted at the backend origin (default `http://localhost:8000`). Most post and account actions require a bearer access token.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/signup` | Create an account |
| `POST` | `/auth/login` | Sign in |
| `GET` | `/posts/allPosts` | List posts |
| `POST` | `/posts/create` | Publish a post |
| `GET` | `/posts/getPost/:id` | Fetch one post |
| `PUT` | `/posts/:id/updatePost` | Update a post |
| `DELETE` | `/posts/deletePost/:id` | Delete a post |
| `PUT` | `/posts/:id/like` | Toggle a like |
| `POST` / `GET` / `PUT` | `/posts/:id/comments` | Create, list, or update comments |
| `DELETE` | `/posts/delete/:id` | Delete a comment |
| `PUT` | `/auth/bookmark/:id` | Toggle a bookmark |
| `GET` | `/auth/savedPosts` | List saved posts |
| `GET` | `/auth/likedPosts` | List liked posts |
