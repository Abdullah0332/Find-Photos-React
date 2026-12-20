# Find-Photos-React

A React application that searches for photos through the Unsplash API and shows the results in a grid.

## Features

- Search field that queries the Unsplash photo search endpoint on submit
- Image grid in which each photo's row span is calculated from its loaded height

## Built with

- React (Create React App)
- Material-UI
- Axios
- Unsplash API

## Project structure

- `src/api/unsplash.js`: Axios client with the API base URL and authorization header
- `src/components/App.js`: search request and result state
- `src/components/Input.js`: search form
- `src/components/ImageList.js`, `ImageCard.js`: result grid and single photo

## Getting started

1. Create an application on the Unsplash developer site to get an access key.
2. Copy `.env.example` to `.env` and set `REACT_APP_UNSPLASH_ACCESS_KEY`.
3. Install and start:

```bash
npm install
npm start
```

The development server runs on http://localhost:3000.

## Status and limitations

- Learning project from 2020. It uses older library versions, and its version of `react-scripts` predates Node.js 17, so an older Node.js release may be needed.
- The access key is included in the browser bundle.
- Only the first page of results is requested. There is no loading or error message.
