# Backend modules

These files are integration stubs only. They are not a running backend and do not publish content yet.

Recommended future responsibilities:
- `google-drive.js`: list and retrieve eligible Drive video files using server-side OAuth.
- `youtube.js`: upload videos using the YouTube Data API.
- `instagram.js`: publish eligible media using the Meta Graph API and supported Instagram publishing flow.
- `facebook.js`: publish videos to an authorized Facebook Page using the Meta Graph API.
- `scheduler.js`: select due jobs, enforce daily limits, and record outcomes.

Implement these in a serverless runtime or worker. Store OAuth tokens and secrets in that runtime's secret manager, never in this repository or browser JavaScript.
