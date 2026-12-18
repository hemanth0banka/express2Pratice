# Student and Course Portal API

An Express 5 practice project that introduces route modules and in-memory student data.

## Current functionality

- Serves a welcome response at the root path.
- Mounts student routes under `/students`.
- Mounts course routes under `/courses`.
- Parses JSON request bodies.
- Returns a 404 response for unmatched paths.

The student router code defines list, lookup-by-ID, and create operations using an in-memory array. Data is not persisted to a database.

## Stack

- Node.js
- Express 5
- Nodemon (development dependency)

## Run locally

```bash
npm install
npm start
```

The app is configured to listen on port `2003`.

## Project structure

- `app.js` — Express app setup and route mounting.
- `student.js` — student router implementation in the current repository root.
- `courses.js` — course router module in the current repository root.

## Important setup note

The current `app.js` imports `./routes/student.js` and `./routes/courses.js`, while the tracked router files are at the repository root. Align the import paths or file locations before running the app. This README documents the committed files; it does not imply that the current checkout has been runtime-tested.

## Scope

This is a small practice API. Student records are stored in process memory and reset when the server restarts. No authentication or database persistence is implemented in the inspected student router.
