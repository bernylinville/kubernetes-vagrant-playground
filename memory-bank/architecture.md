# Kubernetes 学习实验环境架构文档

**项目名称**: k8s-labs
**架构版本**: 1.0
**最后更新**: 2025-11-29

---

## 整体架构概述

本项目采用**模块化、分层、多环境隔离**的架构设计，提供三套完全独立的 Kubernetes 学习环境。

### 核心设计原则

1. **DRY (Don't Repeat Yourself)** - 公共配置集中管理
2. **单一职责原则 (SRP)** - 每个 Ansible 角色职责明确
3. **环境隔离** - 三套环境完全独立，互不干扰
4. **幂等性** - 所有自动化脚本可安全重复执行
5. **极简主义 (KISS)** - 避免过度设计，专注核心功能

---

## 项目目录结构

```
k8s-labs/
├── common/                         # 公共资源目录
│   └── roles/                      # Ansible 公共角色集合
│       ├── os-prep/                # 角色1: 操作系统基础准备
│       ├── kernel-tuning/          # 角色2: 内核参数调优
│       ├── ssh-trust/              # 角色3: SSH 免密互信
│       └── containerd/             # 角色4: 容器运行时安装
│
├── env-manual/                     # 环境A: 手动部署练习环境
│   ├── Vagrantfile                 # (待创建) Vagrant 配置
│   ├── hosts.yml                   # (待创建) Ansible Inventory
│   └── playbooks/                  # (待创建) Ansible Playbooks
│
├── env-kubeadm/                    # 环境B: Kubeadm 自动化环境
│   ├── Vagrantfile                 # (待创建)
│   └── playbooks/                  # (待创建)
│
└── env-binary/                     # 环境C: 二进制自动化环境
    ├── Vagrantfile                 # (待创建)
    └── playbooks/                  # (待创建)
```

---

## 核心组件架构

### 1. 公共角色层 (Common Roles)

位于 `common/roles/`，被所有三个环境共享。

#### 角色执行顺序与依赖关系

```
os-prep → kernel-tuning → ssh-trust → containerd → 环境特定部署
```

**依赖关系说明**:
- `kernel-tuning` 依赖 `os-prep` 提供的基础工具
- `ssh-trust` 需要网络和基础工具就绪
- `containerd` 需要内核模块和 sysctl 配置完成

---

## 关键文件说明

### 角色 1: os-prep (操作系统基础准备)

**路径**: `common/roles/os-prep/`

**文件列表**:
- `tasks/main.yml` - 主任务列表
- `defaults/main.yml` - 默认变量定义
- `handlers/main.yml` - 事件处理器
- `meta/main.yml` - 角色元数据

**核心任务**:
1. 永久禁用 Swap (swapoff -a + 修改 /etc/fstab)
2. 安装基础工具包 (curl, wget, git, vim, net-tools)
3. 配置系统时区 (默认 UTC)
4. 配置 /etc/hosts 添加所有集群节点解析

**幂等性保证**:
- 使用 `when: ansible_swaptotal_mb > 0` 避免重复执行 swapoff
- `lineinfile` 模块确保配置文件修改幂等

---

### 角色 2: kernel-tuning (内核参数调优)

**路径**: `common/roles/kernel-tuning/`

**文件列表**:
- `tasks/main.yml` - 主任务列表
- `defaults/main.yml` - 默认变量
- `handlers/main.yml` - 事件处理器
- `templates/k8s-sysctl.conf.j2` - sysctl 配置模板

**核心任务**:
1. 创建 /etc/modules-load.d/k8s.conf，确保开机自动加载模块
2. 立即加载 overlay 和 br_netfilter 内核模块
3. 部署 /etc/sysctl.d/k8s.conf 配置文件
4. 应用 sysctl 参数:
   - net.ipv4.ip_forward = 1 (启用 IP 转发)
   - net.bridge.bridge-nf-call-iptables = 1
   - net.bridge.bridge-nf-call-ip6tables = 1

**为什么需要这些参数**:
- overlay 模块: containerd 使用 OverlayFS 作为存储驱动
- br_netfilter 模块: Kubernetes CNI 网络插件需要桥接网络过滤
- ip_forward: Pod 跨节点通信必需
- bridge-nf-call-iptables: 确保桥接流量经过 iptables 规则

---

### 角色 3: ssh-trust (SSH 免密互信)

**路径**: `common/roles/ssh-trust/`

**文件列表**:
- `tasks/main.yml` - 主任务列表
- `defaults/main.yml` - 默认变量 (ssh_key_type, ssh_key_bits, ssh_key_path)
- `handlers/main.yml` - 事件处理器
- `meta/main.yml` - 角色元数据

**核心任务**:
1. 确保 /root/.ssh/ 目录存在且权限正确 (0700)
2. 在所有节点生成 SSH 密钥对 (RSA 2048 位)
3. 收集所有节点的公钥
4. 将所有公钥分发到每个节点的 authorized_keys
5. 配置 SSH 客户端禁用 host key 检查
6. 扫描并添加所有节点到 known_hosts
7. 测试 SSH 连通性

**安全考虑**:
- 仅在受信任的私有网络中使用
- 密钥对仅用于集群内通信

---

### 角色 4: containerd (容器运行时安装)

**路径**: `common/roles/containerd/`

**文件列表**:
- `tasks/main.yml` - 主任务列表
- `defaults/main.yml` - 默认变量 (版本号、下载 URL、安装路径)
- `handlers/main.yml` - 事件处理器 (Reload systemd, Restart containerd)
- `meta/main.yml` - 角色元数据

**核心任务**:

**下载阶段**:
1. 下载 containerd 2.2.0 tarball
2. 下载 runc 1.4.0 二进制
3. 下载 CNI plugins 1.8.0 tarball
4. 下载 containerd.service systemd 服务文件

**安装阶段**:
1. 解压 containerd 到 /usr/local/ (生成 /usr/local/bin/containerd)
2. 安装 runc 到 /usr/local/sbin/runc
3. 创建 /opt/cni/bin/ 并解压 CNI 插件

**配置阶段**:
1. 部署 systemd service 文件
2. 创建 /etc/containerd/ 配置目录
3. 生成默认配置: containerd config default > /etc/containerd/config.toml
4. **关键修改**: 启用 SystemdCgroup = true (Kubernetes 要求)

**启动阶段**:
1. systemctl daemon-reload
2. systemctl enable --now containerd
3. 验证服务状态为 active (running)

**幂等性保证**:
- 使用 stat 模块检查二进制文件是否已存在
- 使用 creates 参数避免重复下载
- 配置文件修改使用 lineinfile 模块

---

## 环境隔离层

三个环境完全独立，采用不同的 Kubernetes 部署方式:

| 环境 | 目录 | 部署方式 | 学习目标 |
|------|------|---------|----------|
| 环境A | env-manual/ | 纯净基础环境 | 手动练习 kubeadm 或 Hard Way |
| 环境B | env-kubeadm/ | Ansible + Kubeadm | 学习标准自动化部署 |
| 环境C | env-binary/ | Ansible + 二进制 | 深入理解组件通信与证书 |

**网络规划**:
```
192.168.100.0/24 (Libvirt 私有网络)
├── 192.168.100.10  (VIP - 高可用虚 IP，环境 A 不使用)
├── 192.168.100.11  k8s-master-1 (2 vCPU, 2GB RAM)
├── 192.168.100.12  k8s-master-2 (2 vCPU, 2GB RAM)
├── 192.168.100.13  k8s-master-3 (2 vCPU, 2GB RAM)
├── 192.168.100.21  k8s-worker-1 (2 vCPU, 4GB RAM)
└── 192.168.100.22  k8s-worker-2 (2 vCPU, 4GB RAM)
```

---

## 性能与资源规划

### 单环境资源占用

| 节点类型 | 数量 | 单台配置 | 小计 |
|---------|------|---------|------|
| Master | 3 | 2 vCPU, 2GB RAM | 6GB |
| Worker | 2 | 2 vCPU, 4GB RAM | 8GB |
| 总计 | 5 | - | 14GB RAM |

### 宿主机资源分配

- 总内存: 32GB
- 可用内存: 约 22GB (扣除系统占用)
- 单环境占用: 14GB
- 最大并发环境: 1 个
- 三环境总需求: 42GB (超出限制，不可同时运行)

---

## 测试与验证策略

### 角色级验证

**os-prep 验证**:
```bash
swapon --show                    # 应无输出
which curl wget git vim          # 应全部有输出
timedatectl | grep "Time zone"   # 应显示 UTC
```

**kernel-tuning 验证**:
```bash
lsmod | grep overlay             # 应有输出
lsmod | grep br_netfilter        # 应有输出
sysctl net.ipv4.ip_forward       # 应返回 1
```

**ssh-trust 验证**:
```bash
ssh k8s-worker-1 'hostname'      # 应免密登录成功
```

**containerd 验证**:
```bash
systemctl status containerd      # 应显示 active (running)
containerd --version             # 应显示 v2.2.0
runc --version                   # 应显示 1.4.0
ls /opt/cni/bin/ | wc -l         # 应 > 10
```

---

## 故障排查

### 常见问题与解决方案

**1. Swap 未禁用**
- 检查 /etc/fstab 是否有 swap 条目
- 手动执行 swapoff -a

**2. 内核模块加载失败**
- 检查内核版本是否支持 overlay 和 br_netfilter
- 执行 modprobe overlay 手动加载

**3. containerd 启动失败**
- 检查日志: journalctl -u containerd -n 50
- 验证配置文件: containerd config dump

**4. SSH 免密登录失败**
- 检查 /root/.ssh/authorized_keys 权限 (0600)
- 检查 /root/.ssh/ 目录权限 (0700)

---

## 后续开发计划

根据 implementation-plan.md，架构将在后续阶段演进:

### 第二阶段 (待开始)
- 创建 env-manual/Vagrantfile
- 定义 Libvirt provider 配置
- 配置静态 IP 网络

### 第三阶段
- 实现四个公共角色的完整任务
- 编写 Jinja2 模板文件
- 实现幂等性保证

### 第四阶段
- 整合 Vagrant + Ansible
- 端到端部署测试
- 验证脚本编写

---

**文档维护**: 每完成一个实施阶段，必须更新本文档的相应章节。
**最后审阅**: 2025-11-29
