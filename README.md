# emoji2photo

A simple, kid-friendly emoji image search app. Click an emoji, see matching images and GIFs instantly.

## Features

- Browse emojis by category (animals, food, vehicles, nature, play)
- Click any emoji to search for related images
- Multiple image sources: Wikimedia Commons (default), Giphy, and Tenor
- Click any result to view full-size
- No build step — just a single HTML file

## Usage

Open `index.html` in your browser. That's it.

### Live Demo

<!-- Update the URL after deploying to GitHub Pages -->
<!-- https://<username>.github.io/emoji2photo -->

### Image Sources

**Wikimedia Commons (default)** — Works out of the box, no API key needed. Returns photos from Wikipedia's free media library.

**Giphy** — Requires a free API key. Get one at [developers.giphy.com](https://developers.giphy.com/dashboard/?create=true).

**Tenor** — Requires a free API key. Enable the Tenor API at [Google Cloud Console](https://console.cloud.google.com/apis/library/tenor.googleapis.com), then create credentials.

To switch sources or enter API keys, click the **Settings** button at the bottom of the emoji panel.

## License

[MIT](LICENSE)
