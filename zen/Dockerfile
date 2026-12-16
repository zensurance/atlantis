# Upstream Atlantis v0.42.0, the image production runs, with only the atlantis
# binary replaced by this branch's build. The v0.42.0 Dockerfile no longer
# builds because Debian has dropped the package versions it pins.
#
# Build from the repository root:
#   CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath \
#     -ldflags "-s -w -X 'main.version=<tag>' -X 'main.commit=<sha>' -X 'main.date=<date>'" \
#     -o zen/atlantis .
#   docker buildx build zen --platform linux/amd64 --provenance=false --sbom=false \
#     -t 227289699612.dkr.ecr.us-east-1.amazonaws.com/atlantis:<tag> --push
FROM ghcr.io/runatlantis/atlantis@sha256:a8873d7281491407249ffbd9d0f55fc5829f6ab7f7152643da05857c32f606a9
COPY --chown=root:root --chmod=0755 atlantis /usr/local/bin/atlantis
