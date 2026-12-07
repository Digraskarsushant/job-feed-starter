# job-feed-starter (practice repo for a hiring task)

A small Python job feed. `jobfeed/feed.py` cleans `data/jobs.json` (325 fictional posts) into a fresher-only feed.

**Live Demo:** https://digraskarsushant.github.io/job-feed-starter/

## Run locally
- Tests: `python -m pytest -q`
- API + UI server: `python -m uvicorn app:app --reload`
- Endpoint: `GET /jobs?city=Pune&q=analyst`
