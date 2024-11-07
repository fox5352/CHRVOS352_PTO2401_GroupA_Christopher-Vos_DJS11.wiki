# Welcome to the Spotify Podcast App

## [Link to Deployed Site](https://spofifyapp.netlify.app/)

## Introduction
Hi, my name is Christopher, and this is my podcast app.  
The purpose of this app is to provide users with a full-featured podcast experience.

## Project Layout
Inside the project, we have a `src` folder, which contains the following:

- **`app.tsx`** – The main entry point for the app and used as the router.
- **`app.css` and `index.css`** – Stylesheets for the app.
- **`RootLayout`** – The main layout component for the page.
- **`api`** – Middleware for handling API requests to the server, which helps simplify migration if needed.
- **`lib`** – Contains utility functions used throughout the app.
- **`pages`** – Contains folders for each route, with nested folders for nested routes. It also includes a `components` folder for local components.
- **`store`** – Contains context providers used in the app.
- **`ui`** – Contains shared UI components.
