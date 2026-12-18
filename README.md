# Microblink on-prem API

Documentation and reference deployments for the Microblink on-prem API, the self-hosted container that runs BlinkID document extraction and BlinkID Verify document verification in your own environment.

## Quick start

Follow the [quick start](docs/README.md#quick-start): it lists what you need, starts the API with Docker Compose or Helm, and sends a first request. The [documentation overview](docs/README.md) lists every guide: deployment, API integration, configuration, scaling, and licensing.

## Repository layout

```text
.
├── deploy/
│   ├── docker-compose/         Runnable Docker Compose deployment
│   └── helm/blinkid-verify/    Helm chart and default values
└── docs/                       Deployment, integration, and operations guides
```

Both deployments run the `us-docker.pkg.dev/document-verification-public/on-prem/core:<version>` image. [Distribution](docs/README.md#distribution) explains which version to use with which revision of this repository.
