# Rickmate

Rickmate is a ride-sharing web application for VIT students. Users can post rides, find compatible rides, send and accept ride requests, chat with friends, receive notifications, and view ride history.

## Features

- Google Sign-In authentication
- Post rides with route, date, time, and strictness preferences
- Add companion details to a ride
- Match rides by route and travel time
- Send, accept, or reject ride requests
- Merge compatible rides with a maximum of four members
- Friends and one-to-one chat
- In-app notifications
- Ride cancellation and history
- Automatic completion of expired rides

## Tech Stack

- Node.js and Express
- Supabase
- Google Identity Services
- Bootstrap and Font Awesome
- Nodemailer (optional)
- Render

## Local Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Set these required variables:

```text
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-supabase-secret-key
```

The service-role key is server-only and must never be committed or exposed in frontend code.

### 3. Create the database schema

Open the Supabase SQL Editor and run [db.sql](db.sql).

The project also requires these Supabase tables not created by `db.sql`:

- `ride_requests`
- `notifications`

### 4. Run the application

```bash
npm start
```

Open `http://localhost:5000`.

For development with automatic restarts:

```bash
npm run dev
```

## Google OAuth Setup

1. Open Google Cloud Console.
2. Go to **APIs & Services → Credentials**.
3. Open or create an OAuth 2.0 **Web application** client.
4. Add the application origin under **Authorized JavaScript origins**:

```text
http://localhost:5000
https://your-service-name.onrender.com
```

The current frontend Google client ID is configured in [index.html](index.html). The server audience is configured in [index.js](index.js).

## Optional Email Notifications

Gmail integration is optional. If you do not want email notifications, leave these variables unset:

```text
GMAIL_USER=
GMAIL_PASS=
```

If enabled, use a Gmail address and an app password rather than the account password.

## Deploy to Render

### One-service deployment

The Express server serves both the frontend and API.

In Render:

1. Create a new **Web Service**.
2. Connect the GitHub repository.
3. Use these settings:

```text
Runtime: Node
Build command: npm install
Start command: npm start
Health check path: /health
```

4. Choose the instance tier you require.

### Required environment variables

```text
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-supabase-secret-key
```

### Optional environment variable

```text
ALLOWED_ORIGINS=https://your-service-name.onrender.com
```

`ALLOWED_ORIGINS` is optional when the frontend and API share the same origin. If set, use only the deployed Render origin without a trailing slash.

The repository also includes [render.yaml](render.yaml) for Blueprint deployment.

## After Deployment

Verify the server:

```text
https://your-service-name.onrender.com/health
```

The response should be:

```json
{"status":"ok"}
```

For Google Sign-In:

1. Add the deployed URL to the Google OAuth authorized JavaScript origins.
2. If the OAuth consent screen is in Testing mode, add the developer and test users to the test-users list.
3. Redeploy or restart Render after changing environment variables.

## API Health

The health endpoint is:

```text
GET /health
```

## Security

- Never commit `.env` or Supabase keys.
- Rotate a Supabase service-role key immediately if it is exposed.
- Restrict OAuth origins to trusted application domains.
- Add server-side authorization to user-sensitive routes before public production use.
- Apply Supabase Row Level Security policies for production database access.
