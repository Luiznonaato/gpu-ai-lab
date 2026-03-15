# GPU AI Lab — Kubernetes + AI Infra

Personal lab for learning GPU workloads on Kubernetes.

## Stack
- RKE2 (Kubernetes)
- NVIDIA GPU Operator
- KServe (model serving)
- ArgoCD (GitOps)
- Prometheus + DCGM Exporter (GPU metrics)

## Infrastructure
- Provider: RunPod (GPU VM)
- IaC: Terraform
- OS: Ubuntu 22.04

## Lab Sessions
- [ ] Session 1: RKE2 cluster + GPU visible
- [ ] Session 2: GPU Operator via ArgoCD
- [ ] Session 3: DCGM + Grafana dashboard
- [ ] Session 4: First model serving with KServe