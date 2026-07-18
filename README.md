# Veloura

Full-stack MERN luxury watch store:

- Frontend: Vite React
- Backend: Express API
- Database: MongoDB Atlas

## Local Development

Install dependencies:

```bash
npm run install:all
```

Run the backend:

```bash
npm --prefix backend run dev
```

Run the frontend in another terminal:

```bash
npm --prefix frontend run dev
```

The Vite dev server proxies `/api` requests to `http://localhost:5000`.

## Split Deployment

Recommended deployment:

- Frontend on Vercel
- Backend on Render
- Database on MongoDB Atlas

## MongoDB Atlas

1. Create a MongoDB Atlas cluster.
2. Create a database user.
3. Allow network access from anywhere for hosted deployment: `0.0.0.0/0`.
4. Copy the connection string.
5. Use it as `MONGODB_URI` in Render.

## Render Backend

Create a new Render **Web Service** from this repo.

Settings:

- Root directory: `backend`
- Runtime: Node
- Build command: `npm install`
- Start command: `npm start`

Environment variables:

```bash
NODE_ENV=production
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_long_random_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
EMAIL_USER=your_email_user
EMAIL_PASS=your_email_app_password
```

After deploy, your backend URL will look like:

```bash
https://your-render-backend.onrender.com
```

You can test it at:

```bash
https://your-render-backend.onrender.com/api/health
```

## Vercel Frontend

Create a new Vercel project from this repo.

Settings:

- Root directory: `frontend`
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

Environment variable:

```bash
VITE_API_URL=https://your-render-backend.onrender.com
```

Redeploy the frontend after adding `VITE_API_URL`.

## Local Environment Files

Examples are included:

- `backend/.env.example`
- `frontend/.env.example`

Do not commit real `.env` files.
