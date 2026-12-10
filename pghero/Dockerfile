#infra-k8s-base (monitoring/pghero)
FROM docker.io/ankane/pghero:v4.1.0

RUN set -ex && \
    apk upgrade --no-cache && \
    apk add --no-cache --virtual .build-deps build-base yaml-dev libpq-dev && \
    cd /app && \
    bundle update --conservative \
        addressable aws-sdk-core bigdecimal erb google-protobuf json marcel pg psych puma rack \
        websocket-driver && \
    bundle clean --force && \
    gem cleanup && \
    apk del --no-cache .build-deps && \
    rm -rf /var/cache/apk/* /usr/local/bundle/cache
