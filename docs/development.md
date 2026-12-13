# Development Guide

## Requirements

- Node.js 20.19+ or 22.12+, with npm
- A MongoDB deployment accessible from the API
- Cloudflare account credentials with Workers AI access to generate images
- Google OAuth client ID if Google sign-in is needed

## Environment Variables

Create `server/.env`:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<optional-options>
JWT_SECRET=replace-with-a-long-random-secret
CLOUDFLARE_ACCOUNT_ID=your-cloudflare-account-id
CLOUDFLARE_API_TOKEN=your-cloudflare-workers-ai-token
GOOGLE_CLIENT_ID=your-google-oauth-client-id
PORT=4000
```

`MONGODB_URI` should omit the database name. `server/config/mongodb.js` appends `/photogen` when connecting. `GOOGLE_CLIENT_ID` may be left unset if only password authentication is being used.

Create `client/.env`:

```env
VITE_BACKEND_URL=http://localhost:4000
```

Only the backend's public URL belongs in client-side environment variables. Any `VITE_` variable is included in client code and must not contain a secret.

## Install Dependencies

Install each package set from its own directory:

```bash
cd server && npm install
cd ../client && npm install
```

The repository root `package.json` currently contains `viem` only and does not define workspace-level commands.

## Run Locally

Start the API in one terminal:

```bash
cd server
npm run server
```

`npm run server` uses nodemon. For a direct Node process, use `npm start`.

Start the client in another terminal:

```bash
cd client
npm run dev
```

The API defaults to port `4000`; Vite normally serves the client on port `5173`. The server connects to MongoDB during startup, so the database must be reachable before the API can begin listening.

## Available Scripts

| Directory | Command | Purpose |
| --- | --- | --- |
| `client` | `npm run dev` | Start the Vite development server |
| `client` | `npm run build` | Create the production client build in `client/dist` |
| `client` | `npm run preview` | Preview the built client locally |
| `client` | `npm run lint` | Run ESLint on the client |
| `server` | `npm run server` | Start the API with nodemon |
| `server` | `npm start` | Start the API with Node.js |

## Deployment Checklist

- Configure production values for all server environment variables.
- Set `VITE_BACKEND_URL` to the public API origin before building the client.
- Serve the built `client/dist` directory from a static host and deploy the API separately.
- Restrict API CORS to the deployed client origin.
- Configure HTTPS and appropriate JWT expiry/rotation.
- Add server-side payment verification before enabling real credit purchases.
- Add rate limits and request validation, especially for authentication and image generation.
- Ensure logs never contain access tokens, credentials, or full generated image data.

The API currently has no payment webhook/receipt verification or automated test script. Treat payment and abuse controls as required production work, not optional polish.