# Setup notes

1. Keep `index.html` at the repository root for GitHub Pages.
2. Enable Pages from `main` branch and `/ (root)`.
3. Confirm the static dashboard loads.
4. Choose a serverless backend/worker provider for OAuth callbacks, video transfer, and scheduled jobs.
5. Configure Google Drive, YouTube, and Meta developer apps and permissions.
6. Add credentials only to the backend provider's encrypted secrets.
7. Test with one non-sensitive video and one platform before enabling bulk publishing.

## Important platform considerations
- Instagram publishing generally requires an eligible Professional account and supported Meta API permissions.
- Facebook publishing requires Page access and appropriate permissions.
- YouTube API quota and upload policies apply.
- A 4,000-video bulk queue should be rate-limited, deduplicated, and tested gradually.
