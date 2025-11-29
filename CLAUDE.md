# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个 Kubernetes 学习实验环境项目,旨在通过 Vagrant + Libvirt (KVM) + Ansible 在 Ubuntu 24.04 宿主机上构建三套独立的 K8s 学习集群:

- **环境 A (env-manual)**: 纯净基础环境,用于手动部署练习
- **环境 B (env-kubeadm)**: Ansible + Kubeadm 自动化部署
- **环境 C (env-binary)**: Ansible + 二进制自动化部署

## 技术栈核心组件

### 基础设施层

- **虚拟化**: KVM (Libvirt) + Vagrant + vagrant-libvirt 插件
- **Guest OS**: Debian 13 (Trixie) - Box: `alvistack/debian-13`
- **配置管理**: Ansible (无 Agent,基于 SSH)

### Kubernetes 组件

- **K8s 版本**: v1.34.x (最新稳定版)
- **容器运行时**: containerd v2.2+ (不使用 Docker)
- **底层运行时**: runc
- **CNI 网络**: Calico v3.31+ (支持 NetworkPolicy)
- **Service 网络**: IPVS 模式 (kube-proxy)

### 高可用组件 (用于 env-B/C)

- **VIP 管理**: Keepalived (VRRP 协议)
- **API 负载均衡**: HAProxy (Layer 4 TCP)

### 工具链

- **证书生成** (env-C): cfssl / cfssljson
- **调试工具**: crictl, dig, ipvsadm

## 集群拓扑

每个环境包含 5 台虚拟机:

| 节点角色      | 主机名            | 数量 | 配置            | 总资源占用 |
| ------------- | ----------------- | ---- | --------------- | ---------- |
| Control Plane | k8s-master-{1..3} | 3    | 2 vCPU, 2GB RAM | 6 GB       |
| Worker Node   | k8s-worker-{1..2} | 2    | 2 vCPU, 4GB RAM | 8 GB       |

**总计**: 约 14 GB RAM (宿主机 32 GB,安全范围内)

### 网络规划

- **管理网段**: 192.168.100.0/24
- **Master 节点**: 192.168.100.11 - 13
- **Worker 节点**: 192.168.100.21 - 22
- **VIP** (高可用): 192.168.100.10

## 项目目录结构

```
k8s-labs/
├── common/             # 公共 Ansible Roles (系统初始化、关闭 Swap、内核模块等)
├── env-manual/         # 环境 A - 手动部署练习
│   └── Vagrantfile
├── env-kubeadm/        # 环境 B - Kubeadm 自动化
│   ├── Vagrantfile
│   └── playbooks/
└── env-binary/         # 环境 C - 二进制自动化
    ├── Vagrantfile
    └── playbooks/
```

## Spec Workflow 工作流

项目使用 **MCP Spec Workflow** 系统管理需求和设计文档:

### 核心文件

- `requirements-document.md`: 需求文档 (已创建)
- `tech-stack.md`: 技术栈文档 (已创建)

### Spec 工作流目录

- `.spec-workflow/templates/`: 默认模板
- `.spec-workflow/user-templates/`: 用户自定义模板 (优先级更高)
- `.spec-workflow/specs/`: 功能规范文档
- `.spec-workflow/steering/`: 项目指导文档
- `.spec-workflow/approvals/`: 审批记录
- `.spec-workflow/archive/`: 归档文档

### MCP 工具使用

本项目集成了 `mcp__spec-workflow` MCP 服务器,提供以下工具:

1. **spec-workflow-guide**: 加载规范工作流指南
2. **steering-guide**: 加载项目指导文档创建指南
3. **spec-status**: 查看规范进度
4. **approvals**: 管理审批请求
5. **log-implementation**: 记录实施细节

## 关键配置要求

### 系统初始化 (所有环境必须)

1. 关闭所有节点的 Swap
2. 加载内核模块: `br_netfilter`, `overlay`
3. 配置内核参数: `net.ipv4.ip_forward=1`
4. 配置 SSH 互信
5. 安装容器运行时依赖

### 环境 A (纯净基础)

- **仅** 拉起虚拟机和基础系统配置
- **不预装** 任何 Kubernetes 组件
- 用于手动练习 `kubeadm` 或 Hard Way 部署

### 环境 B (Kubeadm 自动化)

Ansible Playbook 需要实现:

1. 使用 kubeadm 初始化第一个 Master 节点
2. 将剩余 Control Plane 加入集群
3. 配置 HAProxy/Keepalived (可选)
4. 将 Worker 节点加入集群
5. 安装 CNI 插件 (Calico)

### 环境 C (二进制自动化)

Ansible Playbook 需要实现:

1. 使用 cfssl 分发自签 CA 证书和组件证书
2. 以 Systemd 服务部署 etcd, kube-apiserver, kube-controller-manager, kube-scheduler
3. 在 Worker 部署 kubelet, kube-proxy
4. 验证集群状态为 Ready

## 设计原则

- **极简**: 避免过度设计,仅实现当前明确需求 (YAGNI)
- **健壮**: 使用工业标准组件,确保稳定性
- **纯净**: Debian 比 Ubuntu 更轻量,避免 Snap/Cloud-init 复杂性
- **现代化**: 直接使用 containerd,不依赖已弃用的 Dockershim

## 版本锁定建议

```yaml
Host OS: Ubuntu 24.04 LTS
Vagrant: 2.4+
Guest OS: Debian 13.2 (Trixie)
Kernel: 6.12.x
Kubernetes: v1.34.0
Etcd: v3.5.25
Containerd: 2.2.0
Calico: v3.31.2
```

## 常见命令参考

### Vagrant 操作

```bash
# 启动虚拟机
vagrant up

# SSH 登录节点
vagrant ssh <node-name>

# 查看状态
vagrant status

# 销毁环境
vagrant destroy -f

# 重新配置 (仅 provision)
vagrant provision
```

### Ansible 操作

```bash
# 测试连通性
ansible all -i inventory -m ping

# 执行 playbook
ansible-playbook -i inventory playbooks/site.yml

# 检查语法
ansible-playbook --syntax-check playbooks/site.yml
```

### Kubernetes 调试

```bash
# 查看节点状态
kubectl get nodes

# 查看 Pod 网络
crictl pods

# 检查 IPVS 规则
ipvsadm -Ln

# DNS 测试
dig kubernetes.default.svc.cluster.local @<coredns-ip>
```

## 注意事项

1. **资源限制**: 宿主机 32GB RAM,可用约 22GB,三套环境会占用约 42GB,不可同时运行全部环境
2. **网络隔离**: 使用 Libvirt 私有网络 (192.168.100.0/24),避免与宿主机局域网冲突
3. **SSH 密钥**: Vagrant 会自动生成 `.vagrant/machines/` 下的私钥,保持目录完整性
4. **镜像加速**: 考虑配置国内容器镜像加速器 (如 mirrors.aliyun.com)

## 重要提示：

- 写任何代码前必须完整阅读 memory-bank/@architecture.md（包含完整数据库结构）
- 写任何代码前必须完整阅读 memory-bank/@game-design-document.md
- 每完成一个重大功能或里程碑后，必须更新 memory-bank/@architecture.md
