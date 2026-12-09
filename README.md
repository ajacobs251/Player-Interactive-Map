# Oberrion · Deferune Atlas (player edition)

An interactive map of Oberrion for the Deferune campaign. It is one self-contained page (`index.html`) with the map, portraits and journal built in. It contains player-safe content only.

## Put it online with GitHub + Netlify

1. On GitHub, create a new repository (for example `oberrion-atlas`). Private or public both work with Netlify.
2. Upload the files in this folder (`index.html`, `netlify.toml`, `README.md`) using **Add file > Upload files**, then **Commit changes**.
3. In Netlify, choose **Add new project > Import an existing project > GitHub**, then pick the repository.
4. Leave the build command empty and the publish directory as `.` (the `netlify.toml` already sets this). Click **Deploy**.
5. Share the `https://<your-site>.netlify.app` link with your players. No sign-in is needed to view it.

## Updating the map later

Replace `index.html` in the repository with the new version and commit. Netlify redeploys automatically.
