# CineWave

CineWave is a movie-catalog website built with HTML, CSS, and JavaScript. It provides a visual interface for browsing a collection of sample movies, searching titles, filtering by categories, and opening a dedicated page with movie information and a video player.

The project was originally created as a front-end study exercise. The repository's first commit dates back to **August 6, 2021**.

## Preview

![CineWave website mockup](mockup-all-framed.png)

## Live Demo

[Open CineWave](https://kitty-filmes.netlify.app/)

## Features

- **Home page:** featured movie slideshow and sections for trending titles and the full collection.
- **Movie catalog:** browse the available movie cards and navigate through the catalog.
- **Search:** find titles by typing in the search field or selecting a suggested result.
- **Category filters:** filter the catalog using movie genres and categories.
- **Movie details:** open a dedicated viewing page with the selected title's synopsis, age rating, duration, and categories.
- **Video player:** watch the sample video and use the available show/hide and information controls.
- **Responsive styling:** separate CSS rules support the main pages on different screen sizes.

## Technologies

- HTML5
- CSS3
- JavaScript
- jQuery
- Browser Local Storage

## Project Structure

```text
kitty-movies-Website/
├── index.html
├── filmes.html
├── watch.html
├── JS/
│   ├── filmes.js
│   ├── index.js
│   ├── search.js
│   ├── category_button.js
│   ├── inicial cards.js
│   ├── all movies cards founded.js
│   ├── prev next movies.js
│   ├── watch cards.js
│   ├── watch categories.js
│   └── watch_linker.js
├── css/
│   ├── index.css
│   ├── index mobile.css
│   ├── search.css
│   ├── search mobile.css
│   ├── category_buttons.css
│   ├── prev next style.css
│   ├── project cards.css
│   └── watch style.css
├── images/
├── movies/
├── documentation/
├── mockup-all-framed.png
└── README.md
```

## Run Locally

This is a static front-end project, so it does not require a backend or package installation.

1. Clone or download this repository.
2. Open the project folder in your code editor.
3. Open `index.html` in a browser, or use an extension such as **Live Server**.
4. Browse the catalog, search for a title, and open a movie to view its details.

An internet connection is required for the externally hosted movie poster images and the jQuery CDN.

## Demo Content

The catalog contains fictional sample movie entries created for demonstration. The current sample entries use the same local video file (`movies/nature.mp4`) as their playback source; the titles, descriptions, ratings, durations, and poster images are example content rather than a real streaming catalog.

## Project Purpose

CineWave was developed for learning and practicing front-end web development, especially:

- Structuring pages with HTML.
- Styling layouts and responsive elements with CSS.
- Manipulating the DOM with JavaScript.
- Creating search and category-filtering interactions.
- Passing selected movie information between pages with Local Storage.
- Using jQuery for interface effects and interactions.

It is a study project and is not intended to be a production streaming service.
