# Module 6 Week 3 Day 2 In-Class Exercise — React Router v6 Blog Example

A React Router v6 single-page blog application built inside `react-router-example` demonstrating top-level navigation (`Home`, `About`, `Posts`), nested routes with `<Outlet />`, index routing (`PostLists`), and dynamic URL parameter lookup (`useParams()`).

## Project Structure

```text
m6-w3-d2-exercise/
├── .gitignore
├── README.md
├── react-router-example/
│   ├── package.json
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── App.css
│       ├── App.js
│       └── index.js
└── screenshots/
    ├── 01_terminal_npm_start.png
    ├── 02_vscode_app_js_part1.png
    ├── 03_vscode_app_js_part2.png
    ├── 04_vscode_app_js_part3.png
    ├── 05_vscode_app_js_part4.png
    ├── 06_vscode_package_json.png
    ├── 07_browser_home_view.png
    ├── 08_browser_about_view.png
    ├── 09_browser_posts_list.png
    └── 10_browser_post_detail.png
```

## Routes Overview

| Path | Component(s) | Description |
| --- | --- | --- |
| `/` | `Home` | Displays the Home View heading and intro copy |
| `/about` | `About` | Displays the About View heading and intro copy |
| `/posts` | `Posts` + `PostLists` (index) | Renders blog heading, `<Outlet />`, and links to blog posts |
| `/posts/:slug` | `Posts` + `Post` | Reads `slug` via `useParams()` and renders matching `BlogPosts[slug]` |

## Getting Started

```bash
cd react-router-example
npm install
npm start
```

Open `http://localhost:3000` in your browser to navigate across `Home`, `About`, and `Posts`.

## Screenshots

### Terminal Setup & Dev Server

![Terminal npm install and npm start](screenshots/01_terminal_npm_start.png)

### Source Code (VS Code)

| File / Section | Screenshot |
| --- | --- |
| `src/App.js` (Imports, `BlogPosts`, `Home`) | ![App.js Part 1](screenshots/02_vscode_app_js_part1.png) |
| `src/App.js` (`About`, `Posts`, `Post`) | ![App.js Part 2](screenshots/03_vscode_app_js_part2.png) |
| `src/App.js` (`Post` details & `PostLists`) | ![App.js Part 3](screenshots/04_vscode_app_js_part3.png) |
| `src/App.js` (`App` navigation & `<Routes>`) | ![App.js Part 4](screenshots/05_vscode_app_js_part4.png) |
| `package.json` (`history` & `react-router-dom`) | ![package.json](screenshots/06_vscode_package_json.png) |

### Browser Output

| Route | View | Screenshot |
| --- | --- | --- |
| `/` | Home View | ![Home View](screenshots/07_browser_home_view.png) |
| `/about` | About View | ![About View](screenshots/08_browser_about_view.png) |
| `/posts` | Blog Posts List | ![Posts List](screenshots/09_browser_posts_list.png) |
| `/posts/1` | First Blog Post Detail | ![Post Detail](screenshots/10_browser_post_detail.png) |
