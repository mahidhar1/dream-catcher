# Dream Catcher

Dream Catcher is a full-stack dream journal. Users can record a dream, receive an AI-generated interpretation, and revisit or delete saved entries.

## Features

- Create dream entries with AI-generated interpretations
- View entries in reverse chronological order, expand long interpretations, and delete entries
- Persist entries in PostgreSQL
- Validate dream text (required, trimmed, and limited to 5,000 characters)
- Check application and database availability through a health endpoint
- Responsive frontend built with HTML, CSS, and vanilla JavaScript

## Tech Stack

- **Backend:** Node.js, Express
- **Database:** PostgreSQL (`pg`)
- **Frontend:** HTML, CSS, vanilla JavaScript
- **AI:** OpenAI Chat Completions API by default; Google Gemini integration is also included
- **Deployment:** Render

## Project Structure

```text
.
├── config/
│   ├── database-init.js   # Creates the dreams table if it does not exist
│   └── database.js        # PostgreSQL connection pool
├── public/
│   ├── app.js             # Frontend behavior and API calls
│   ├── index.html
│   ├── styles.css
│   └── dream-logo.png
├── routes/
│   └── dreams.js          # Dream REST API
├── utils/
│   ├── ai-openai.js       # Active OpenAI integration
│   ├── ai-gemini.js       # Alternative Gemini integration
│   └── validateText.js    # Dream text validation
├── server.js
└── package.json
```

## Prerequisites

- Node.js and npm
- A PostgreSQL database
- An OpenAI API key (or a Gemini API key if you switch providers)

## Run Locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Set the required environment variables in your terminal. For PowerShell:

   ```powershell
   $env:DATABASE_URL = "postgresql://USER:PASSWORD@HOST:5432/DATABASE"
   $env:OPENAI_API_KEY = "your-openai-api-key"
   ```

   `DATABASE_URL` should be the connection string for your PostgreSQL database. The current connection pool enables SSL, so use a database endpoint that supports SSL.

   Optional:

   ```powershell
   $env:PORT = "3001"
   $env:OPENAI_MODEL = "gpt-4o-mini"
   ```

   The server defaults to port `3001` and the OpenAI integration defaults to `gpt-4o-mini`. The app reads environment variables directly; it does not load a `.env` file.

3. Start the server:

   ```bash
   npm start
   ```

   For development with automatic restarts:

   ```bash
   npm run dev
   ```

   Open `http://localhost:3001` (or the configured `PORT`). On startup, the app creates the `dreams` table if needed.

## AI Provider

OpenAI is the active provider, selected in `routes/dreams.js`. To use Gemini instead, change the import there from `../utils/ai-openai.js` to `../utils/ai-gemini.js`, then set the Gemini environment variables:

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
$env:GEMINI_MODEL = "gemini-2.5-flash"
```

`GEMINI_MODEL` is optional; the Gemini integration defaults to `gemini-2.5-flash`.

## API

All dream endpoints are prefixed with `/api/dreams`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/dreams` | List dreams, newest first |
| `GET` | `/api/dreams/:id` | Get one dream |
| `POST` | `/api/dreams` | Generate an interpretation and save a dream |
| `DELETE` | `/api/dreams/:id` | Delete a dream |
| `GET` | `/health` | Check server and database health |

`server.js` also currently defines a temporary `GET /shutdown` route that sends the process a `SIGTERM`. Remove or disable this route before using the app in production; it is intended only for shutdown testing.

Example request:

```json
{
  "dream_text": "I was walking through a forest under a bright moon."
}
```

The `POST` endpoint returns the created dream with its interpretation. It responds with `400` for invalid dream text and `503` if the AI service is unavailable. The health endpoint returns the app status, database connection status, and process uptime; it returns HTTP `503` if the database check fails.

## Deploy to Render

1. Push the project to a Git repository and create a Render **Web Service** connected to it.
2. Set the service runtime to **Node**, the build command to `npm install`, and the start command to `npm start`.
3. Create or choose a PostgreSQL database whose connection string is reachable by the web service.
4. Add these environment variables in the Render service settings:
   - `DATABASE_URL`: PostgreSQL connection string
   - `OPENAI_API_KEY`: OpenAI API key
   - `NODE_ENV`: `production` (enables Helmet security headers)
   - `OPENAI_MODEL`: optional; defaults to `gpt-4o-mini`
5. Deploy the service and check `https://YOUR-SERVICE.onrender.com/health`. A healthy response reports `"status": "ok"` and `"db": "connected"`.

The application uses a PostgreSQL database rather than a local SQLite file, so saved entries are stored in the configured database. Ensure the database plan and retention settings meet your persistence needs.

## License

MIT
