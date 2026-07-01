# Build wrapper: lets Railway auto-deploy Plane's admin panel from this repo on git push.
# The v1.3.1 admin is a static nginx image that starts via its own entrypoint, so the
# Railway service must have NO startCommand override (the old template's `node admin/server.js`
# is stale and fails on nginx). Bump the tag here to upgrade the admin panel.
FROM makeplane/plane-admin:stable
LABEL com.leadgrow.railway-wrap="plane-admin-v1.3.1"
