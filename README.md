# Netflix Clone

A modern Netflix clone built with React, Vite, and Firebase. This project demonstrates a full-stack streaming platform UI with authentication, movie browsing, and video playback functionality.

## 🚀 Features

- **User Authentication** — Sign up, sign in, and logout using Firebase Authentication
- **Movie Discovery** — Browse movies by category (Blockbuster, Only on Netflix, Upcoming, Top Pics)
- **Hero Banner** — Featured content with dynamic movie information
- **Video Player** — Watch movie trailers via embedded YouTube player
- **Responsive Design** — Mobile-friendly Netflix-style interface
- **Toast Notifications** — User feedback for auth actions and errors

## 🛠️ Tech Stack

- **Frontend**: React 19 + Vite
- **Routing**: React Router DOM v7
- **Backend**: Firebase (Authentication + Firestore)
- **Styling**: CSS
- **Notifications**: React Toastify
- **API**: The Movie Database (TMDB) API

## 📁 Project Structure

```
NETFLIX_CLONE/
├── src/
│   ├── assets/           # Images, icons, card data
│   ├── components/       # Reusable UI components
│   │   ├── Footer/       # Footer component
│   │   ├── Navbar/       # Navigation bar
│   │   └── TitleCards/   # Movie category cards
│   ├── pages/            # Page components
│   │   ├── Home/         # Home page with hero & movie rows
│   │   ├── Login/        # Authentication page
│   │   └── Player/       # Video player page
│   ├── App.jsx           # Main app with routing
│   ├── firebase.js       # Firebase configuration & auth
│   ├── index.css         # Global styles
│   └── main.jsx          # Entry point
├── public/               # Static assets
├── index.html            # HTML template
├── package.json          # Dependencies
└── vite.config.js        # Vite configuration
```

## 🔧 Getting Started

### Prerequisites

- Node.js (v18+)
- npm or yarn
- Firebase account
- TMDB API key

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd NETFLIX_CLONE
```

2. Install dependencies:
```bash
npm install
```

3. Configure Firebase:
   - Create a project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication (Email/Password)
   - Enable Firestore Database
   - Copy your config to `src/firebase.js`

4. Configure TMDB API:
   - Get an API key from [The Movie Database](https://www.themoviedb.org/)
   - Replace the Bearer token in `src/pages/Player/Player.jsx`

5. Start development server:
```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_TMDB_API_KEY=your_tmdb_api_key
```

## 📱 Pages

| Route | Description |
|-------|-------------|
| `/` | Home page with hero banner and movie categories |
| `/login` | Sign in / Sign up authentication |
| `/player/:id` | Movie trailer player (TMDB video) |

## 🎨 Key Components

- **Navbar** — Sticky navigation with logo and menu
- **Hero Banner** — Full-width featured movie with backdrop
- **TitleCards** — Horizontal scrollable movie rows
- **Footer** — Social links and copyright info
- **Player** — YouTube embedded video player

## 📄 License

This project is for educational purposes. All movie data and trailers are provided by TMDB.

---

Built with ❤️ using React + Vite