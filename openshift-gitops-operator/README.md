# Red Hat OpenShift GitOps

Install Red Hat OpenShift GitOps.

Do not use the `base` directory directly, as you will need to patch the `channel` based on the version of OpenShift you are using, or the version of the operator you want to use.

The current *overlays* available are for the following channels:

* [gitops-1.6](operator/overlays/gitops-1.6)
* [gitops-1.7](operator/overlays/gitops-1.7)
* [gitops-1.8](operator/overlays/gitops-1.8)
* [gitops-1.9](operator/overlays/gitops-1.9)
* [gitops-1.10](operator/overlays/gitops-1.10)
* [gitops-1.11](operator/overlays/gitops-1.11)
* [gitops-1.12](operator/overlays/gitops-1.12)
* [gitops-1.13](operator/overlays/gitops-1.13)
* [gitops-1.14](operator/overlays/gitops-1.14)
* [gitops-1.15](operator/overlays/gitops-1.15)
* [gitops-1.16](operator/overlays/gitops-1.16)
* [gitops-1.17](operator/overlays/gitops-1.17)
* [gitops-1.18](operator/overlays/gitops-1.18)
* [gitops-1.19](operator/overlays/gitops-1.19)
* [gitops-1.20](operator/overlays/gitops-1.20)
* [gitops-1.21](operator/overlays/gitops-1.21)
* [gitops-1.22](operator/overlays/gitops-1.22)
* [gitops-1.23](operator/overlays/gitops-1.23)
* [latest](operator/overlays/latest)

## Usage

If you have cloned the `gitops-catalog` repository, you can install Red Hat OpenShift GitOps based on the overlay of your choice by running from the root (`gitops-catalog`) directory.

```
oc apply -k openshift-gitops-operator/operator/overlays/<channel>
```

Or, without cloning:

```
oc apply -k https://github.com/redhat-cop/gitops-catalog/openshift-gitops-operator/operator/overlays/<channel>
```

As part of a different overlay in your own GitOps repo:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - https://github.com/redhat-cop/gitops-catalog/openshift-gitops-operator/operator/overlays/<channel>?ref=main
```
