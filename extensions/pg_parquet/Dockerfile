# syntax=docker/dockerfile:1
ARG PG_MAJOR=17
ARG PG_TAG=${PG_MAJOR}
ARG LAYOUT=classic
ARG EXT_VERSION=v0.6.2

# pg_parquet pins pgrx =0.19.3. 0.19.5 is the final 0.19 patch release: it
# carries the composite-datum version check (CVE-2026-6460; pg_parquet reads
# composite rows through PgHeapTuple) and bindings for the PG 19.0 release.
ARG PGRX_VERSION=0.19.5

FROM postgres:${PG_TAG} AS base
RUN find /usr/lib -name '*.so*' \( -type f -o -type l \) 2>/dev/null \
    | sed 's|.*/||' | sort -u > /tmp/base-libs.txt

# Stage 1: Rust toolchain + cargo-pgrx + sources (PG-independent, cached
# across PG versions). Same Debian release as the postgres base image.
FROM debian:trixie AS rust-builder
ARG EXT_VERSION
ARG PGRX_VERSION
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    build-essential git ca-certificates curl pkg-config libssl-dev

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --profile minimal --default-toolchain stable --no-modify-path

RUN --mount=type=cache,target=/usr/local/cargo/registry \
    cargo install cargo-pgrx --version "${PGRX_VERSION}" --locked

RUN git clone --branch ${EXT_VERSION} --depth 1 \
    https://github.com/CrunchyData/pg_parquet.git /tmp/ext

WORKDIR /tmp/ext
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    sed -i -E 's/^(pgrx(-tests)? = )"=[0-9.]+"/\1"='"${PGRX_VERSION}"'"/' Cargo.toml \
    && grep -qx "pgrx = \"=${PGRX_VERSION}\"" Cargo.toml \
    && cargo update -p pgrx -p pgrx-tests

# Stage 2: Build extension (PG-specific) against the runtime base image's headers
FROM postgres:${PG_TAG} AS builder
ARG PG_MAJOR
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates pkg-config cmake clang libclang-dev \
    libssl-dev libicu-dev patchelf \
    postgresql-server-dev-${PG_MAJOR}

COPY --from=rust-builder /usr/local/cargo /usr/local/cargo
COPY --from=rust-builder /usr/local/rustup /usr/local/rustup
COPY --from=rust-builder /tmp/ext /tmp/ext

WORKDIR /tmp/ext

