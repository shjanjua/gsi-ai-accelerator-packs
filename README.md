# About OCI AI Accelerator Packs

> **GSI Partner Pack variant.** This is a fork of the upstream OCI AI
> Accelerator Packs BOM, adapted for the GSI Q4 partner-pack offer.
> Two changes from upstream:
>
> 1. **Shared GenAI endpoint replaced with a Dedicated AI Cluster**
>    (Nemotron-3 on H100). Required so consumption and booking are
>    visible to the GSI as a reseller/operator, and so the environment
>    can host customer-access POCs.
> 2. **OPN tenants are explicitly out of scope.** This is a
>    customer-facing POC platform — it must sit on a paid dedicated
>    cluster, not a partner's OPN allocation.
>
> **Offer positioning:** "Buy one, get two-and-a-half" — one Dedicated
> AI Cluster serves both Delivery Route Optimizer (CuOpt) and AI-Q
> (reasoning agent); VSS is provisioned on-demand per customer
> engagement (the "half"). **Anchor tier:** `H100_X4` running
> `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-FP8`.

AI Accelerator packs are a full deployment OCI resource manager templates that deploy the necessary OCI services and Gen AI applications with optimizations to make Gen AI apps operational. AI Accelerator packs leverage OCI AI Blueprints as a platform to launch and manage the lifecycle of Gen AI applications. For more information please visit [product page.](https://www.oracle.com/artificial-intelligence/ai-accelerator-packs/?source=:eng:lw:ie::::AIAcceleratorPacksWebinar)

## Available AI Accelerator Packs & Details

All AI Accelerator Packs will deploy the OCI AI Blueprints which includes open-source components like **Prometheus, Grafana, PosgreSQL, KEDA & MLFlow**.
This list is updated frequently as we continue curating more.

## Delivery Vehicle Route Optimizer

### Deployment Sizes & Services Required

Table with a list of sizes and supported packs.

| Deployment Size | Component                               | Requirements                                                            | SKU                                | Specs                                | Quantity |
| --------------- | --------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------- | ------------------------------------ | -------- |
| **POC**         | OCI Core Compute                        | Nvidia A10 24 GB GPU                                                    | VM.GPU.A10.2                       | 2 GPUs                               | 1        |
|                 |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=3, memory=64                   | 2        |
|                 |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=4, memory=32                   | 1        |
|                 | OCI Boot Volume                         | Boot Block Volume                                                       | NA                                 | 300 GB                               | 1        |
|                 | OCI Services                            | OCI Generative AI — Dedicated AI Cluster (Nemotron-3 Nano 30B BF16)     | A100_80G_X1                        | Unit-hour billing | 1        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE)                                          | NA                                 | NA                                   | 1        |
|                 | NVIDIA AI Enterprise License & Software | cuOPT Libraries & NIM Containers                                        | OCI Billed (attached to # of GPUs) | NA                                   | 8        |
|                 | OCI Software                            | OCI AI Blueprints                                                       | Free                               | 1                                    | NA       |
| **SMALL**       | OCI Core Compute                        | Nvidia A100 40 GB GPU                                                   | BM.GPU4.8                          | 8 GPUs                               | 1        |
| *(anchor tier)* |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=3, memory=64                   | 2        |
|                 |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=4, memory=32                   | 1        |
|                 | OCI Boot Volume                         | Boot Block Volume                                                       | NA                                 | 300 GB                               | 1        |
|                 | OCI Services                            | OCI Generative AI — Dedicated AI Cluster (Nemotron-3 Nano 30B FP8)      | H100_X4                            | Unit-hour billing | 1        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE)                                          | NA                                 | NA                                   | 1        |
|                 | NVIDIA AI Enterprise License & Software | cuOPT Libraries & NIM Containers                                        | OCI Billed (attached to # of GPUs) | NA                                   | 8        |
|                 | OCI Software                            | OCI AI Blueprints                                                       | Free                               | 1                                    | NA       |
| **MEDIUM**      | OCI Core Compute                        | Nvidia A100 80 GB GPU                                                   | BM.GPU.A100-v2.8                   | 8 GPUs                               | 1        |
|                 |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=3, memory=64                   | 2        |
|                 |                                         | CPU VM Flex                                                             | VM.Standard.E5.Flex                | ocpus=4, memory=32                   | 1        |
|                 | OCI Boot Volume                         | Boot Block Volume                                                       | NA                                 | 300 GB                               | 1        |
|                 | OCI Services                            | OCI Generative AI — Dedicated AI Cluster (Nemotron-3 Super 120B BF16)   | H100_X8                            | Unit-hour billing | 1        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE)                                          | NA                                 | NA                                   | 1        |
|                 | NVIDIA AI Enterprise License & Software | cuOPT Libraries & NIM Containers                                        | OCI Billed (attached to # of GPUs) | NA                                   | 8        |
|                 | OCI Software                            | OCI AI Blueprints                                                       | Free                               | 1                                    | NA       |

Other necessary VNET , public IP, load balancers and subnets are required.

## Video Search & Summarization (VSS)

> **GSI pack note:** VSS is **not part of the base partner commit.** It
> requires GPU-resident NIMs (Cosmos Reasoning, Parakeet, rerankers)
> that cannot be served from an OCI Generative AI shared or dedicated
> endpoint. Provision on-demand when a specific customer engagement
> requires it.

### Deployment Sizes & Services Required

Table with a list of sizes and supported packs.

| Deployment Size | Component                               | Requirements                                                      | SKU                                | Specs                | Quantity |
| --------------- | --------------------------------------- | ----------------------------------------------------------------- | ---------------------------------- | -------------------- | -------- |
| **SMALL**       | OCI Core Compute                        | Nvidia A100 40 GB GPU                                             | BM.GPU4.8                          | 8 GPUs               | 1        |
|                 |                                         | CPU VM Flex                                                       | VM.Standard.E5.Flex                | ocpus=32, memory=128 | 1        |
|                 |                                         | CPU VM Flex                                                       | VM.Standard.E5.Flex                | ocpus=3, memory=64   | 2        |
|                 | OCI Boot Volume                         | Boot Block Volume                                                 | NA                                 | 300 GB               | 1        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE)                                    | NA                                 | NA                   | 1        |
|                 | NVIDIA AI Enterprise License & Software | NVIDIA Cosmos Reasoning, Parakeet, Related NIMs , Reranker Models | OCI Billed (attached to # of GPUs) | NA                   | 8        |
| OCI Software    | OCI AI Blueprints                       | Free                                                              | 1                                  | NA                   | NA       |
| **MEDIUM**      | OCI Core Compute                        | Nvidia L40S GPU                                                   | BM.GPU.L40S.4                      | 4 GPUs               | 2        |
|                 |                                         | CPU VM Flex                                                       | VM.Standard.E5.Flex                | ocpus=32, memory=128 | 1        |
|                 |                                         | CPU VM Flex                                                       | VM.Standard.E5.Flex                | ocpus=3, memory=64   | 2        |
|                 | OCI Boot Volume                         | Boot Block Volume                                                 | NA                                 | 300 GB               | 1        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE)                                    | NA                                 | NA                   | 1        |
|                 | NVIDIA AI Enterprise License & Software | NVIDIA Cosmos Reasoning, Parakeet, Related NIMs , Reranker Models | OCI Billed (attached to # of GPUs) | NA                   | 8        |
| OCI Software    | OCI AI Blueprints                       | Free                                                              | 1                                  | NA                   | NA       |

Other necessary VNET , public IP, load balancers and subnets are required.

## AI-Q: Enterprise Reasoning Chat Agent IaaS Self-Hosted

> **GSI pack note:** Alternative path — fully self-hosted on customer
> GPUs (NVIDIA NIMs on 2× BM.GPU4.8). Higher GPU footprint than the
> Shared Services variant below, which reuses the CuOpt dedicated
> cluster and adds only a non-GPU embedding unit.

### Deployment Sizes & Services Required

Table with a list of sizes and supported packs.

| Deployment Size | Component                               | Requirements                   | SKU                                | Specs              | Quantity |
| --------------- | --------------------------------------- | ------------------------------ | ---------------------------------- | ------------------ | -------- |
| **SMALL**       | OCI Core Compute                        | Nvidia A100 40 GB GPU          | BM.GPU4.8                          | 8 GPUs             | 2        |
|                 |                                         | CPU VM Flex                    | VM.Standard.E5.Flex                | ocpus=4, memory=32 | 2        |
|                 | OCI Boot Volume                         | Boot Block Volume              | NA                                 | 300 GB             | 2        |
|                 | OCI Services                            | Oracle Kubernetes Engine (OKE) | NA                                 | NA                 | 1        |
|                 | NVIDIA AI Enterprise License & Software | NVIDIA NIMs                    | OCI Billed (attached to # of GPUs) | NA                 | 16       |
|                 | OCI Software                            | OCI AI Blueprints              | Free                               | 1                  |

Other necessary VNET , public IP, load balancers and subnets are required.

## Oracle-Net: Enterprise Reasoning Chat Agent With Shared Services

> **GSI-recommended AI-Q path.** The LLM is served from the same
> Dedicated AI Cluster provisioned for CuOpt (no incremental GPU
> commit). A separate non-GPU **Embed Cohere** dedicated unit is added
> for vector embeddings. Same pattern used for RIA / DHL / NHS.

### Deployment Sizes & Services Required

Table with a list of sizes and supported packs.

| Deployment Size | Component        | Requirements                                                                  | SKU                 | Specs                                | Quantity |
| --------------- | ---------------- | ----------------------------------------------------------------------------- | ------------------- | ------------------------------------ | -------- |
| **SMALL**       | OCI Core Compute | CPU VM Flex                                                                   | VM.Standard.E5.Flex | ocpus=4, memory=32                   | 2        |
|                 | OCI Boot Volume  | Boot Block Volume                                                             | NA                  | 300 GB                               | 2        |
|                 | OCI Services     | Oracle Kubernetes Engine (OKE)                                                | NA                  | NA                                   | 1        |
|                 | OCI Services     | Oracle 26 AI                                                                  | NA                  | 4 ECPU, 2TB storage                  | 1        |
|                 | OCI Services     | OCI Generative AI — Dedicated AI Cluster (LLM, shared with CuOpt deployment)  | per CuOpt sizing    | shared — no incremental unit         | —        |
|                 | OCI Services     | OCI Generative AI — Dedicated AI Cluster (Embed Cohere, non-GPU)              | Embed Cohere unit   | Unit-hour billing | 1        |
|                 | OCI Software     | OCI AI Blueprints                                                             | Free                | NA                                   | NA       |
| **MEDIUM**      | OCI Core Compute | CPU VM Flex                                                                   | VM.Standard.E5.Flex | ocpus=4, memory=32                   | 2        |
|                 | OCI Boot Volume  | Boot Block Volume                                                             | NA                  | 300 GB                               | 2        |
|                 | OCI Services     | Oracle Kubernetes Engine (OKE)                                                | NA                  | NA                                   | 1        |
|                 | OCI Services     | Oracle 26 AI                                                                  | NA                  | 8 ECPU, 8TB storage                  | 1        |
|                 | OCI Services     | OCI Generative AI — Dedicated AI Cluster (LLM, shared with CuOpt deployment)  | per CuOpt sizing    | shared — no incremental unit         | —        |
|                 | OCI Services     | OCI Generative AI — Dedicated AI Cluster (Embed Cohere, non-GPU)              | Embed Cohere unit   | Unit-hour billing | 1        |
|                 | OCI Software     | OCI AI Blueprints                                                             | Free                | NA                                   | NA       |

Other necessary VNET , public IP, load balancers and subnets are required.
