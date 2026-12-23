# Installation and Deployment Preparation

Follow README locally. Backend start: `npm start` from `server`; client build: `npm run build` with output `dist`. Production API settings: `NODE_ENV`, `PORT`, private Atlas URI with `gym_management`, strong JWT secret, exact `CLIENT_ORIGIN`. Client `VITE_API_URL` points to API `/api`. Health check `/api/health`.

No host is selected or deployment performed. Check current provider terms/pricing before choosing a host; serve production over HTTPS and keep secrets in provider settings.
