# API Reference

The API base URL is the value of `VITE_BACKEND_URL` (for example, `http://localhost:4000`). Responses use JSON unless an endpoint returns an image embedded as a data URL. The current API generally reports application errors in a JSON `success: false` response; clients should check this field rather than relying only on HTTP status codes.

Authenticated endpoints require the JWT in the `token` request header:

```http
token: <jwt>
```

The API does not currently require the `Bearer` prefix.

## Health and runtime configuration

### `GET /`

Returns a plain-text `API Working` response when the server is available.

### `GET /api/config`

Returns public client configuration. Currently used to provide the Google OAuth client ID at runtime.

```json
{
  "googleClientId": "your-google-client-id"
}
```

## User endpoints

### `POST /api/user/register`

Creates a password-based account.

Request:

```json
{
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "password": "a-password"
}
```

Success response includes `success`, `token`, and `user` (`name` and `_id`). New users start with 5 credits. Missing fields or database errors return `success: false` with a `message`.

### `POST /api/user/login`

Authenticates a password-based account.

Request:

```json
{
  "email": "ada@example.com",
  "password": "a-password"
}
```

Success response includes `success`, `token`, and `user`. Invalid credentials return `success: false` with a `message`.

### `POST /api/user/google-auth`

Verifies a Google ID token and creates or finds the corresponding account.

Request:

```json
{
  "credential": "<google-id-token>"
}
```

Success response includes `success`, `token`, and `user`. This endpoint requires `GOOGLE_CLIENT_ID` to be configured on the server.

### `GET /api/user/credits`

Requires authentication. Returns the current credit balance and basic user details.

```json
{
  "success": true,
  "credits": 5,
  "user": {
    "name": "Ada Lovelace",
    "_id": "..."
  }
}
```

### `POST /api/user/add-credits`

Requires authentication. Adds the number of credits in the request body.

Request:

```json
{
  "credits": 100
}
```

Success response includes `success`, `message`, and the updated `credits` balance. **Security:** the endpoint currently does not verify payment or constrain the requested amount; do not expose this as production payment fulfillment.

## Image endpoints

### `POST /api/image/generate-image`

Requires authentication and a positive credit balance. Generates an image with Cloudflare Workers AI and deducts one credit after a successful provider response.

Request:

```json
{
  "prompt": "A glass greenhouse on a rainy evening"
}
```

Success response includes `success`, `message`, `creditBalance`, and `resultImage`. `resultImage` is a `data:image/jpeg;base64,...` data URL.

Common application-level failures include a missing prompt, invalid user, no credit balance, and an image-provider error. The current implementation returns these as JSON with `success: false`.