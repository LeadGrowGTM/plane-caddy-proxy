# ponytail: thin wrapper so Railway BUILDS the frontend instead of pulling it directly —
# Railway's direct image-deploy path rejects makeplane/plane-frontend:stable with no logs,
# but its build path pulls the same image fine. Bump the tag here to upgrade Plane's web UI.
FROM makeplane/plane-frontend:stable
# ponytail: forces BuildKit to re-export a fresh image (new digest + standard manifest);
# a bare FROM passes the base through unchanged, and Railway's runtime rejects that exact digest.
LABEL com.leadgrow.railway-wrap="plane-frontend-v1.3.1"
