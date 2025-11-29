# Kubernetes 学习实验环境技术栈 (Tech Stack)

**文件名**: `tech-stack.md`
**原则**: 极简 (Simplest) & 健壮 (Robust)
**适用场景**: K8s 手动/Kubeadm/二进制 部署实验

## 1. 基础设施层 (Infrastructure)

这套组合利用 Linux 原生能力，性能损耗最小，稳定性最高。

| 组件               | 选型                   | 理由                                                                               |
| :----------------- | :--------------------- | :--------------------------------------------------------------------------------- |
| **虚拟化引擎**     | **KVM (Libvirt)**      | Linux 内核原生虚拟化，比 VirtualBox 在 Linux 上更稳定、性能更强（支持 CPU 透传）。 |
| **编排工具**       | **Vagrant**            | 简单的声明式虚拟机管理，只需一个文件即可定义集群。                                 |
| **Vagrant 插件**   | `vagrant-libvirt`      | 连接 Vagrant 与 KVM 的桥梁。                                                       |
| **基础镜像 (Box)** | **Debian 13 (Trixie)** | 推荐 Box: `alvistack/debian-13`。                                                  |

## 2. Kubernetes 核心组件 (Core Components)

去除了过时的 Docker 依赖，采用社区标准方案。

| 组件             | 选型           | 版本策略                   | 理由                                                                                                 |
| :--------------- | :------------- | :------------------------- | :--------------------------------------------------------------------------------------------------- |
| **Kubernetes**   | **v1.34.x**    | 最新稳定版 (Latest Stable) | 既能学到新特性，又拥有较好的社区支持周期。                                                           |
| **容器运行时**   | **containerd** | v2.2+                      | K8s 官方推荐运行时，比 Docker 轻量，且是学习 CRI (Container Runtime Interface) 的标准对象。          |
| **底层运行时**   | **runc**       | System Default             | 工业标准 OCI 运行时。                                                                                |
| **CNI (网络)**   | **Calico**     | v3.31+                     | 既支持简单的 VXLAN 模式，也支持 BGP。相比 Flannel 更健壮，且支持 NetworkPolicy（生产环境必备知识）。 |
| **Service 网络** | **IPVS**       | N/A                        | 在 `kube-proxy` 中开启。比 iptables 模式性能更强，且是生产环境优选，适合学习排错。                   |

## 3. 高可用与负载均衡 (HA & Load Balancing)

用于 `env-kubeadm` 和 `env-binary` 环境的 Control Plane 高可用。

| 组件             | 选型           | 理由                                                                                           |
| :--------------- | :------------- | :--------------------------------------------------------------------------------------------- |
| **VIP 管理**     | **Keepalived** | 简单、经典。通过 VRRP 协议在 Master 节点间漂移 VIP。                                           |
| **API 负载均衡** | **HAProxy**    | 极简的配置即可实现 Layer 4 (TCP) 的 APIServer 负载均衡。比 Nginx 在 TCP 转发上更纯粹、更稳健。 |

## 4. 自动化与工具链 (Automation & Tools)

| 组件         | 选型                       | 理由                                                                                                               |
| :----------- | :------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **配置管理** | **Ansible**                | 无 Agent，基于 SSH。对于学习部署逻辑而言，Playbook 比 Terraform 更易读、易调试。                                   |
| **证书工具** | **cfssl / cfssljson**      | **用于环境 C (二进制)**。相比 OpenSSL 复杂的命令行参数，CFSSL 使用 JSON 配置生成证书，不易出错，更适合自动化脚本。 |
| **调试工具** | `crictl`, `dig`, `ipvsadm` | 预装在基础镜像中，用于排查容器、DNS 和 kube-proxy 问题。                                                           |

## 5. 软件版本清单 (Bill of Materials)

为了确保环境“健壮”，建议锁定以下核心版本（示例）：

- **Host OS**: Ubuntu 24.04 LTS
- **Vagrant**: 2.4+
- **Guest OS**: Debian 13.2 (Trixie)
- **Kernel**: 6.12.x
- **Kubernetes**: v1.34.0
- **Etcd**: v3.5.25
- **Containerd**: 2.2.0
- **Calico**: v3.31.2

## 6. 为什么不选其他方案？

- **为什么不用 Ubuntu 作为 Guest OS?**
  - Ubuntu 较重（Snap, Cloud-init 复杂）。Debian 更纯净，启动更快，更适合资源受限的本地 5 节点集群。
- **为什么不用 Docker?**
  - Kubernetes 已弃用 Dockershim。直接使用 Containerd 路径更短，更符合现代 K8s 架构（调用链：Kubelet -> CRI -> Containerd -> OCI -> Runc）。
- **为什么不用 Cilium?**

  - Cilium 基于 eBPF，虽然强大但内核要求高且配置复杂。Calico 是学习标准 CNI 网络的“最稳健”平衡点。
