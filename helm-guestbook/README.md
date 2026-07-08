# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/jod-ospn/argocd-example-apps
# cd into the cloned directory
git checkout 94606b4f4426abfb59d610997d8a395258b8a767
helm template . --name-template development-helm-guestbook --namespace development --include-crds
```
