---
title: Placement Requirements
description: Declare which nodes the pods of an LLMInferenceServiceConfig need
---

# Placement Requirements

:::warning[Alpha]
`spec.selection` is an alpha field of `LLMInferenceServiceConfig`. KServe validates it but does not act on it yet: a config that sets it is merged into services exactly like one that does not. Later releases use it to choose the configs that fit the cluster ([kserve/kserve#6277](https://github.com/kserve/kserve/issues/6277)). Field names may still change.
:::

You can declare which nodes the pods of an `LLMInferenceServiceConfig` need in `spec.selection`. The requirements use the pod's own scheduling terms: resource requests, node labels and node affinity expressions.

Requirements describe where the pods may run, not where they will run. A node that has the requested resources meets a requirement even while other pods use them, so a fitting config does not reserve or check free capacity, and the scheduler still places the pods.

## Example

This config is tuned for four MI300X GPUs per pod, and its prefill pods need only one:

```yaml title="llama-3-3-70b-mi300x.yaml"
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceServiceConfig
metadata:
  name: llama-3-3-70b-mi300x
  labels:
    example.com/model: llama-3.3-70b
spec:
  selection:
    requirements:                 # alternatives: the config fits when any one entry does
    - node:
        resources:
          amd.com/gpu: "4"
        nodeSelector:
          amd.com/gpu.product-name: MI300X
    roles:
      prefill:                    # in place of the top-level requirements
        requirements:
        - node:
            resources:
              amd.com/gpu: "1"
            nodeSelector:
              amd.com/gpu.product-name: MI300X
  # ... model, workload and router settings as in any other config
```

## Requirements

`spec.selection.requirements` is a list of alternatives. The config fits a cluster when any one entry fits, and everything set in an entry must hold at once. A config without requirements fits any cluster.

### Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `spec.selection.requirements` | array | No | Alternatives for the config's pods |
| `requirements[].node` | object | Yes | What one pod needs from the node it runs on |
| `requirements[].node.resources` | map | No | Resources one pod requests, compared with the node's allocatable resources, for example `amd.com/gpu: "4"` |
| `requirements[].node.nodeSelector` | map | No | Labels the node must carry, as in a pod's `nodeSelector` |
| `requirements[].node.matchExpressions` | array | No | Node label expressions that form one node affinity term, with the operators of a pod's node affinity (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`). All of them must hold |
| `requirements[].labels` | map | No | Labels that describe this alternative, for example the hardware target it names, in addition to the config's own `metadata.labels`. They let one config cover several hardware targets |

Requirements describe a kind of node, not a single node, so they cannot select on `kubernetes.io/hostname`.

## Per-Role Requirements

The top-level requirements apply to every role. Use `spec.selection.roles` to replace them for single roles:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `spec.selection.roles.decode` | object | No | The main workload: the decode workload of a service with prefill, and the only workload of a service without |
| `spec.selection.roles.prefill` | object | No | The prefill workload of a service with prefill |
| `roles.<role>.requirements` | array | No | Alternatives for the role's pods, in place of the top-level requirements |
| `roles.<role>.worker.requirements` | array | No | Alternatives for the worker pods of a multi-node role, in place of the role's requirements |

A list that is omitted inherits from the level above: a role without `requirements` uses the top-level ones, and workers without their own use the role's. The config fits a cluster only when every role does.

```yaml
spec:
  selection:
    requirements:
    - node:
        resources:
          amd.com/gpu: "8"
    roles:
      decode:
        worker:                   # workers of a multi-node decode
          requirements:
          - node:
              resources:
                amd.com/gpu: "8"
                rdma/roce_shared: "1"
```

A config is often a fragment of the final service, such as an add-on for RDMA, so an override for a role the final service does not have is ignored.

## Validation

KServe rejects a config when you apply it, rather than when a service uses it, if its `selection`:

- has an empty `requirements` list, an entry without `node`, or an empty role or worker override such as `prefill: {}`
- has invalid label keys or values in `labels` or `nodeSelector`, or `matchExpressions` that do not parse
- selects on `kubernetes.io/hostname`

Configs with `selection` are accepted whether or not the [placement eligibility gate](../../../admin-guide/configurations.md#placement-eligibility) is on, so you can apply a catalog of configs before the feature is enabled.

`selection` is only permitted on `LLMInferenceServiceConfig`. An `LLMInferenceService` that sets it is rejected, and the block is dropped when configs are merged into a service, so it never reaches the workloads.

## Try It

Apply the example config from above:

```bash
kubectl apply -f llama-3-3-70b-mi300x.yaml
```

:::tip[Expected Output]
```
llminferenceserviceconfig.serving.kserve.io/llama-3-3-70b-mi300x created
```
:::

Then apply a config whose requirement names a single node:

```bash
kubectl apply -f - <<EOF
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceServiceConfig
metadata:
  name: llama-3-3-70b-node-1
spec:
  selection:
    requirements:
    - node:
        nodeSelector:
          kubernetes.io/hostname: gpu-node-1
EOF
```

The webhook rejects it and names the field:

:::tip[Expected Output]
```
Error from server (Invalid): error when creating "STDIN": admission webhook "llminferenceserviceconfig.kserve-webhook-server.v1alpha2.validator" denied the request: LLMInferenceServiceConfig.serving.kserve.io "llama-3-3-70b-node-1" is invalid: spec.selection.requirements[0].node.nodeSelector[kubernetes.io/hostname]: Forbidden: requirements match hardware, not individual nodes
```
:::

## Next Steps

- **[Config Composition](./llmisvc-config-composition.md)**: How configs referenced in `baseRefs` merge into a service
- **[Configurations](../../../admin-guide/configurations.md#llminferenceservice-configuration)**: The LLMInferenceService feature gates
