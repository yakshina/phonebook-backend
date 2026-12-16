# Phonebook

A small full-stack phonebook: an Express and MongoDB API that also serves its React frontend.

**Live app:** [phonebook-5cxs.onrender.com](https://phonebook-5cxs.onrender.com/) (the first load can take about 15 seconds while the server wakes up)

The live app is a public demo with no login, so anyone can see, change or delete its entries. Please don't add real phone numbers.

## The problem

A phonebook that lives only in the browser's memory loses every change on refresh, and nobody else can see it. This project gives the frontend a server and a database, so contacts are saved and look the same from any device.

## Why it matters

Storing a list is easy. The work is in what surrounds it: validating input, returning useful errors, keeping secrets out of the code, and deploying the frontend and backend together. I built this for part 3 of [Full Stack Open](https://fullstackopen.com/en/part3) to practise those steps on an app small enough to understand completely.

## How it works

```
Browser (React) → Express API → Mongoose → MongoDB
```

1. Express serves the built React app from `dist/`, so the page and the API share one address and need no CORS setup.
2. The page loads all contacts from `/api/persons`. You can filter them by name, add new ones and delete them.
3. If you add a name that is already listed, the page offers to replace the old number.
4. Mongoose reads and writes contacts in MongoDB, and Morgan logs each request, including its body.

### API

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/persons` | List all contacts |
| `GET` | `/api/persons/:id` | Get one contact |
| `POST` | `/api/persons` | Add a contact; `name` and `number` are required |
| `PUT` | `/api/persons/:id` | Update a contact's name and number |
| `DELETE` | `/api/persons/:id` | Delete a contact |
| `GET` | `/info` | Show the number of contacts and the current time |

A malformed ID or a missing field on `POST` returns `400`. An unknown path, or a `GET` or `PUT` for a contact that doesn't exist, returns `404`.

The API doesn't enforce unique names; only the frontend checks for duplicates.

## Run it locally

You need Node.js 20.19 or newer and a MongoDB database, either local or on [MongoDB Atlas](https://www.mongodb.com/atlas).

1. Clone the repository and install the dependencies:

   ```sh
   git clone https://github.com/yakshina/phonebook-backend.git
   cd phonebook-backend
   npm install
   ```

2. Create a `.env` file in the project root with your own connection string:

   ```
   MONGODB_URI=mongodb://127.0.0.1:27017/phonebook
   PORT=3001
   ```

3. Start the server:

   ```sh
   npm start
   ```

4. Open [localhost:3001](http://localhost:3001).

Use `npm run dev` instead to restart the server when a file changes.

The built frontend is included in `dist/`, so you don't need to build it. Its source is in a separate repository, and `npm run build:ui` works only if that repository is checked out beside this one as `fullstack-hy`.
