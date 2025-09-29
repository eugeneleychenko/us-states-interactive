# US States Interactive Map

A simple, accurate interactive map of the United States where clicking on individual states toggles their name labels.

## Features

- **Accurate State Boundaries**: Uses the official `us-atlas` TopoJSON dataset with Albers USA projection
- **Click to Toggle**: Click any state to show/hide its name label
- **Hover Preview**: Hover over states to see names in tooltips
- **Clean Controls**: "Hide all labels" button to reset the map
- **Responsive Design**: Works on desktop and mobile devices
- **Zero Dependencies**: Pure HTML/CSS/JavaScript with D3 and TopoJSON from CDN

## Usage

Simply open `index.html` in any modern web browser, or serve it locally:

```bash
# Using Python's built-in server
python3 -m http.server 8000

# Using Node.js http-server
npx http-server

# Then visit http://localhost:8000
```

## Libraries Used

- [D3.js](https://d3js.org/) - Data visualization and SVG manipulation
- [TopoJSON](https://github.com/topojson/topojson) - Geospatial data format
- [US Atlas](https://github.com/topojson/us-atlas) - Official US geographic data

## Live Demo

Open `index.html` directly in your browser or visit the live version at: [GitHub Pages URL]

---

*Built with accurate geographic data and modern web standards for the best user experience.*
