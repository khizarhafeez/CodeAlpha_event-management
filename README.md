# Event Registration System (Backend) — CodeAlpha Task 2

Express.js + MongoDB backend jo events manage karta hai aur users ko register/cancel karne deta hai.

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

## Step 1 — Node.js install karo
Agar Node.js pehle se nahi hai to yahan se install karo: https://nodejs.org (LTS version).
Check karne ke liye terminal me:
```
node -v
npm -v
```

## Step 2 — MongoDB setup (2 options, koi bhi ek chuno)

**Option A — MongoDB Atlas (Recommended, install nahi karna, cloud pe free)**
1. https://www.mongodb.com/cloud/atlas/register pe free account banao
2. Free "Cluster" create karo
3. "Connect" -> "Drivers" se connection string copy karo, kuch aisi hogi:
   `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/event_registration_db`
4. Yeh string `.env` file me `MONGO_URI` me daal do

**Option B — Local MongoDB install**
1. https://www.mongodb.com/try/download/community se install karo apne OS ke hisaab se
2. Install ke baad MongoDB service start karo
3. `.env` me yeh rehne do: `MONGO_URI=mongodb://127.0.0.1:27017/event_registration_db`

## Step 3 — Project setup
1. Is folder ko terminal me open karo:
```
cd event-registration-system
```
2. Dependencies install karo:
```
npm install
```
3. `.env.example` ko copy karke `.env` naam se file banao:
```
cp .env.example .env
```
   (Windows me: `copy .env.example .env`)
4. `.env` file open karo aur `MONGO_URI` apni value se replace karo (Step 2 se), `JWT_SECRET` me koi bhi random string daal do.

## Step 4 — Server run karo
```
npm run dev
```
(nodemon chahiye is command ke liye — pehle se `devDependencies` me hai, `npm install` se aa jayega)

Ya simple:
```
npm start
```

Terminal me yeh dikhna chahiye:
```
MongoDB connected successfully
Server chal raha hai port 5000 par
```

## Step 5 — API test karo (Postman ya Thunder Client use karo)

### Auth
- `POST /api/auth/register` — body: `{ "name", "email", "password", "role": "organizer" }`
- `POST /api/auth/login` — body: `{ "email", "password" }` → response me `token` milega, aage use hoga

### Events
- `GET /api/events` — saari events ki list
- `GET /api/events/:id` — ek event ki details
- `POST /api/events` — naya event (Header: `Authorization: Bearer <token>`, sirf organizer)
- `PUT /api/events/:id` — event update (organizer)
- `DELETE /api/events/:id` — event delete (organizer)

### Registrations
- `POST /api/registrations` — body: `{ "eventId", "name", "email" }`
- `GET /api/registrations/event/:eventId` — ek event ki registrations
- `GET /api/registrations/user/:email` — ek user ki registrations
- `PUT /api/registrations/:id/cancel` — registration cancel karo

## Notes
- Admin panel ka UI is repo me nahi hai (task me "Optional" tha) — abhi ke liye organizer role + JWT auth se hi access control kiya hai, jo requirement ka core cover karta hai.
- Agar Postman use karna nahi aata, mujhe bolna, main tumhe wo bhi step by step sikha dunga.
