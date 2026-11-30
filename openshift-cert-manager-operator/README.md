# cert-manager Operator for Red Hat OpenShift

Install cert-manager Operator for Red Hat OpenShift.

Do not use the `base` directory directly, as you will need to patch the `channel` based on the version of OpenShift you are using, or the version of the operator you want to use.

The current *overlays* available are for the following channels:

* [stable-v1](operator/overlays/stable-v1)
* [stable-v1.15](operator/overlays/stable-v1.15)
* [stable-v1.16](operator/overlays/stable-v1.16)
* [stable-v1.17](operator/overlays/stable-v1.17)
* [stable-v1.18](operator/overlays/stable-v1.18)
* [stable-v1.19](operator/overlays/stable-v1.19)
* [stable-v1.20](operator/overlays/stable-v1.20)
* [stable-v1.21](operator/overlays/stable-v1.21)

## Usage

If you have cloned the `gitops-catalog` repository, you can install cert-manager Operator for Red Hat OpenShift based on the overlay of your choice by running from the root (`gitops-catalog`) directory.

```
oc apply -k openshift-cert-manager-operator/operator/overlays/<channel>
```

Or, without cloning:

```
oc apply -k https://github.com/redhat-cop/gitops-catalog/openshift-cert-manager-operator/operator/overlays/<channel>
```

As part of a different overlay in your own GitOps repo:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - https://github.com/redhat-cop/gitops-catalog/openshift-cert-manager-operator/operator/overlays/<channel>?ref=main
```
