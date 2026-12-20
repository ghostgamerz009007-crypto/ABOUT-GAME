# GameVerse

A responsive game-discovery website with a customizable color theme, game detail views, a saved library, and optional live search through the RAWG API.

## Run locally
1. Unzip the project.
2. Open `index.html` in a modern browser. No build tools are required.
3. For live search across the RAWG database, open the gear icon, choose **Get a free API key**, and paste your key into the settings field.

## Features
- Responsive landing page and game cards
- Search included sample games without an API key
- Optional live RAWG game search and detailed game information
- Game detail modal with description, rating, release date and platforms
- Save games to a local library
- Six color themes; theme and saved games persist in local storage

## Live search setup
Create a RAWG API key at https://rawg.io/apidocs and add it through the in-app settings. The key is stored in your browser's local storage and sent directly to RAWG from the browser. For a public production deployment, use a backend proxy to protect the key and review RAWG's current API terms and limits.

## Notes
This is a front-end starter project. It uses remote image URLs and Google Fonts, so those assets need an internet connection. Sample content is provided for the initial experience.
