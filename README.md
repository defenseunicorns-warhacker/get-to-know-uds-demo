# Get to Know UDS packaging Demo

The basics of creating a UDS package and an example. These steps walk through the basis of running a UDS cluster locally and packaging up an app. They loosely follow https://docs.defenseunicorns.com/core/getting-started/local-demo

## Cluster Up

### Pre-requisites
https://docs.defenseunicorns.com/core/getting-started/local-demo/basic-requirements/

- container runtime: docker desktop, etc...
- k3d: https://k3d.io/stable/#releases
- uds cli: https://docs.defenseunicorns.com/cli/getting-started/installation/#steps

### Deploy the cluster

1. With Pre-requisites installed you can run this command to deploy a local uds cluster (it takes 7-15 minutes).
  `uds deploy k3d-core-demo:latest`
2. Once K3d is up and running (1-2 minutes), you can view the progress through the embedded `k9s` terminal UI
  `uds zarf tools monitor`

> Tip: you can interact with the cluster using k9s. e.g. `:pods` is like running `kubectl get pods`. Pressing `SHIFT+?` provides a help menu.

## Deploying an App

You can deploy any zarf package to this local cluster using `uds zarf package deploy...`

This demo deploys from https://registry.defenseunicorns.com

> Note: You must create an account and token in order to deploy this package.

1. Deploy the dos-games package
  `uds zarf package deploy oci://registry.defenseunicorns.com/public/dos-games:0.0.1-uds.6-upstream -a amd64``
2. check it out in k9s, `:pods` + `0` to see all namespaces
3. `open https://doom.uds.dev`

---
You can also `uds zarf package list` to see the zarf packages deployed. 

> Tip: if ever in doubt `uds help` or `uds <subcommand> help` (sometimes `uds zarf <command> --help`)

## Building a new App

Great, now let's create a new Zarf package from a Kubernetes enabled app.

There are 3 steps
1. Create a Zarf Package
2. Create the UDS Operator
3. Troubleshoot
Let's package up ["homer"](https://github.com/bastienwirtz/homer), a basic server homepage.

1. Create a basic zarf.yaml 
  `uds zarf dev generate homer --url https://djjudas21.github.io/charts --version 8.2.4 --output-directory .` Tip: `uds zarf dev generate --help`
2. Build the package
  `uds zarf package create . --confirm`
3. Deploy the package
  `uds zarf package deploy zarf-package-homer-*.tar.zst --confirm`

Go explore the deployment using `uds zarf tools monitor` or `uds zarf package list`

Now, let's integrate with UDS. (see https://docs.defenseunicorns.com/core/getting-started/local-demo/integrate-your-package/#create-the-zarf-package)

Create a new file `uds-package.yaml` With these contents

```yaml
apiVersion: uds.dev/v1alpha1
kind: Package
metadata:
  name: homer
  namespace: homer
spec:
  network:
    expose:
      - service: homer
        selector:
          app.kubernetes.io/name: homer
        gateway: tenant
        host: homer
        port: 8080
```


Update your `zarf.yaml`, inserting this text after the `charts` section.

```yaml
    manifests:
      - name: homer-config
        namespace: homer
        files:
          - uds-package.yaml
```

### Deploy the new app we just created.

`uds zarf package create . --confirm`
`uds zarf package deploy * --confirm`
`open https://homer.uds.dev`


