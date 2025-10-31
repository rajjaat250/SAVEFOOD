Deploy to Render (single web service):

1. Push repo to GitHub.
2. In Render create New → Web Service, connect repo.
3. Build command:
   npm install && cd backend && npm install && cd .. && npm run build
4. Start command:
   node backend/index.js
5. Add env vars in Render dash: JWT_SECRET, ADMIN_PASSWORD (raj)
6. Deploy and visit the URL.
