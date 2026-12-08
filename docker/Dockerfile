# Keep the platform index pinned; Dependabot updates the tag and digest together.
FROM mcr.microsoft.com/dotnet/aspnet:11.0.0-alpine3.24@sha256:d39b72ad1534fa0faf52b488bffb0762df7ba269d120f0338713d4dda2a41bf5 AS dotnet-runtime

FROM ghcr.io/linuxserver/baseimage-alpine:3.24@sha256:7315b19a32460a84b4474993ef33065483ffec792fbc70dbe12eab918aa2bbf4

COPY --from=dotnet-runtime /usr/share/dotnet /usr/share/dotnet

ARG TARGETPLATFORM

ENV DOTNET_ROOT=/usr/share/dotnet \
    PATH="/usr/share/dotnet:${PATH}" \
    XDG_CONFIG_HOME="/config/xdg" \
    COMPlus_EnableDiagnostics=0 \
    TMPDIR=/run/readarr-temp

ENV PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium-headless-shell

RUN apk add -U --upgrade --no-cache \
    busybox \
    musl \
    musl-utils \
    ffmpeg \
    chromium-headless-shell \
    icu-libs \
    icu-data-full \
    sqlite-libs \
    xmlstarlet

RUN test -x /usr/share/dotnet/dotnet && \
    test -d /usr/share/dotnet/shared/Microsoft.NETCore.App/11.0.0 && \
    test -d /usr/share/dotnet/shared/Microsoft.AspNetCore.App/11.0.0

ARG GIT_BRANCH
ARG COMMIT_HASH
ARG BUILD_DATE
ARG IMAGE_VERSION=unknown
ARG IMAGE_FLAVOR=unknown
ARG METADATA_URL=https://api.bookinfo.pro
ARG HARDCOVER

LABEL maintainer="pennydreadful" \
    org.opencontainers.image.version=${IMAGE_VERSION} \
    org.opencontainers.image.revision=${COMMIT_HASH} \
    org.opencontainers.image.ref.name=${GIT_BRANCH} \
    com.snapetech.bookshelf.flavor=${IMAGE_FLAVOR} \
    com.snapetech.bookshelf.image-tag=${IMAGE_FLAVOR}-v${IMAGE_VERSION}

ENV METADATA_URL=${METADATA_URL}
ENV HARDCOVER=${HARDCOVER}
ENV BOOKSHELF_IMAGE_VERSION=${IMAGE_VERSION} \
    BOOKSHELF_IMAGE_REVISION=${COMMIT_HASH} \
    BOOKSHELF_IMAGE_REF=${GIT_BRANCH} \
    BOOKSHELF_IMAGE_FLAVOR=${IMAGE_FLAVOR} \
    BOOKSHELF_IMAGE_TAG=${IMAGE_FLAVOR}-v${IMAGE_VERSION} \
    BOOKSHELF_IMAGE_BUILD_DATE=${BUILD_DATE} \
    BOOKSHELF_CONTAINER=true

RUN mkdir -p /app/readarr

RUN --mount=type=bind,source=_output,target=_output \
    case "$TARGETPLATFORM" in \
    "linux/amd64") cp -r /_output/net11.0/linux-musl-x64 /app/readarr/bin ;; \
    "linux/arm64") cp -r /_output/net11.0/linux-musl-arm64 /app/readarr/bin ;; \
    "darwin/amd64") cp -r /_output/net11.0/osx-x64 /app/readarr/bin ;; \
    "darwin/arm64") cp -r /_output/net11.0/osx-arm64 /app/readarr/bin ;; \
    "windows/amd64") cp -r /_output/net11.0/win-x64 /app/readarr/bin ;; \
    *) echo "Unknown platform: $TARGETPLATFORM" && exit 1 ;; \
    esac; \
    cp -r /_output/UI /app/readarr/bin/UI

RUN chmod -R a+rX /app/readarr && \
    chmod a+x /app/readarr/bin/Readarr && \
    test -x /app/readarr/bin/Readarr && \
    test -s /app/readarr/bin/UI/index.html && \
    test -n "$(find /app/readarr/bin/UI -type f -name '*.js' -print -quit)" && \
    test -n "$(find /app/readarr/bin/UI -type f -name '*.css' -print -quit)"

RUN printf 'UpdateMethod=docker\nBranch=%s\nPackageVersion=%s\nPackageAuthor=pennydreadful\nReleaseVersion=%s\n' \
        "${GIT_BRANCH}" "${COMMIT_HASH}" "${IMAGE_VERSION}" > /app/readarr/package_info && \
    printf 'version: %s\nBuild-date: %s\n' "${COMMIT_HASH}" "${BUILD_DATE}" > /build_version

# copy local files
COPY docker/root/ /

# ports and volumes
EXPOSE 8787

VOLUME /config

HEALTHCHECK --interval=30s --timeout=5s --start-period=2m --retries=5 \
    CMD curl --fail --silent --max-time 5 http://127.0.0.1:8787/ping | jq -e '.status == "OK"' >/dev/null || exit 1
