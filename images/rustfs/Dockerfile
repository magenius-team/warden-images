ARG RUSTFS_VERSION
ARG RCLONE_VERSION

FROM rclone/rclone:${RCLONE_VERSION} AS rclone

FROM rustfs/rustfs:${RUSTFS_VERSION}

COPY --from=rclone /usr/local/bin/rclone /usr/local/bin/rclone
