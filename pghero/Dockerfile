#infra-k8s-base (monitoring/pghero)
# Not a plain retag: this one must be published with the Build On Demand workflow,
# since the default workflow pulls and retags and would skip the RUN layer.
FROM docker.io/ankane/pghero:v4.1.0

RUN set -ex && \
    apk upgrade --no-cache && \
    apk add --no-cache --virtual .build-deps build-base yaml-dev libpq-dev && \
    cd /app && \
    bundle update --conservative \
        aws-sdk-core bigdecimal erb google-protobuf json marcel pg psych puma websocket-driver && \
    bundle clean --force && \
    gem cleanup && \
    apk del --no-cache .build-deps && \
    rm -rf /var/cache/apk/* /usr/local/bundle/cache
