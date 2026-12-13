<div align="center">
  <img src="brand/png/sorcer-logo-512.png" alt="Sorcer logo" width="150" />
  <h1>Sorcer</h1>
  <p>Turn a prompt into an image.</p>
  <p>
    <a href="#get-started">Get started</a> ·
    <a href="docs/architecture.md">System architecture</a> ·
    <a href="docs/api-reference.md">API reference</a> ·
    <a href="docs/development.md">Development guide</a>
  </p>
</div>

Sorcer is a full-stack AI image-generation application. Users can create an account, generate images from text prompts, download results, and manage generation credits. The web client is built with React and Vite; the API uses Node.js, Express, MongoDB, and Cloudflare Workers AI.

## Features

- Email/password registration and login, plus Google sign-in
- Prompt-to-image generation with Cloudflare Workers AI's FLUX.1-schnell model
- Five starter credits for new accounts; one credit is used for each successful generation
- Image results that can be downloaded from the client
- Credit plan and Coinbase OnchainKit purchase interface
- Responsive interface, dark mode, and connection status feedback

## Stack

| Area | Technologies |
| --- | --- |
| Client | React 19, Vite, React Router, Tailwind CSS |
| API | Node.js, Express 5 |
| Data | MongoDB with Mongoose |
| Authentication | JWT, bcrypt, Google ID token verification |
| Image generation | Cloudflare Workers AI, FLUX.1-schnell |
| Credit purchase UI | Coinbase OnchainKit |

## Get Started

### Requirements

- Node.js 20.19 or later (or Node.js 22.12 or later) and npm
- A MongoDB connection string
- Cloudflare account ID and an API token with Workers AI access
- Google OAuth client ID for Google sign-in (optional for password-based accounts)

### Configure environment

Create `server/.env`:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<optional-options>
JWT_SECRET=replace-with-a-long-random-secret
CLOUDFLARE_ACCOUNT_ID=your-cloudflare-account-id
CLOUDFLARE_API_TOKEN=your-cloudflare-workers-ai-token
GOOGLE_CLIENT_ID=your-google-oauth-client-id
PORT=4000
```

The API connects to the `photogen` database by appending `/photogen` to `MONGODB_URI`. Use a MongoDB URI without a database name in its path.

Create `client/.env`:

```env
VITE_BACKEND_URL=http://localhost:4000
```

`VITE_BACKEND_URL` is a public API address, not a secret. Do not put credentials or private tokens in variables prefixed with `VITE_`.

### Install and run

Open two terminals from the repository root:

```bash
cd server
npm install
npm run server
```

```bash
cd client
npm install
npm run dev
```

Vite prints the local client URL, normally `http://localhost:5173`. The API listens on port `4000` unless `PORT` is set. For fuller setup details and operational notes, see the [development guide](docs/development.md).

## Documentation

- [System architecture](docs/architecture.md): components, data model, and request flows
- [API reference](docs/api-reference.md): endpoints, payloads, and authentication
- [Development guide](docs/development.md): environment setup, scripts, and deployment checklist

## Important Deployment Note

The current credit-purchase callback adds the selected plan's credits after the client receives a purchase success event. The API does not independently verify a payment receipt or transaction before adding credits. Treat this flow as a prototype: do not rely on it for real-value purchases until server-side payment verification and replay protection are implemented.

## Project Layout

```text
Sorcer/
├── brand/       Brand marks and app icons
├── client/      React application
├── docs/        System and developer documentation
└── server/      Express API and MongoDB models
```

## License

No license is currently included in this repository. All rights are reserved unless the repository owner specifies otherwise.