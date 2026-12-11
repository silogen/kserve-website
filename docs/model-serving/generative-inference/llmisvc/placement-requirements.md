---
sidebar_label: "Placement Requirements"
title: "Placement Requirements for LLMInferenceServiceConfig"
description: Declare which nodes the pods of an LLMInferenceServiceConfig need
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Placement Requirements for LLMInferenceServiceConfig

:::warning[Alpha]
`spec.selection` is an alpha field and its names may still change. In this release KServe only validates it. It does not change which configs a service uses or where pods run. A later release will use it to choose between configs ([kserve/kserve#6277](https://github.com/kserve/kserve/issues/6277)).
:::

A config that is tuned for one GPU model only works on nodes that have that GPU. In `spec.selection`, a config states what its pods need from a node, using the fields you already know from pod scheduling: resource requests, node labels and node affinity expressions.

`spec.selection` describes the config and schedules nothing. KServe removes it when it merges the config into a service. Your config still sets its node selector or affinity and its container resources in the pod template, as before.

Requirements describe where the pods may run, not where they will run. KServe will compare them with what a node has in total, not with what is free. A node whose GPUs are all in use still meets a requirement. KServe reserves nothing, and the scheduler still places the pods.

## Example

These configs serve Llama 3.1 70B Instruct. Each states its requirement under `selection` and repeats it in the pod template:

<Tabs groupId="gpu-vendor">
<TabItem value="amd" label="AMD Instinct MI325X">

```yaml title="llama-3-1-70b-mi325x.yaml"
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceServiceConfig
metadata:
  name: llama-3-1-70b-mi325x
spec:
  selection:                      # read by KServe
    requirements:
    - node:
        resources:
          amd.com/gpu: "2"
        matchExpressions:
        - key: amd.com/gpu.product-name
          operator: In
          values: [AMD_Instinct_MI325X_OAM, AMD_Instinct_MI325X_VF]
  template:                       # read by the scheduler
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: amd.com/gpu.product-name
              operator: In
              values: [AMD_Instinct_MI325X_OAM, AMD_Instinct_MI325X_VF]
    containers:
    - name: main
      resources:
        limits:
          amd.com/gpu: "2"
```

</TabItem>
<TabItem value="nvidia" label="NVIDIA H100">

```yaml title="llama-3-1-70b-h100.yaml"
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceServiceConfig
metadata:
  name: llama-3-1-70b-h100
spec:
  selection:                      # read by KServe
    requirements:
    - node:
        resources:
          nvidia.com/gpu: "4"
        nodeSelector:
          nvidia.com/gpu.product: NVIDIA-H100-80GB-HBM3
  template:                       # read by the scheduler
    nodeSelector:
      nvidia.com/gpu.product: NVIDIA-H100-80GB-HBM3
    containers:
    - name: main
      resources:
        limits:
          nvidia.com/gpu: "4"
```

</TabItem>
</Tabs>

The GPU counts differ because the GPUs differ in memory. An MI325X has 256 GB and an H100 has 80 GB, and the weights of this model take about 141 GB at 16-bit precision.

The product labels come from the node labeller of the AMD GPU Operator and from NVIDIA GPU Feature Discovery. On bare metal the AMD value ends in the form factor, such as `_OAM`. In a virtual machine it ends in `_VF`. To see the values on your nodes, run:

```bash
kubectl get nodes -L amd.com/gpu.product-name,nvidia.com/gpu.product
```

## Requirements

This section and the next define what the fields mean. KServe does not evaluate them in this release.

Requirements are about the model-server pods: decode and prefill, with their workers. Router and scheduler pods are not covered.

Each entry in `spec.selection.requirements` describes one kind of node. A node meets an entry when it has every label the entry asks for and its allocatable resources are at least the amounts listed. A config fits a cluster when at least one node meets at least one entry. A config with no requirements fits any cluster.

Use several entries when the same image and settings work on more than one kind of node. Write a separate config when the image or the engine flags differ, as they do between ROCm and CUDA.

The paths in this table are relative to `spec.selection`:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requirements` | array | No | The entries. One that a node meets is enough |
| `requirements[].node` | object | Yes | What one pod needs from its node |
| `requirements[].node.resources` | map | No | Resources one pod requests, compared with the node's `status.allocatable` |
| `requirements[].node.nodeSelector` | map | No | Labels the node must have, as in a pod's `nodeSelector` |
| `requirements[].node.matchExpressions` | array | No | Node label expressions, as in one term of a pod's node affinity. All of them must hold |
| `requirements[].labels` | map | No | Labels for this entry, for example the GPU model it is for. KServe does not read them yet |

:::note
- A node that hands out its GPUs through Dynamic Resource Allocation (DRA) does not list them in `status.allocatable`. It does not meet a requirement on `amd.com/gpu` or `nvidia.com/gpu`.
- `Gt` and `Lt` compare whole numbers. They do not work on a label value with a unit, such as `amd.com/gpu.vram=256G`.
- `kubernetes.io/hostname` is rejected, because a requirement describes a kind of node and not one node.
:::

## Per-Role Requirements

A service with `spec.prefill` runs two workloads, prefill and decode, and each can need different hardware. `spec.selection.roles` sets requirements for one of them. A service without prefill has a single workload, which is also called `decode`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `roles.decode` | object | No | Requirements for the decode workload |
| `roles.prefill` | object | No | Requirements for the prefill workload |
| `roles.<role>.requirements` | array | No | Entries for the pods of this role |
| `roles.<role>.worker.requirements` | array | No | Entries for the worker pods of a multi-node role |

Each level falls back to the one above. A role without `requirements` uses the top-level list. In a multi-node role, the leader pod uses the role's list, and the worker pods use it too unless you set `worker.requirements`. An override replaces the list above it. The two are not merged, so repeat what still applies. Entries under `roles` take `node` only, because `labels` belong to the top-level entries.

In this config the prefill pods need one GPU instead of two:

```yaml
spec:
  selection:
    requirements:
    - node:
        resources:
          amd.com/gpu: "2"
        matchExpressions:
        - key: amd.com/gpu.product-name
          operator: In
          values: [AMD_Instinct_MI325X_OAM, AMD_Instinct_MI325X_VF]
    roles:
      prefill:
        requirements:             # replaces the top-level list for prefill pods
        - node:
            resources:
              amd.com/gpu: "1"
            matchExpressions:
            - key: amd.com/gpu.product-name
              operator: In
              values: [AMD_Instinct_MI325X_OAM, AMD_Instinct_MI325X_VF]
```

A config with roles fits a cluster only when every role does. KServe accepts an override for a role that the final service does not have, because a config cannot know which other configs it will be merged with.

## Validation

KServe validates `spec.selection` when you create or update a config. It rejects a config with:

- an empty `requirements` list or an entry without `node`
- an empty `roles`, or an empty role or worker override such as `prefill: {}`
- an invalid label key or value in `labels` or `nodeSelector`
- an invalid resource name or a negative quantity in `resources`
- an invalid `matchExpressions` entry, such as an unknown operator
- a requirement on `kubernetes.io/hostname`

Validation does not depend on the [placement eligibility gate](../../../admin-guide/configurations.md#placement-eligibility). Only an `LLMInferenceServiceConfig` can set `spec.selection`, and KServe rejects an `LLMInferenceService` that sets it.

## Next Steps

- **[Config Composition](./llmisvc-config-composition.md)**: How configs referenced in `baseRefs` merge into a service
- **[Configurations](../../../admin-guide/configurations.md#llminferenceservice-configuration)**: The LLMInferenceService feature gates
