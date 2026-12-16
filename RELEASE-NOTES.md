# Resource Relationships v0.5.12 for OpenShift 4.22

This patch release updates packaging and image distribution. The plugin UI and resource handling are unchanged from v0.5.11.

- Restores reproducible dependency installation by correcting the http-parser-js lockfile entry to 0.5.10.
- Adds default nginx HTTPS service on port 9443 with certificates under /var/serving-cert. The bundled deployment keeps its existing ConfigMap and /var/cert mount.
- Adds automatic image builds and checks. Version tags publish both an OpenShift-specific image and a short version tag to GitHub Container Registry.

## Install from the published image

Once the image is available, run these commands from the extracted resource-relationships directory while logged in to OpenShift 4.22.

```bash
export IMAGE=ghcr.io/singlecheeze/resource-relationships:0.5.12-ocp4.22
bash scripts/deploy.sh
```

## Build in OpenShift from the prebuilt ZIP

From the directory containing the release ZIP, run the following commands. Use the attached prebuilt archive for this method. Automatically generated GitHub source archives omit dist.

```bash
unzip -p resource-relationships-v0.5.12.zip resource-relationships/deploy-resource-relationships.sh > deploy-resource-relationships.sh
bash deploy-resource-relationships.sh resource-relationships-v0.5.12.zip
```

Save drafts before refreshing the console. After rollout, check Home → Resource Relationships and confirm a resource opens in the YAML editor.

[Changes since v0.5.11](https://github.com/singlecheeze/resource-relationships/compare/v0.5.11...v0.5.12)
