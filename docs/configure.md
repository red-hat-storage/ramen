<!--
SPDX-FileCopyrightText: The RamenDR authors
SPDX-License-Identifier: Apache-2.0
-->

# Configure

## **Under construction**

## Who Can Manage DRPlacementControls

The Ramen hub operator installs a `ValidatingAdmissionPolicy` and binding, both
named `ramen-drpc-admin-only`. They allow a `DRPlacementControl` to be created,
updated or deleted only by users who may do the same in all namespaces, such as
cluster admins. Access granted only within a namespace, for example by the
default `admin` or `edit` roles, is not enough. The policy needs Kubernetes 1.30
or later; on older hubs the operator logs that it is not enforced.

To let users who are not cluster admins manage DR, grant them a ClusterRole with
the `drplacementcontrols` verbs they need through a ClusterRoleBinding:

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

### Disabling the admission policy

If the policy blocks writes it should allow, disable it in the
`ramen_manager_config.yaml` key of the hub ConfigMap:

```yaml
data:
  ramen_manager_config.yaml: |
    # ...existing settings...
    admissionPolicy:
      disabled: true
```

The operator reads this setting every few minutes, removes the policy and its
binding, and does not re-create them while the setting is `true`. To remove the
policy at once, or if the hub operator is not running, also delete the binding:

```bash
kubectl delete validatingadmissionpolicybinding ramen-drpc-admin-only
```

Set `disabled: false`, or remove the setting, to restore the policy.
