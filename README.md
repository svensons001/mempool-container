# Mempool Docker deployment template

A small, neutral Compose wrapper for self-hosting the Mempool visualizer with a MariaDB database. It is based on the deployment pattern used for a local instance and intentionally excludes its runtime data and private configuration.

## Upstream and licensing

- Mempool application: [mempool/mempool](https://github.com/mempool/mempool), published by the Mempool Open Source Project under **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**. This repository does not redistribute or relicense that application.
- This repository's original deployment-template files are Copyright (c) Sven Hotzkow and licensed under the PolyForm Noncommercial License 1.0.0 in [`LICENSE`](LICENSE).
- Container images (`mempool/frontend`, `mempool/backend`, MariaDB) remain governed by their respective publishers' terms.

## What is included

- Compose services for Mempool frontend, backend, and MariaDB.
- Environment-variable examples without real credentials.
- Optional LND read-only integration shown as commented bind mounts.
- Connections to an existing external Docker network and existing Bitcoin/Electrum services.

No node, channel, wallet, database, cache, certificate, macaroon, or production secret is included.

## Quick start

1. Ensure an existing Docker network can reach your Bitcoin RPC/ZMQ and Electrum server; adjust the service names and ports in `.env` as needed.
2. Copy `.env.example` to `.env` and replace every `replace_me` value with unique credentials.
3. Create writable `data/` and `mysql/data/` directories with ownership matching UID/GID `1000:1000`.
4. Review the bind address before exposing the frontend. The default binds to loopback.
5. Start with `docker compose up -d`.

The Compose file expects the external network named `bitcoin` by default. Change `DOCKER_NETWORK` if your network uses another name. LND integration is disabled by default; enable it only after configuring the read-only credential paths and the relevant Compose mounts.

## Notes

This is a deployment template, not an official Mempool project. Review upstream documentation for current image tags, configuration options, and upgrade guidance before production use.
