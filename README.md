# Wanderlust - Your Ultimate Travel Blog 🌍✈️

Wanderlust is a simple MERN stack travel blog where users can read and share travel experiences. This project is great for learning React, Node.js, and open source contribution.

![Preview Image](https://github.com/krishnaacharyaa/wanderlust/assets/116620586/17ba9da6-225f-481d-87c0-5d5a010a9538)

---

## Tech Stack

- **Frontend** – React, TypeScript, Vite, Tailwind CSS
- **Backend** – Node.js, Express.js
- **Database** – MongoDB
- **Cache** – Redis
- **Containerization** – Docker

---

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18+)
- [Docker](https://www.docker.com/) and Docker Compose
- [Git](https://git-scm.com/)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/DevMadhup/Wanderlust-Mega-Project.git
cd Wanderlust-Mega-Project
```

### 2. Run with Docker Compose

This is the easiest way to get everything running locally.

```bash
docker-compose up
```

Once running, open your browser and visit:
- **Frontend** → `http://localhost:5173`
- **Backend** → `http://localhost:5000`

### 3. Run without Docker (manual setup)

**Backend:**

```bash
cd backend
cp .env.sample .env   # fill in your environment variables
npm install
npm start
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

Copy the sample file and update the values:

```bash
cp backend/.env.sample backend/.env
```

Key variables to set in `backend/.env`:

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `REDIS_URL` | Redis connection URL |
| `JWT_SECRET` | Secret key for JWT tokens |
| `FRONTEND_URL` | URL of the frontend app |

---

## Running Tests

**Backend tests:**

```bash
cd backend
npm test
```

**Frontend tests:**

```bash
cd frontend
npm test
```

---

## Project Structure

```
Wanderlust-Mega-Project/
├── backend/        # Express API server
├── frontend/       # React frontend
├── database/       # Database Dockerfile
├── kubernetes/     # Kubernetes manifests
└── docker-compose.yml
```

---

## Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -m "Add your feature"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

This project is open source and available under the [MIT License](LICENSE).
