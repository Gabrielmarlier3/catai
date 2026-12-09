FROM golang:1.26-alpine@sha256:7092ef53ed1c692a612acc4547cd4f7779deff8936f5e12bd0da12e61fc06b95 AS collector
WORKDIR /src
COPY frontend/collector/ ./
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go test ./... \
 && touch /tmp/collector-passed

FROM golang:1.26-alpine@sha256:7092ef53ed1c692a612acc4547cd4f7779deff8936f5e12bd0da12e61fc06b95 AS landing
COPY frontend/site/index.html frontend/site/feedback.html /site/
RUN test -s /site/index.html \
 && test -s /site/feedback.html \
 && touch /tmp/landing-passed

FROM scratch AS verified
COPY --from=collector /tmp/collector-passed /checks/
COPY --from=landing /tmp/landing-passed /checks/
