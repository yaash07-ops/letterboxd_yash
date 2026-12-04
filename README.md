# letterboxd_yash
# 🎬 Letterboxd Clone – Movie Diary & Review Platform

A movie discovery and social review web application inspired by Letterboxd. Users can explore movies, track watched films, maintain a personal movie diary, write reviews, rate movies, and create watchlists.

## 🚀 Features

- **User Authentication:** Register, log in, and manage your profile.
- **Movie Discovery:** Browse and search movies.
- **Movie Ratings:** Rate movies using a five-star rating system.
- **Movie Reviews:** Write, edit, and delete reviews.
- **Watchlist:** Save movies to watch later.
- **Watched Movies:** Keep track of movies you have watched.
- **Personal Diary:** Record movies with their viewing dates.
- **User Profiles:** Display watched movies, ratings, and reviews.
- **Movie Lists:** Create and share custom movie collections.
- **Social Features:** Follow users and explore their movie activity.

## 🛠️ Tech Stack

### Frontend
- Next.js
- React.js
- TypeScript
- Tailwind CSS

### Backend
- Next.js API Routes
- Node.js
- Prisma ORM

### Database
- PostgreSQL

### Tools
- Git and GitHub
- VS Code
- Docker

## 📂 Project Structure

```text
letterboxd-clone/
├── prisma/
│   └── schema.prisma
├── public/
│   └── images/
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── movies/
│   │   ├── profile/
│   │   ├── diary/
│   │   ├── watchlist/
│   │   ├── reviews/
│   │   └── api/
│   ├── components/
│   ├── lib/
│   └── types/
├── .env.example
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project

```bash
cd letterboxd-clone
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/letterboxd"
AUTH_SECRET="your-secret-key"
APP_URL="http://localhost:3000"
```

### 5. Set up the database

```bash
npx prisma migrate dev
npx prisma generate
```

### 6. Run the application

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## 🗄️ Database Modules

- Users
- Movies
- Reviews
- Ratings
- Watchlists
- Diary Entries
- Movie Lists
- Followers

## 🎯
