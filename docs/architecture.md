# System Architecture

## Overview

Sorcer is split into a browser-based React client and an Express API. The client calls the API using the URL configured in `VITE_BACKEND_URL`. The API verifies user JWTs, reads and updates MongoDB records, verifies Google ID tokens when Google sign-in is used, and calls Cloudflare Workers AI for image generation.

```mermaid
flowchart LR
    Browser[React client] -->|HTTP + token header| API[Express API]
    API -->|Mongoose| DB[(MongoDB: photogen)]
    API -->|Google ID token verification| Google[Google Identity]
    API -->|Prompt request| CF[Cloudflare Workers AI]
    Browser -->|Buy interface| Coinbase[Coinbase OnchainKit]
```

## Components

### Client

The Vite application is under `client/`. `src/App.jsx` defines the application routes, while `src/context/AppContext.jsx` holds authentication state, the current user, credit balance, and API helpers. The browser stores the JWT and dark-mode preference in `localStorage`. The Google OAuth client ID is fetched at runtime from `GET /api/config`.

### API

The Express application starts in `server/server.js`. It loads environment variables, connects to MongoDB, installs JSON and CORS middleware, mounts the user and image routers, and serves the health response at `/`.

The API is organized around:

- `routes/`: endpoint declarations
- `controllers/`: registration, authentication, credit, and image-generation behavior
- `middlewares/auth.js`: JWT verification and authenticated user identity
- `models/userModel.js`: user data schema
- `config/mongodb.js`: MongoDB connection

### External services

- **MongoDB** stores accounts and credit balances in the `photogen` database.
- **Google Identity** verifies credentials submitted by the client. The server uses `GOOGLE_CLIENT_ID` as the token audience.
- **Cloudflare Workers AI** runs `@cf/black-forest-labs/flux-1-schnell` using the account ID and API token held by the server.
- **Coinbase OnchainKit** renders the client-side credit purchase interface. See the purchase-flow limitation below.

## Data Model

The `user` collection stores:

| Field | Type | Behavior |
| --- | --- | --- |
| `name` | String | Required |
| `email` | String | Required and unique |
| `password` | String | Optional; password accounts store a bcrypt hash |
| `googleId` | String or null | Set when a Google account is linked |
| `creditBalance` | Number | Defaults to 5 |

The model does not currently define timestamps or a separate image-history collection. Generated image data is returned to the browser as a base64 data URL; the server does not persist the generated image.

## Key Flows

### Authentication

Password registration hashes the supplied password with bcrypt. Password login compares the supplied password with the stored hash. Google sign-in verifies the Google ID token with Google's OAuth client library, then finds or creates a user. Successful authentication returns a JWT whose payload contains the user ID. Authenticated requests send the token in the `token` HTTP header.

### Image generation

1. The client sends a prompt to `POST /api/image/generate-image` with the JWT.
2. The API resolves the user and checks that the prompt and credit balance are valid.
3. The API submits the prompt to Cloudflare Workers AI.
4. On a successful provider response, the API decrements the user's balance by one and returns the image as a JPEG base64 data URL.

### Credit purchase

The client displays plans and invokes the OnchainKit purchase UI. Its success callback calls `POST /api/user/add-credits` with the selected credit amount. The API currently trusts that client-supplied amount and does not verify a corresponding blockchain transaction. This is not suitable for production payments until transaction verification is performed server-side.

## Runtime Configuration

The API reads secrets and service settings from `server/.env`; the client needs only `VITE_BACKEND_URL` at build/runtime. See the [development guide](development.md) for the full variable list and local startup commands.

## Security and Reliability Considerations

- Keep MongoDB credentials, `JWT_SECRET`, and Cloudflare credentials exclusively on the server.
- JWTs currently have no configured expiry in the signing call; set and enforce a suitable lifetime before production use.
- Credit purchase fulfillment needs server-side transaction verification, idempotency, and replay protection.
- The API currently enables CORS without an origin allowlist. Restrict allowed origins for deployment.
- Image generation and credit updates are separate operations; concurrent requests should use an atomic/conditional credit deduction to prevent overspending.
- Add request validation, rate limiting, structured error handling, and automated tests before exposing the service publicly.