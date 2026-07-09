# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/jod-ospn/argocd-example-apps
# cd into the cloned directory
git checkout 6e92ac774d3d261107fd807bca0f969e54e52209
helm template . --name-template prod-helm-guestbook --namespace prod --include-crds
```
