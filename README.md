# aep-sample-external-addon

A minimal Helm chart, published as a Helm repository, for testing AEP external add-ons.

- Chart: `aep-sample-addon` (nginx serving a one-line page)
- Versions: `0.1.0` and `0.2.0`, so an upgrade can be tested
- Helm repo: https://nithin-armada.github.io/aep-sample-external-addon (GitHub Pages, served from `main` `/docs`)

The Helm repo URL works only once GitHub Pages is enabled.

## Use

```bash
helm repo add aep-sample https://nithin-armada.github.io/aep-sample-external-addon
helm install aep-sample-addon aep-sample/aep-sample-addon \
  --version 0.1.0 -n aep-sample-addon --create-namespace
kubectl -n aep-sample-addon port-forward svc/aep-sample-addon 8080:80
curl localhost:8080
```

## Register in AEP

See `examples/` for the catalog entry, release pin and galleon add-on file.
The external add-on release workflow only offers the add-on names listed in its
`addon_name` input, so add `aep-sample-addon` there to release it that way.
The galleon's Argo CD project must also allow this repo URL if it restricts sources.

## Publish a new version

Bump `version` in `charts/aep-sample-addon/Chart.yaml`, then:

```bash
helm package charts/aep-sample-addon -d docs
helm repo index docs --url https://nithin-armada.github.io/aep-sample-external-addon
```

Commit and push.
