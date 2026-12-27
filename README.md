# Smurfs Hub

A minimal Node.js site starter. The repository did not contain site files yet, so this adds a working page and a small server that serves files from `public/`.

## Run locally

1. Install [Node.js 20 or newer](https://nodejs.org/).
2. From the project directory, run:

   ```sh
   npm start
   ```

3. Open <http://localhost:3000>.

The server uses the `PORT` environment variable when provided (for example, `PORT=8080 npm start`). Put your HTML, CSS, images, and browser-side JavaScript in `public/`. The home page is `public/index.html`.

## Deploy

Choose a hosting service that supports Node.js, connect this repository, and configure its start command as `npm start`. Set the Node.js version to 20 or newer if the host asks. This repository change adds the app files, but does not publish the site to a hosting provider or create a live website URL.
