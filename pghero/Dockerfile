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
# json and psych ship inside Ruby as default gems, so bundle update installs the new
# versions beside the old files and cannot remove them. Scanners read the old gemspec.
    specdir=$(ruby -e 'print Gem.default_specifications_dir') && \
    rubylibdir=$(ruby -e 'print RbConfig::CONFIG["rubylibdir"]') && \
    archdir=$(ruby -e 'print RbConfig::CONFIG["archdir"]') && \
    gemdir=$(gem env gemdir) && \
    for g in json psych; do \
        if ls "$gemdir"/specifications/$g-*.gemspec >/dev/null 2>&1; then \
            rm -rf "$specdir"/$g-*.gemspec "$rubylibdir"/$g.rb "$rubylibdir"/$g \
                   "$archdir"/$g.so "$archdir"/$g; \
        fi; \
    done && \
    apk del --no-cache .build-deps && \
    rm -rf /var/cache/apk/* /usr/local/bundle/cache
