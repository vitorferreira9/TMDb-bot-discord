# TMDb Bot Discord

TMDb Bot Discord is a Discord bot that uses the [TMDb](https://www.themoviedb.org/documentation/api) API to search for and display information about movies, series, and other productions. With simple commands, you can get details such as title, synopsis, release date, rating, and more, directly on your Discord server.

## Features

- **Movie and Series Search:** Search for movies and series by name.
- **Production Details:** Displays detailed information, such as synopsis, release date, rating, etc.
- **Interactivity on Discord:** Interactive responses to facilitate the user experience.
- **Real-Time Updates:** Integration with the TMDb API to ensure data is always up-to-date.

## Prerequisites

- [Node.js](https://nodejs.org/) version 18 or higher.
- npm (Node.js package manager).
- [Discord Developer Portal](https://discord.com/developers) account to create and configure your bot.
- [TMDb](https://www.themoviedb.org/documentation/api) API key.

## Installation

1. **Clone the repository** (if you haven't already):
```bash
git clone https://github.com/vitorferreira9/TMDb-bot-discord.git
cd TMDb-bot-discord
```

2. **Install the dependencies:**
```bash
npm install
```

3. **Create a `.env` file** based on `.env.example`:
```env
DISCORD_TOKEN=your-discord-bot-token
ATLAS_URI=mongodb://localhost:27017/
TMDB_KEY=your-tmdb-api-key
```

4. **Run the bot:**
```bash
npm run dev      # development (ts-node + nodemon)
npm run build    # compile to dist/ with Babel
npm start        # run the compiled build
```

## Usage

Use `/watch` in your server to search for a movie or series and browse its details.

> Results are returned in Brazilian Portuguese (`pt-BR`). Change `language` in `src/api/index.ts` to use another language.
