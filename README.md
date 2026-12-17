gh auth token | helm registry login ghcr.io -u $GH_USER --password-stdin

mkdir -p deploy/base deploy/overlays/dev deploy/overlays/prod