RUN --mount=type=cache,target=/usr/local/cargo/registry \
    cargo pgrx init "--pg${PG_MAJOR}=$(which pg_config)" \
    && cargo pgrx package --pg-config "$(which pg_config)" \
        --no-default-features --features "pg${PG_MAJOR}" \
    && mkdir -p /output \
    && cp -a target/release/pg_parquet-pg${PG_MAJOR}/* /output/ \
    && find /output -name '*.so' -exec strip --strip-unneeded {} \;

# Bundle every runtime shared library not in the base postgres image so the
# layer is self-contained. pg_parquet statically links its TLS (rustls +
# aws-lc) and compression crates, so today this is a no-op, but it keeps the
# layer correct if a future release links a system library.
COPY --from=base /tmp/base-libs.txt /tmp/base-libs.txt
RUN set -eux; \
    PG=${PG_MAJOR}; \
    find /output/usr/lib/postgresql/${PG}/lib -name '*.so' -exec ldd {} + 2>/dev/null \
        | awk '/=>/ && /\// {print $3}' | sort -u > /tmp/all-deps.txt; \
    while IFS= read -r lib; do \
        soname="$(basename "$lib")"; \
        if grep -qxF "$soname" /tmp/base-libs.txt 2>/dev/null; then \
            continue; \
        fi; \
        dest="$(echo "$lib" | sed 's|^/lib/|/usr/lib/|')"; \
        mkdir -p "/output$(dirname "$dest")"; \
        cp -aL "$lib" "/output$dest"; \
    done < /tmp/all-deps.txt; \
    find /output -name '*.so*' -type f -exec strip --strip-unneeded {} \; 2>/dev/null || true

# --- Layout selection ---
# Classic (PG 17): relocate bundled deps into an extension-private directory,
# mangle their sonames, and point RUNPATH at it via $ORIGIN. A no-op beyond
# setting RUNPATH while nothing is bundled.
FROM builder AS classic-relocate
ARG PG_MAJOR
RUN set -eux; \
    PG=${PG_MAJOR}; \
    EXT=pg_parquet; \
    LIBDIR="/output/usr/lib/postgresql/${PG}/lib"; \
    DEPS_DIR="${LIBDIR}/${EXT}-deps"; \
    tag="pglx_${EXT}_"; \
    mkdir -p "$DEPS_DIR"; \
    find /output/usr/lib -path '/output/usr/lib/postgresql' -prune -o \
        -name '*.so*' \( -type f -o -type l \) -print \
        | while IFS= read -r lib; do mv "$lib" "$DEPS_DIR/"; done; \
    find "$DEPS_DIR" -type l -delete 2>/dev/null || true; \
    for dep in "$DEPS_DIR"/*.so*; do \
        [ -f "$dep" ] || continue; \
        soname="$(patchelf --print-soname "$dep" 2>/dev/null || true)"; \
        [ -n "$soname" ] || soname="$(basename "$dep")"; \
        patchelf --set-soname "${tag}${soname}" "$dep"; \
        mv "$dep" "$DEPS_DIR/${tag}${soname}"; \
    done; \
    for obj in "$LIBDIR"/*.so* "$DEPS_DIR"/*.so*; do \
        [ -f "$obj" ] || continue; \
        for need in $(patchelf --print-needed "$obj" 2>/dev/null); do \
            case "$need" in "${tag}"*) continue ;; esac; \
            if [ -f "$DEPS_DIR/${tag}${need}" ]; then \
                patchelf --replace-needed "$need" "${tag}${need}" "$obj"; \
            fi; \
        done; \
    done; \
    for so in "$LIBDIR"/*.so*; do \
        [ -f "$so" ] || continue; \
        patchelf --set-rpath "\$ORIGIN:\$ORIGIN/${EXT}-deps" "$so"; \
    done; \
    for dep in "$DEPS_DIR"/*.so*; do \
        [ -f "$dep" ] || continue; \
        patchelf --set-rpath '$ORIGIN' "$dep"; \
    done; \
    rmdir "$DEPS_DIR" 2>/dev/null || true; \
    find /output/usr/lib -type d -empty -delete 2>/dev/null || true

FROM scratch AS classic
COPY --from=classic-relocate /output/ /

# Isolated: flat /lib/ + /share/extension/ layout (PG 18+, CNPG-compatible).
# Every ELF object resolves its own bundled deps via $ORIGIN RUNPATH, with
# per-extension mangled sonames -- never through a global ld.so cache.
FROM builder AS normalizer
ARG PG_MAJOR
RUN set -eux; \
    PG=${PG_MAJOR}; \
    tag="pglx_pg_parquet_"; \
    mkdir -p /isolated/lib /isolated/share/extension; \
    find /output/usr/lib/postgresql/${PG}/lib -maxdepth 1 -type f \
        -exec cp -a {} /isolated/lib/ \; ; \
    cp -a /output/usr/share/postgresql/${PG}/extension/* /isolated/share/extension/; \
    : > /tmp/bundled.txt; \
    find /output/usr/lib -name '*.so*' ! -path '*/postgresql/*' \
        \( -type f -o -type l \) 2>/dev/null | while IFS= read -r f; do \
        cp -a "$f" /isolated/lib/ && basename "$f" >> /tmp/bundled.txt; \
    done; \
    if [ -s /tmp/bundled.txt ]; then \
        sort -u /tmp/bundled.txt > /tmp/bundled-u.txt; \
        while IFS= read -r name; do \
            [ -L "/isolated/lib/$name" ] && rm -f "/isolated/lib/$name" || true; \
        done < /tmp/bundled-u.txt; \
        while IFS= read -r name; do \
            dep="/isolated/lib/$name"; \
            [ -f "$dep" ] || continue; \
            soname="$(patchelf --print-soname "$dep" 2>/dev/null || true)"; \
            [ -n "$soname" ] || soname="$name"; \
            patchelf --set-soname "${tag}${soname}" "$dep"; \
            mv "$dep" "/isolated/lib/${tag}${soname}"; \
        done < /tmp/bundled-u.txt; \
        for obj in /isolated/lib/*.so*; do \
            [ -f "$obj" ] || continue; \
            for need in $(patchelf --print-needed "$obj" 2>/dev/null); do \
                case "$need" in "${tag}"*) continue ;; esac; \
                if [ -f "/isolated/lib/${tag}${need}" ]; then \
                    patchelf --replace-needed "$need" "${tag}${need}" "$obj"; \
                fi; \
            done; \
        done; \
    fi; \
    for obj in /isolated/lib/*.so*; do \
        [ -f "$obj" ] || continue; \
        patchelf --set-rpath '$ORIGIN' "$obj"; \
    done

FROM scratch AS isolated
COPY --from=normalizer /isolated/ /

FROM ${LAYOUT}
