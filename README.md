# 🍿 usePopcorn

A React application for searching movies, viewing details, rating them, and tracking your personal watched list — all powered by the [OMDb API](https://www.omdbapi.com/).

## ✨ Features

- **🔍 Movie Search** — Search the OMDb database by title with live results
- **📋 Movie Details** — View poster, plot, cast, director, genre, and IMDb rating
- **⭐ Star Rating** — Rate movies with an interactive 10-star rating component
- **📝 Watched List** — Add rated movies to your personal watched list
- **❌ Remove Movies** — Delete movies from your watched list
- **📊 Statistics** — See average IMDb rating, user rating, and runtime for watched movies
- **💾 Persistence** — Your watched list is saved in localStorage (survives page reloads)
- **⌨️ Keyboard Shortcuts** — Press `Escape` to close movie details, `Enter` to focus search

## 🛠️ Tech Stack

- **React 19** with Hooks (`useState`, `useEffect`, `useRef`, `useCallback`)
- **Custom Hooks** — `useMovies`, `useLocalStorageState`, `useKey`
- **OMDb API** for movie data
- **CSS** with custom properties (dark theme)

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- An [OMDb API key](https://www.omdbapi.com/apikey.aspx) (free tier available)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/usepopcorn.git
   cd usepopcorn
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```
   REACT_APP_OMDB_KEY=your_api_key_here
   ```

4. **Start the development server**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
src/
├── components/         # UI components
│   ├── Box.js          # Collapsible container
│   ├── ErrorMessage.js # Error display
│   ├── Loader.js       # Loading spinner
│   ├── Logo.js         # App logo
│   ├── Main.js         # Main layout
│   ├── Movie.js        # Movie list item
│   ├── MovieDetails.js # Full movie details view
│   ├── MovieList.js    # Search results list
│   ├── NavBar.js       # Navigation bar
│   ├── NumResults.js   # Results counter
│   ├── Search.js       # Search input
│   ├── WatchedMovie.js # Watched list item
│   ├── WatchedMovieList.js
│   └── WatchedSummary.js
├── hooks/              # Custom React hooks
│   ├── useKey.js       # Keyboard event handler
│   ├── useLocalStorageState.js  # Persistent state
│   └── useMovies.js    # Movie fetching logic
├── StarRating.js       # Reusable star rating component
├── config.js           # API configuration
├── App.js              # Root component
├── index.js            # Entry point
└── index.css           # Global styles
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
