<!--
SPDX-FileCopyrightText: The RamenDR authors
SPDX-License-Identifier: Apache-2.0
-->

# Configure

## **Under construction**

## Admission Policies

Ramen installs `ValidatingAdmissionPolicies` that allow its resources to be
created, updated or deleted only by users who may do the same in all namespaces.
Access granted only within a namespace, for example by the default `admin` or
`edit` roles, is not enough. Each policy has a binding of the same name. The
policies need Kubernetes 1.30 or later; on older clusters the operators log that
they are not enforced.

| Policy                        | Installed by        | Resources                                                                         |
| ----------------------------- | ------------------- | --------------------------------------------------------------------------------- |
| `ramen-drpc-admin-only`       | hub operator        | `DRPlacementControl`                                                              |
| `ramen-dr-cluster-admin-only` | DR cluster operator | `VolumeReplicationGroup`, `ReplicationGroupSource`, `ReplicationGroupDestination` |

Updates to the `status` subresource are not covered.

### Who can manage DRPlacementControls

Cluster admins can manage DRPCs in any namespace. To let users who are not
cluster admins manage DR, grant them a ClusterRole with the
`drplacementcontrols` verbs they need through a ClusterRoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: ramen-dr-admin
rules:
  - apiGroups: ["ramendr.openshift.io"]
    resources: ["drplacementcontrols"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

### Resources on managed clusters

Users do not create VRGs, RGSs or RGDs. The OCM work agent creates VRGs from the
hub's ManifestWorks, and the DR cluster operator creates RGSs and RGDs. Both
already have these permissions in all namespaces, so the policy needs no extra
configuration.

### Disabling the admission policies

If a policy blocks writes it should allow, disable the policies in the
`ramen_manager_config.yaml` key of the hub ConfigMap:

```yaml
data:
  ramen_manager_config.yaml: |
    # ...existing settings...
    admissionPolicy:
      disabled: true
```

When the hub deploys the DR cluster operators
(`drClusterOperator.deploymentAutomationEnabled: true`), it copies this setting
to them. Otherwise, set it in the `ramen-dr-cluster-operator-config` ConfigMap
on each managed cluster.

The operators read this setting every few minutes, remove their policy and its
binding, and do not re-create them while the setting is `true`. To remove a
policy at once, or if its operator is not running, also delete the binding:

```bash
# On the hub
kubectl delete validatingadmissionpolicybinding ramen-drpc-admin-only

# On a managed cluster
kubectl delete validatingadmissionpolicybinding ramen-dr-cluster-admin-only
```

Set `disabled: false`, or remove the setting, to restore the policies.
