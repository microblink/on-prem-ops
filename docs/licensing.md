# Licensing

The on-prem API needs a valid MicroblinkCore license. Microblink issues it as two values, and the container reads both from its environment:

-   `LICENSE_KEY`
-   `LICENSE_APPLICATION_ID`

The application ID must be the one issued with the license key. Keep both in a secret store. Don't put them in an image, a committed Compose file, a Helm values file, or logs.

## Docker Compose

Set the values in the `.env` file next to `docker-compose.yaml`:

```dotenv
LICENSE_KEY=<license-key>
LICENSE_APPLICATION_ID=<application-id>
```

See [Docker Compose](docker-compose.md#compose-file) for the full file.

## Kubernetes

Save the values as a Secret manifest, `license-secret.yaml`, and apply it in the namespace where the API runs:

```yaml
apiVersion: v1
kind: Secret
metadata:
    name: microblink-license
type: Opaque
stringData:
    LICENSE_KEY: <license-key>
    LICENSE_APPLICATION_ID: <application-id>
```

```bash
kubectl apply -f license-secret.yaml
```

The bundled chart loads every key of the Secret named in `auth.license.secretName` (default `microblink-license`) into the container environment, so this Secret needs no further chart values.

The chart can create the Secret itself when `auth.license.createSecret` is `true`, but then the license key sits in your Helm values. An existing Secret avoids that.

## License behavior

-   A container with a missing or invalid license stops at startup, and so does one whose online license isn't granted server permission when it starts.
-   The license decides which operations are allowed. Each endpoint returns HTTP `403` when the license doesn't include its operation: document verification for `/api/v3/verify`, generic image verification for `/api/v3/verify-generic-image`, and document extraction for `/api/v3/extract` and `/api/v3/extract-barcode`.
-   Document and barcode extraction need extraction and local-model rights, without document-verification rights. They work in both `Extract` and `ExtractAndVerify`.
-   Generic image verification needs both generic image verification and generative AI check rights. A license with only these two rights works in `ExtractAndVerify`; it needs neither document-verification nor extraction rights.
-   A request returns HTTP `401` when the license is locked or its server permission can't be renewed.

The license and the [deployment mode](deployment-modes.md#mode-and-license) are independent: a verification-capable license still can't verify in `Extract` mode. Clients should handle the responses listed under [Errors](api-integration.md#errors).
