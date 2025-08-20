# Netflix Clone (Trailers Only) - MERN Stack

This project is a **Netflix Clone** built with the MERN stack (MongoDB, Express.js, React, Node.js).  
**Note:** This clone is designed to display only movie and TV show trailers, not full content.

## Features

- Browse a collection of movies and TV shows
- Watch official trailers (YouTube or embedded video)
- Responsive UI inspired by Netflix
- User authentication (optional)
- Backend API for managing trailer data

## Tech Stack

- **Frontend:** React, CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Other:** Axios, JWT (if auth enabled)

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/netflix2.0-main.git
   cd netflix2.0-main
   ```

2. **Install dependencies:**

   - For backend:
     ```bash
     cd backend
     npm install
     ```
   - For frontend:
     ```bash
     cd ../netflix
     npm install
     ```

3. **Set up environment variables:**

   - Create a `.env` file in the backend folder with your MongoDB URI and any secrets.

4. **Start the backend server:**

   ```bash
   npm start
   ```

5. **Start the frontend app:**
   ```bash
   cd ../netflix
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) to view in your browser.

## Scripts

- `npm start` — Runs the app in development mode
- `npm test` — Launches the test runner
- `npm run build` — Builds the app for production

## Folder Structure

```
netflix2.0-main/
  backend/         # Express API & MongoDB models
  netflix/         # React frontend
```

## Customization

- Add or update trailers in the backend database.
- Change UI styles in the `netflix/src` folder.

## License

This project is for educational purposes only and does **not** stream or host any copyrighted
