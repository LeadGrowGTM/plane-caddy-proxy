# ponytail: thin wrapper so Railway BUILDS the admin app instead of pulling it directly —
# Railway's direct image-deploy path rejects makeplane/plane-admin:stable with no logs,
# but its build path pulls the same image fine. Bump the tag here to upgrade Plane's admin.
FROM makeplane/plane-admin:stable
# ponytail: forces BuildKit to re-export a fresh image (new digest + standard manifest);
# a bare FROM passes the base through unchanged, and Railway's runtime rejects that exact digest.
LABEL com.leadgrow.railway-wrap="plane-admin-v1.3.1"
