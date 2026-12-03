# Memesmith – meme maker

Pick a template, add captions, drag them into place, download the PNG, or save it to the gallery.

- **client/** – Angular 19 frontend
- **server/** – Node.js + Express API, storing memes in Firebase Firestore

## Project layout

```
meme-project/
├── .github/workflows/ci.yml      builds the client and tests the server
├── client/
│   ├── angular.json, package.json, tsconfig*.json
│   ├── proxy.conf.json           sends /api calls to the server on port 3000
│   └── src/
│       ├── index.html, main.ts, styles.css
│       └── app/
│           ├── app.component.ts, app.config.ts, app.routes.ts
│           ├── models.ts, api.service.ts
│           ├── editor.component.ts        make a meme
│           ├── gallery.component.ts       saved memes + likes
│           └── meme-canvas.component.ts   draws the image and captions
└── server/
    ├── package.json, firebase.json
    ├── src/
    │   ├── index.js     starts the server
    │   ├── app.js       API routes
    │   ├── db.js        Firestore connection
    │   └── seed.js      adds the starter templates
    └── test/api.test.js
```

## Run it locally

You need Node.js 20+ and Java (for the Firestore emulator).

**1. Start the database emulator** (terminal 1):
```bash
cd server
npm install
npx firebase emulators:start --only firestore --project demo-meme-maker
```

**2. Start the API** (terminal 2):
```bash
cd server
set FIRESTORE_EMULATOR_HOST=127.0.0.1:8080        # Windows CMD
# export FIRESTORE_EMULATOR_HOST=127.0.0.1:8080   # macOS / Linux / Git Bash
npm run seed
npm start
```

**3. Start the frontend** (terminal 3):
```bash
cd client
npm install
npm start
```

Open http://localhost:4200.

## Tests

```bash
cd server
npm run test:emulator
```

## API

| Method | Path                   | What it does           |
|--------|------------------------|------------------------|
| GET    | /api/health            | health check           |
| GET    | /api/templates         | list templates         |
| GET    | /api/memes             | list latest memes      |
| POST   | /api/memes             | save a meme            |
| POST   | /api/memes/:id/like    | like a meme            |
