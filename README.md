# NovaCap AI — YouTube Caption AI

A Next.js app that turns any YouTube video into a structured summary using
Google Gemini Flash. Paste a URL and get three key takeaways plus a detailed
Markdown breakdown.

**Live:** [youtube-caption-ai.vercel.app](https://youtube-caption-ai.vercel.app)

## How it works

1. **Cache check** — summaries are stored in TiDB (MySQL-compatible) and
   returned instantly for repeat requests.
2. **Transcript extraction** — fetches captions with
   [`youtube-transcript-api-js`](https://www.npmjs.com/package/youtube-transcript-api-js),
   with an optional ScrapingBee fallback when `PROXY_API_KEY` is set.
3. **Summarization** — sends the transcript to Gemini 2.5 Flash with a prompt
   for 3 key takeaways and a 5-bullet breakdown.
4. **Audio fallback** — when captions are unavailable, downloads the audio with
   `yt-dlp` and asks Gemini to summarize it directly.
5. **Persistence** — stores the video, transcript and summary in the `videos`
   table (created automatically on first request).

## Stack

- **Web:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS
- **AI:** Google Gemini (`@google/generative-ai`)
- **Data:** TiDB Cloud / MySQL via `mysql2`
- **Media:** `youtube-transcript-api-js`, ScrapingBee, `yt-dlp`

## Local setup

### Prerequisites

- Node.js 20+
- A [Google AI Studio](https://aistudio.google.com/) API key for Gemini
- A TiDB Cloud database (or any MySQL-compatible server)
- `yt-dlp` on your `PATH` for captions-free videos

### Configure environment

Copy `.env.example` to `.env.local` and fill in the values:

```bash
cp .env.example .env.local
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Gemini API key used for summaries |
| `TIDB_HOST` | Yes | TiDB / MySQL host |
| `TIDB_PORT` | No | Defaults to `4000` |
| `TIDB_USER` | Yes | Database user |
| `TIDB_PASSWORD` | Yes | Database password |
| `TIDB_DATABASE` | Yes | Database name |
| `TIDB_SSL_CA` | No | Path to a CA certificate for TLS |
| `PROXY_API_KEY` | No | ScrapingBee API key for transcript fallback |

### Run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), paste a YouTube URL and
click **Summarize**.

### Production

```bash
npm run build
npm start
```

## API

`POST /api/summarize`

Request:

```json
{ "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ" }
```

Response:

```json
{ "summary": "### Key Takeaways\n...", "cached": false }
```

## Notes

- Summaries are cached per YouTube video ID.
- If Gemini returns a 503, the UI reports a temporary service error rather than
  showing an empty summary.
- The audio fallback requires `yt-dlp` to be installed on the server.
