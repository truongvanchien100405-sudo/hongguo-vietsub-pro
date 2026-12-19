HONGGUO PRO | TV CHIẾN TD
Responsive frontend package

- index.html: responsive interface for desktop, tablet and mobile.
- Top phim: loads real ranking data from GET /api/hongguo/top (no mock titles).
- Search: GET /api/hongguo/search?q=
- Episodes: GET /api/hongguo/episodes?id=
- Selected-episode downloads: requires backend episode objects to include a direct authorized downloadUrl, download_url, or url.
- VietSub jobs: POST /api/vietsub/jobs
- Job status: GET /api/vietsub/jobs/{id}

IMPORTANT:
Set API_BASE in index.html to your deployed backend URL.
The frontend does not invent movie or download data. The backend must provide authorized sources and direct downloadable files.
GitHub Pages can host this frontend but cannot run the video-processing server.
