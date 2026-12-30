FROM docker.io/debian:13-slim

COPY --from=ghcr.io/jdx/mise:2026.10.13 /usr/local/bin/mise /usr/local/bin/mise

RUN apt-get update \
    && apt-get -y --no-install-recommends install ca-certificates libatomic1 \
    && rm -rf /var/lib/apt/lists/*

ENV MISE_DATA_DIR="/mise"
ENV MISE_CONFIG_DIR="/mise"
ENV MISE_CACHE_DIR="/mise/cache"
ENV PATH="/mise/shims:$PATH"

WORKDIR /app

# Copy Mise configuration.
COPY mise.toml ./

# Trust configuration and install Node.js and pnpm.
RUN mise trust && mise install

# Copy dependency manifests before installing dependencies.
COPY package.json ./

# If an app-local pnpm lockfile exists, copy it here too:
COPY pnpm-lock.yaml ./

# Install dependencies.
RUN mise run setup

# Copy the remaining application files.
COPY . .

# Build the static Next.js application.
RUN mise exec -- pnpm run build

CMD ["mise", "exec", "--", "pnpx", "serve", "out"]
