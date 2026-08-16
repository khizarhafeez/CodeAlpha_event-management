# Event Registration System (Backend) — CodeAlpha Task 2

An Express.js + MongoDB backend that manages events and lets users register for or cancel their registrations.

## Project Structure
```
event-registration-system/
├── config/db.js          -> MongoDB connection
├── models/
│   ├── User.js            -> organizer/user accounts
│   ├── Event.js           -> events
│   └── Registration.js    -> event registrations
├── middleware/auth.js     -> JWT login check (organizer only)
├── routes/
│   ├── authRoutes.js      -> register/login
│   ├── eventRoutes.js     -> events CRUD
│   └── registrationRoutes.js -> registration submit/view/cancel
├── server.js               -> main entry file
├── .env.example
└── package.json
```

## Step 1 — Install Node.js
If Node.js isn't installed yet, get it from: https://nodejs.org (LTS version).
Check the installation in your terminal:
```
node -v
npm -v
```

## Step 2 — MongoDB setup (pick one option)

**Option A — MongoDB Atlas (Recommended, no installation, free cloud database)**
1. Create a free account at https://www.mongodb.com/cloud/atlas/register
2. Create a free "Cluster"
3. Go to "Connect" -> "Drivers" and copy the connection string, it will look like:
   `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/event_registration_db`
4. Paste this string into the `.env` file as `MONGO_URI`

**Option B — Local MongoDB installation**
1. Install from https://www.mongodb.com/try/download/community based on your OS
2. After installing, start the MongoDB service
3. Keep this in `.env`: `MONGO_URI=mongodb://127.0.0.1:27017/event_registration_db`

## Step 3 — Project setup
1. Open this folder in your terminal:
```
cd event-registration-system
```
2. Install dependencies:
```
npm install
```
3. Copy `.env.example` to a new file named `.env`:
```
cp .env.example .env
```
   (On Windows: `copy .env.example .env`)
4. Open the `.env` file and replace `MONGO_URI` with your own value (from Step 2), and put any random string in `JWT_SECRET`.

## Step 4 — Run the server
```
npm run dev
```
(this command requires nodemon — it's already in `devDependencies`, so `npm install` sets it up)

Or simply:
```
npm start
```

You should see this in the terminal:
```
MongoDB connected successfully
Server chal raha hai port 5000 par
```

## Step 5 — Test the API (use Postman or Thunder Client)

### Auth
- `POST /api/auth/register` — body: `{ "name", "email", "password", "role": "organizer" }`
- `POST /api/auth/login` — body: `{ "email", "password" }` → returns a `token` for use in later requests

### Events
- `GET /api/events` — list of all events
- `GET /api/events/:id` — details of one event
- `POST /api/events` — create a new event (Header: `Authorization: Bearer <token>`, organizer only)
- `PUT /api/events/:id` — update an event (organizer only)
- `DELETE /api/events/:id` — delete an event (organizer only)

### Registrations
- `POST /api/registrations` — body: `{ "eventId", "name", "email" }`
- `GET /api/registrations/event/:eventId` — all registrations for one event
- `GET /api/registrations/user/:email` — all registrations for one user
- `PUT /api/registrations/:id/cancel` — cancel a registration

## Notes
- There's no admin panel UI in this repo (the task marked it as "Optional") — organizer role + JWT auth is used to handle access control instead, which covers the core of the requirement.
- If you're not familiar with Postman, just ask — happy to walk you through that too.
