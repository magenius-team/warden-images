ARG TRAEFIK_VERSION
ARG TRAEFIK_BASE_IMAGE=traefik:${TRAEFIK_VERSION}
FROM ${TRAEFIK_BASE_IMAGE}

COPY plugins/traefik-csp-merge /plugins-local/src/github.com/magenius-team/traefik-csp-merge
