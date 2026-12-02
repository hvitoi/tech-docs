# Helm Plugins

## helm-s3

```shell
helm plugin install https://github.com/hypnoglow/helm-s3.git --verify=false
export AWS_PROFILE=my-profile
helm repo add qonto s3://my-bucket/
helm dependency build
helm template my-chart . > manifests.yaml
```
