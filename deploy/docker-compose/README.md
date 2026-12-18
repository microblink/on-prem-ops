# Docker Compose reference

A runnable Docker Compose deployment of the Microblink on-prem API: [`docker-compose.yaml`](docker-compose.yaml) and the settings template [`.env.example`](.env.example).

## Quick start

In this directory, copy the settings template and fill in the image version and license:

```bash
cp -n .env.example .env
```

Then follow the [Docker Compose guide](../../docs/docker-compose.md#quick-start) from step 2. It also describes every `.env` setting, logs, and updates.
