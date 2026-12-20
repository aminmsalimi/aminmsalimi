# Amin Salimi

**AI Infrastructure & Systems Engineer**

I run Linux-based GPU infrastructure for AI research, from bare-metal provisioning to workload scheduling with Slurm and Kubernetes. I write Python tools to diagnose GPU failures and help researchers share NVIDIA H100s.

## Selected projects

**[MIGOps](https://github.com/aminmsalimi/migops)** · [H100 demo](https://github.com/aminmsalimi/migops/blob/main/assets/demo.gif)  
A command-line tool for NVIDIA Multi-Instance GPU (MIG). It checks for active workloads, previews partition changes, saves the current layout and verifies the new one.

**[GPUNodeDiag](https://github.com/aminmsalimi/gpu-node-diag)** · [H100 demo](https://github.com/aminmsalimi/gpu-node-diag/blob/main/assets/demo.gif)  
`gdiag` checks GPU nodes for PCIe and NVLink faults, ECC errors, Xid events, driver and CUDA mismatches, and missing GPU resources in Kubernetes. Reports include evidence and suggested fixes.

**[NVIDIA BCM & Slurm HPC Lab](https://github.com/aminmsalimi/nvidia-bcm-slurm-hpc-lab)**  
I used NVIDIA Base Command Manager on Proxmox to provision two compute nodes over PXE, test a canary image update and verify that Slurm could run jobs.

## Technical skills

| Area | Tools and technologies |
| :--- | :--- |
| **GPU & HPC** | NVIDIA H100 and A40, CUDA, MIG, NVML, DCGM, NCCL, NVLink, Fabric Manager, Slurm, BCM |
| **Containers** | Kubernetes deployment and troubleshooting, NVIDIA GPU Operator, K3s, RKE2, Rancher, Docker |
| **Automation** | Python, Bash, Ansible, Git, GitHub Actions, YAML |
| **Cloud & virtualization** | AWS (EC2, IAM), Proxmox VE, KVM, VMware vSphere, OpenStack, OpenNebula, GPU passthrough |
| **Systems & storage** | Linux (Ubuntu), systemd, Windows Server, RAID, LVM, NFS, SAN, system recovery |
| **Networking & edge** | Cisco routing and switching, TCP/IP, VLANs, 5G, edge systems, QoS and latency testing |
| **Hardware** | Dell PowerEdge, HPE ProLiant, GPU servers, PCIe, storage systems |

## Certifications

- **NVIDIA-Certified Professional** — AI Infrastructure (NCP-AII)
- **NVIDIA-Certified Associate** — AI Infrastructure and Operations (NCA-AIIO)
- **VMware Certified Professional** — Data Center Virtualization 2022 (VCP-DCV)
