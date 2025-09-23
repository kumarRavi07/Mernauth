MERN Auth Backend
-----------------
1. Install dependencies:
   cd backend
   npm install

2. Copy .env.example to .env and set MONGO_URI and JWT_SECRET.

3. Start server:
   npm run start
   (or for development: npm run dev if you installed nodemon)

API endpoints:
  POST /api/auth/register  { name, email, password }
  POST /api/auth/login     { email, password }
