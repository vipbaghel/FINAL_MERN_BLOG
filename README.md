# MERN Blog

A full-stack blogging platform built with the MERN stack (MongoDB, Express, React, Node.js). Features include authentication, post creation, commenting, user dashboard, and admin controls.

## Features

- User authentication (sign up, sign in)
- Create, update, and delete blog posts
- Comment on posts
- User dashboard with profile management
- Admin dashboard for managing users, posts, and comments
- Responsive UI with Tailwind CSS
- OAuth integration (e.g., Google)
- Theme support (light/dark)

## Folder Structure

```
mern-blog/
├── api/                # Backend (Node.js, Express, MongoDB)
│   ├── controllers/    # Route controllers
│   ├── models/         # Mongoose models
│   ├── routes/         # API routes
│   ├── utils/          # Utility functions
│   └── index.js        # Entry point
├── client/             # Frontend (React, Vite, Tailwind CSS)
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── pages/      # Page components
│   │   ├── redux/      # Redux store and slices
│   │   └── firebase.js # Firebase config (for OAuth)
│   ├── index.html
│   └── main.jsx
├── .env                # Environment variables
├── package.json        # Project dependencies and scripts
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn
- MongoDB database

### Installation

1. Clone the repository:
    ```sh
    git clone https://github.com/your-username/mern-blog.git
    cd mern-blog
    ```

2. Install backend dependencies:
    ```sh
    npm install
    ```

3. Install frontend dependencies:
    ```sh
    cd client
    npm install
    ```

4. Set up environment variables:
    - Create `.env` files in both `mern-blog/` and `mern-blog/client/` with your MongoDB URI, JWT secret, Firebase config, etc.

### Running the App

- **Start the backend:**
    ```sh
    npm start
    ```
    The backend will run on [http://localhost:5000](http://localhost:5000).

- **Start the frontend:**
    ```sh
    cd client
    npm run dev
    ```
    The frontend will run on [http://localhost:5173](http://localhost:5173).

## Technologies Used

- MongoDB & Mongoose
- Express.js
- React (Vite)
- Node.js
- Tailwind CSS
- Redux Toolkit
- Firebase (OAuth)

## License

This project is licensed under the MIT License.

---

Feel free to contribute or open issues for
