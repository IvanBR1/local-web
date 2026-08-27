ARG NODE_IMAGE=node:24-bookworm-slim
FROM ${NODE_IMAGE}

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        git \
        python3 \
    && rm -rf /var/lib/apt/lists/* \
    && corepack enable

WORKDIR /workspace

EXPOSE 3000 4173 5173

CMD ["npm", "run", "dev"]

