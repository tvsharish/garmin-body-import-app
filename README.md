# Body Import (PWA)

Installable web app ("Add to Home Screen") that uploads a photo straight
into the `inbox/` folder of a companion private repo
(https://github.com/tvsharish/garmin-body-import), which runs a GitHub
Action to read the photo and push the reading to Garmin Connect.

This app is static and public - it holds no secrets and no personal data.
The GitHub token that lets it write to the private repo is entered once
by the user and stored only in that browser's `localStorage`.

Live at: https://tvsharish.github.io/garmin-body-import-app/
