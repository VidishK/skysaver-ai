# SkySaver AI

A travel-recovery agent: you save a trip once, and when a flight is cancelled the app searches for replacement flights and shows how each option would affect later hotels, ground transport, and meetings.

The current UI is a multi-page frontend in `frontend/`, served by a FastAPI app in `api.py`. An earlier Streamlit app (`app.py`) is still in the repo as a fallback. Built with Gemini (Vertex AI), MongoDB, and the official MongoDB MCP server.

## What it does

- **Plan a trip.** Sign up, then use the planning wizard (airports, dates, travelers, stay, ground transport, meetings). The trip is stored in MongoDB.
- **Track and edit legs.** The dashboard shows the itinerary. You can search flights (SerpAPI Google Flights), follow airline or hotel booking links, and record a booking after you pay on the airline's site.
- **Disruption recovery.** A "simulate cancellation" control marks a flight cancelled (a production deployment would poll a flight-status API). The app then searches live alternatives and builds a cascade preview: whether the hotel check-in, transport, meeting buffer, and later flights still work.
- **Confirmation upload.** After you book a replacement, you can upload a confirmation PDF or image. Gemini Vision reads fields such as PNR, flight number, and dates so you can save them back to the trip.
- **Chat.** The dashboard chat asks Gemini about the current trip. On each turn, trip data is read through a MongoDB MCP server (`mcp_bridge.py`), not only through direct database calls.
- **Exports.** You can download the trip as an `.ics` calendar file or as JSON.

Preferences toggles and some settings still store locally in the browser and are not posted to the backend yet.

## Run locally

You need Python 3, a MongoDB Atlas (or local) database, and Google Cloud credentials that can call Vertex AI.

1. Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Create a `.env` in the project root with at least:

```bash
MONGO_URI=your-mongodb-connection-string
SERPAPI_KEY=your-serpapi-key
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GOOGLE_CLOUD_LOCATION=us-central1
```

Gemini is called through Vertex AI using Application Default Credentials (`gcloud auth application-default login`). An optional `CORS_EXTRA_ORIGIN` can be set if the UI is hosted on another origin.

3. Check the connections, then start the API (it also serves the frontend):

```bash
python test_setup.py
uvicorn api:app --reload --port 8000
```

Open http://127.0.0.1:8000. Sign up, plan a trip, then use "simulate cancellation" on the dashboard to walk through recovery. `GET /api/health` is the health endpoint.

The MCP chat path also needs Node.js, because `mcp_bridge.py` starts the official `mongodb-mcp-server` as a subprocess.

## Deploy

[DEPLOY.md](DEPLOY.md) describes a Cloud Run deploy: build from this repo, attach `MONGO_URI` and `SERPAPI_KEY` as Secret Manager secrets, and set `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION`. Atlas must allow the Cloud Run egress IPs (or `0.0.0.0/0`). There is a Dockerfile for that path.

```bash
uvicorn api:app --host 0.0.0.0 --port ${PORT:-8080}
```

## Useful modules

| File | Role |
| --- | --- |
| `api.py` | HTTP API and static frontend |
| `mongo_helpers.py` | Users, sessions, and trips in MongoDB |
| `mcp_bridge.py` | MongoDB MCP server bridge used by chat |
| `chatbot.py` | Gemini chat over the current trip |
| `flight_search.py` | SerpAPI Google Flights search |
| `cascade.py` | Knock-on effects of a replacement flight |
| `confirmation_scanner.py` | Gemini Vision OCR for confirmations |
| `deep_links.py` | Airline, Google Flights, hotel, and ride links |
| `PROJECT_SUMMARY.md` | Longer product and architecture notes |

## License

MIT
