# EduBridge

EduBridge is a p5.js app that helps students find learning resources, study tools, and peer support in one place.

## Features

- Browse resources for tutoring, study guides, and scholarships.
- Explore study tools and community support links.
- Star resources and revisit them under **My Saved Tools**.
- Read about the app and its sources.

Favorites are stored in the browser's local storage.

## Run locally

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start a local server with `python3 -m http.server 8000`.
4. Open [http://localhost:8000](http://localhost:8000) in your browser.

The app loads p5.js from a CDN, so an internet connection is needed. External resource links may have their own account or payment requirements.

## Project files

- `index.html` loads the app and p5.js.
- `sketch.js` contains the app's screens, navigation, and resource data.
- `public/gallery/screenshots/edubridge-home.jpg` shows the app's home screen.

## Screenshot

![EduBridge home screen](public/gallery/screenshots/edubridge-home.jpg)

## Author

Dylan M. Portillo

## License

MIT. See `LICENSE` in the original repository.
