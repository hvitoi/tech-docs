# template

- Save the k8s manifest files from a repo

```shell
# Chart from a repo
helm template "mychart" "hashicorp/consul" \
  --namespace vault \
  --version 0.39.0 \
  -f values.yaml \
  > manifests.yaml

# Chart from a URL
helm template "mychart" "oci://registry-1.docker.io/<org>/<mychart>" \
  --version v0.5.0 \
  -f values.yaml \
  > manifests.yaml

# Chart from Chart.yaml
helm template "mychart" "." --output-dir ./rendered # one resource per file
```
