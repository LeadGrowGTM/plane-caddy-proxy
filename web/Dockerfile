# Build wrapper: lets Railway auto-deploy Plane's web UI from this repo on git push.
# The v1.3.1 frontend is a static nginx image that starts via its own entrypoint, so the
# Railway service must have NO startCommand override (the old template's `node web/server.js`
# is stale and fails on nginx). Bump the tag here to upgrade the web UI.
FROM makeplane/plane-frontend:stable
LABEL com.leadgrow.railway-wrap="plane-frontend-v1.3.1"
