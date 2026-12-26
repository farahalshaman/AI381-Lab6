# COST.md · AI381 churn API (starter example)

Approximate list prices in USD for West Europe, rounded for teaching. Re-check the Azure pricing
calculator before you quote a number: prices and free grants change.

## Lab 3 and 4: Azure Container Apps (consumption plan, scale to zero)

| Item | Usage in a teaching week | Cost |
|---|---|---|
| churn-api, 0.5 vCPU / 1 GiB, about 5 active hours per week | about 9,000 vCPU-seconds and 18,000 GiB-seconds | inside the monthly free grant (180,000 vCPU-s, 360,000 GiB-s, 2M requests) |
| Log Analytics, 30-day retention | under 0.5 GB per month | about $1 |
| Storage account for Terraform state | a few KB | under $0.10 |
| **Total per month** | | **about $1** |

## Lab 5: the same deployment on AKS (estimate only: students do not create AKS)

| Item | Choice | Approximate monthly cost |
|---|---|---|
| Control plane | AKS Free tier (no uptime SLA) | $0 |
| Nodes | 2 × Standard_B2s (2 vCPU, 4 GiB), always on, 730 h | about $60–70 |
| Managed disks | 2 × 32 GB Standard SSD (OS) | about $5 |
| Load balancer + public IP | Standard | about $20 |
| Monitoring | Managed Prometheus + Grafana, small | about $10–20 |
| **Total per month** | | **about $95–115** |

## What this tells us

- A small, spiky API costs about 100 times less on Container Apps with scale to zero than on an always-on AKS cluster.
- AKS starts to pay off with many services, steady traffic, or needs that Container Apps cannot meet (custom operators, GPUs, service mesh).
- The biggest saving on AKS would be the cluster autoscaler plus spot nodes for non-critical work.

## Lab 6: the LLM (Qwen on Ollama)

| Where | Concurrency | Total tokens/s | Cost while running | $ per 1M tokens |
|---|---|---|---|---|
| Laptop (Qwen3:4B-Instruct, NVIDIA RTX 3050 Ti GPU) | 4 | 11.8 tokens/s | electricity only | about 0 |
| Cloud-size configuration (Qwen2.5:3B, CPU, 2 vCPU / 4 GiB) | 1 | Not measured | about $0.216 per hour | Not measured |
| Hosted API (for comparison) | n/a | n/a | per token | from the provider's price page |

The cloud-size configuration was deployed locally using Docker with a 2 CPU and 4 GiB memory limit. The Ollama API successfully listed the Qwen2.5:3B model. However, the generation request did not complete, so CPU throughput was not measured.

The CPU-only deployment trades inference speed for a smaller resource configuration. Scale to zero can reduce idle costs, but cold starts and slower CPU inference affect response time.