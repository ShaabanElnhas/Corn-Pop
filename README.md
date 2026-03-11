# 🍿 usePopcorn

A React application for searching movies, viewing details, rating them, and tracking your personal watched list — all powered by the [OMDb API](https://www.omdbapi.com/).

> **🌐 Live Demo:** [Click here to try usePopcorn live!](https://shaabanelnhas.github.io/usepopcorn/)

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
   git clone [https://github.com/shaabanelnhas/usepopcorn.git](https://github.com/shaabanelnhas/usepopcorn.git)
   cd usepopcorn
