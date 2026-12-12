# 0001: Ubuntu Server on bare metal

## Decision

- Install Ubuntu Server straight onto its own NVMe drive and leave Windows on a separate one.

## Why

- Keeps my Windows install safe.
- Simple, and the GPU stays directly available.
- I'm not adding Proxmox or another hypervisor until something needs it. If I need VMs later I can use KVM on this same host.

## Trade-off

- Workloads are separated by containers and Kubernetes namespaces instead of separate VMs.
