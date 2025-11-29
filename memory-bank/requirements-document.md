# Kubernetes 学习实验环境需求文档 (Requirements Document)

**文件名**: `requirements-document.md`
**版本**: 1.0
**宿主系统**: Ubuntu 24.04 LTS
**工具链**: Vagrant, Libvirt (KVM), Ansible

## 1. 项目概述 (Project Overview)

在 Ubuntu 24.04 宿主机上，利用 Vagrant 和 Libvirt 快速构建基于 **Debian 13 (Trixie)** 的 Kubernetes 学习集群。项目需包含三套相互独立的实验环境，分别覆盖手动部署、自动化 Kubeadm 部署及自动化二进制部署的学习场景。

## 2. 宿主机硬件资源 (Host Specifications)

- **CPU**: AMD Ryzen 7 5700X (8C/16T)
- **RAM**: 32 GiB (当前可用约 22 GiB)
- **Disk**: NVMe SSD (Data 分区空间充足)
- **Network**: 本地网段 192.168.50.0/24

## 3. 虚拟机集群架构 (Cluster Topology)

所有环境均需遵循以下统一的拓扑结构：

| 节点角色          | 主机名               | 数量 | 推荐配置 (单台)   | 操作系统  |
| :---------------- | :------------------- | :--- | :---------------- | :-------- |
| **Control Plane** | `k8s-master-1` ~ `3` | 3    | 2 vCPU, 2GB RAM   | Debian 13 |
| **Worker Node**   | `k8s-worker-1` ~ `2` | 2    | 2 vCPU, 4GB RAM\* | Debian 13 |

_> 注：Worker 节点内存稍大以便运行业务 Pod。总内存占用约 14GB，宿主机负载在安全范围内。_

## 4. 详细环境需求 (Environment Scenarios)

### 环境 A：纯净基础环境 (Environment A: Bare Infrastructure)

- **目标**: 用于手动练习 `kubeadm` 或 `Hard Way` 二进制手动安装。
- **Vagrant 行为**:
  - 仅负责拉起 5 台虚拟机。
  - 配置好静态 IP 网络和 SSH 互信。
  - **不预装** 任何 Kubernetes 组件。
  - Ansible 仅用于基础系统配置（如：关闭 Swap、安装 Docker/Containerd 依赖、配置内核模块），不涉及 K8s 部署。

### 环境 B：Ansible + Kubeadm 自动化部署 (Environment B: Auto-Kubeadm)

- **目标**: 学习编写 Ansible Playbook 以及快速获得标准 K8s 集群。
- **Vagrant 行为**:
  - 拉起虚拟机后，自动调用 Ansible Provisioner。
- **Ansible 行为**:
  - 使用 `kubeadm` 工具链。
  - 自动初始化第一个 Master 节点。
  - 自动将剩余 Control Plane 加入集群（配置 HAProxy/Keepalived 可选）。
  - 自动将 Worker 节点加入集群。
  - 安装 CNI 插件 (如 Calico)。

### 环境 C：Ansible + 二进制自动化部署 (Environment C: Auto-Binary)

- **目标**: 深入理解 K8s 组件间通信原理、证书生成与服务配置。
- **Vagrant 行为**:
  - 拉起虚拟机后，自动调用 Ansible Provisioner。
- **Ansible 行为**:
  - 分发自签 CA 证书与各组件证书。
  - 以 Systemd 服务方式部署 `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`。
  - 在 Worker 节点部署 `kubelet`, `kube-proxy`。
  - 验证集群状态为 Ready。

## 5. 网络规划 (Network Plan)

使用 Libvirt 私有网络，避免与宿主机局域网冲突。

- **管理网段**: `192.168.100.0/24` (示例)
- **Master IP**: `192.168.100.11` - `13`
- **Worker IP**: `192.168.100.21` - `22`
- **VIP (高可用虚 IP)**: `192.168.100.10` (仅用于环境 B/C)

## 6. 目录结构规划 (Directory Structure)

建议将三个环境分开管理，避免配置混淆：

```text
k8s-labs/
├── common/             # 公共 Ansible Roles (系统初始化等)
├── env-manual/         # 环境 A
│   └── Vagrantfile
├── env-kubeadm/        # 环境 B
│   ├── Vagrantfile
│   └── playbooks/
└── env-binary/         # 环境 C
    ├── Vagrantfile
    └── playbooks/
```

## 7. 关键配置要求 (Key Configuration)

1.  **Box 来源**: 使用 `alvistack/debian-13`。
2.  **Swap 设置**: 自动关闭所有节点的 Swap。
3.  **内核模块**: 自动加载 `br_netfilter`, `overlay` 并配置 `net.ipv4.ip_forward=1`。
