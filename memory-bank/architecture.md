# Kubernetes 学习实验环境架构文档

**项目名称**: k8s-labs
**架构版本**: 1.1
**最后更新**: 2025-11-29 13:25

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
│       ├── os-prep/                # 角色1: 操作系统基础准备 (骨架)
│       ├── kernel-tuning/          # 角色2: 内核参数调优 (骨架)
│       ├── ssh-trust/              # 角色3: SSH 免密互信 (骨架)
│       └── containerd/             # 角色4: 容器运行时安装 (骨架)
│
├── env-manual/                     # 环境A: 手动部署练习环境 ✅
│   ├── Vagrantfile                 # ✅ Vagrant 配置 (4.8KB, 127 行)
│   ├── ansible.cfg                 # ✅ Ansible 配置文件 (1.5KB) - 角色路径管理
│   ├── hosts.yml                   # ✅ Ansible Inventory (2.5KB, 86 行)
│   └── playbooks/                  # ✅ Ansible Playbooks
│       ├── main.yml                #    主入口 Playbook (786 字节)
│       ├── prepare.yml             #    系统准备 Playbook (2.0KB)
│       └── deploy.yml              #    容器运行时部署 Playbook (2.3KB)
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

## 环境 A 配置文件详解

### 文件 0: env-manual/ansible.cfg

**路径**: `env-manual/ansible.cfg`
**大小**: 1.5KB
**格式**: INI (Ansible 配置文件)

**核心功能**: 配置 Ansible 运行参数和角色搜索路径

**关键配置段**:

**1. 角色路径管理**
```ini
[defaults]
roles_path = ../common/roles
```

**作用**:
- 消除 playbook 中的相对路径引用 (`../../common/roles/`)
- 允许使用简洁的角色名称: `role: containerd`
- 符合 Ansible 最佳实践，通过 ansible-lint 检查

**2. Inventory 配置**
```ini
inventory = hosts.yml
```

**作用**:
- 默认使用当前目录的 hosts.yml 作为主机清单
- 执行 playbook 时无需手动指定 `-i hosts.yml`

**3. SSH 连接优化**
```ini
host_key_checking = False
timeout = 30
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

**作用**:
- `host_key_checking = False`: 禁用主机密钥检查 (仅实验环境)
- `timeout = 30`: SSH 连接超时时间
- `ControlMaster`: 启用 SSH 连接复用，提高执行速度

**4. 性能优化**
```ini
forks = 10
callback_whitelist = timer, profile_tasks
```

**作用**:
- `forks = 10`: 并行执行任务的最大进程数
- `callback_whitelist`: 启用执行时间统计插件

**为什么需要 ansible.cfg**:

**问题场景**:
```yaml
# 不符合最佳实践 ❌
roles:
  - role: ../../common/roles/containerd
```

**解决方案**:
```yaml
# 符合最佳实践 ✅
roles:
  - role: containerd
```

**架构优势**:
1. **DRY 原则**: 角色路径集中管理，避免在每个 playbook 中重复
2. **可维护性**: 调整目录结构只需修改 ansible.cfg，无需修改所有 playbook
3. **可读性**: 角色引用简洁明了，降低认知负担
4. **标准化**: 符合 Ansible 社区最佳实践和工业标准

**配置优先级** (由高到低):
1. 环境变量 (ANSIBLE_*)
2. **当前目录 ansible.cfg** ← 本项目使用
3. 用户主目录 ~/.ansible.cfg
4. 全局配置 /etc/ansible/ansible.cfg

---

### 文件 1: env-manual/Vagrantfile

**路径**: `env-manual/Vagrantfile`
**大小**: 4814 字节 (127 行)
**语言**: Ruby (Vagrant DSL)

**核心功能**:
1. **节点定义** - 使用数组结构定义 5 个虚拟机节点
2. **Libvirt 提供商配置** - KVM 虚拟化、CPU 透传、virtio 设备
3. **网络配置** - Libvirt 私有网络、静态 IP 分配、NAT 转发
4. **Ansible 集成** - 在最后节点触发 Ansible Provisioner

**关键配置**:
```ruby
# 节点定义
NODES = [
  { hostname: "k8s-master-1", ip: "192.168.100.11", memory: 2048, cpus: 2 },
  # ... 其他节点
]

# Libvirt 提供商
config.vm.provider :libvirt do |libvirt|
  libvirt.driver = "kvm"
  libvirt.cpu_mode = "host-passthrough"  # 性能优化
  libvirt.machine_type = "q35"           # 现代化机器类型
end

# Ansible Provisioner (仅在最后节点运行)
if index == NODES.length - 1
  cfg.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbooks/main.yml"
    ansible.become = true
  end
end
```

**设计亮点**:
- DRY 原则: 使用循环生成节点配置，避免重复
- 性能优化: CPU host-passthrough、virtio 设备
- 效率优化: Ansible 仅在最后节点运行，并行操作所有节点

---

### 文件 2: env-manual/hosts.yml

**路径**: `env-manual/hosts.yml`
**大小**: 2527 字节 (86 行)
**格式**: YAML (Ansible Inventory)

**核心功能**:
1. **主机清单** - 定义所有节点的 IP 地址和元数据
2. **主机组** - 逻辑分组 (masters, workers, k8s_cluster)
3. **全局变量** - SSH 连接、集群网络、系统配置

**主机组结构**:
```yaml
all:
  hosts:
    k8s-master-1:
      ansible_host: 192.168.100.11
      node_role: master
    # ... 其他节点

  children:
    masters:      # Control Plane 节点组
      hosts: [k8s-master-1, k8s-master-2, k8s-master-3]
    workers:      # Worker 节点组
      hosts: [k8s-worker-1, k8s-worker-2]
    k8s_cluster:  # 所有节点
      children: [masters, workers]

  vars:
    ansible_user: vagrant
    ansible_ssh_private_key_file: ~/.vagrant.d/insecure_private_key
    cluster_network: "192.168.100.0/24"
```

**设计亮点**:
- 分层结构: 使用 children 嵌套实现逻辑分组
- 元数据丰富: 每个节点包含角色、索引等自定义变量
- 变量集中: 全局变量避免重复配置

---

### 文件 3: env-manual/playbooks/main.yml

**路径**: `env-manual/playbooks/main.yml`
**大小**: 786 字节
**格式**: YAML (Ansible Playbook)

**核心功能**: 主入口 Playbook，编排执行顺序

**执行流程**:
```yaml
# 阶段 1: 系统准备 + SSH 互信
- import_playbook: prepare.yml

# 阶段 2: 容器运行时部署
- import_playbook: deploy.yml
```

**设计亮点**:
- 清晰分离: 准备阶段与部署阶段独立
- 便于调试: 可单独执行某个阶段
- 注释完善: 包含使用说明和命令示例

---

### 文件 4: env-manual/playbooks/prepare.yml

**路径**: `env-manual/playbooks/prepare.yml`
**大小**: 2018 字节
**格式**: YAML (Ansible Playbook)

**核心功能**: 系统级初始化配置和 SSH 互信设置

**角色执行顺序**:
```yaml
roles:
  1. os-prep       # 操作系统基础准备
  2. kernel-tuning # 内核参数调优
  3. ssh-trust     # SSH 免密互信
```

**注**: 由于配置了 ansible.cfg 中的 `roles_path = ../common/roles`，角色引用无需使用相对路径

**关键配置**:
```yaml
- name: Prepare all nodes for Kubernetes (OS + Kernel + SSH)
  hosts: all
  become: true
  gather_facts: true
  any_errors_fatal: true  # 任意节点失败立即中断

  roles:
    - role: os-prep
      tags: [os-prep, base]
    # ... 其他角色

  post_tasks:
    - name: Display preparation summary
      ansible.builtin.debug:
        msg: "系统准备阶段完成! 节点: {{ inventory_hostname }}"
```

**设计亮点**:
- 错误处理: any_errors_fatal 确保集群一致性
- 标签支持: 可选择性执行特定角色
- 后置验证: 显示准备摘要，便于确认

---

### 文件 5: env-manual/playbooks/deploy.yml

**路径**: `env-manual/playbooks/deploy.yml`
**大小**: 2298 字节
**格式**: YAML (Ansible Playbook)

**核心功能**: 部署 containerd、runc、CNI 插件

**角色执行**:
```yaml
roles:
  - role: containerd
    tags: [containerd, runtime]
```

**注**: 角色路径通过 ansible.cfg 配置管理，无需使用 `../../common/roles/` 前缀

**后置验证任务**:
```yaml
post_tasks:
  - name: Verify containerd installation
    ansible.builtin.command: containerd --version
    register: containerd_version_output
    failed_when: containerd_version_output.rc != 0

  - name: Verify runc installation
    ansible.builtin.command: runc --version

  - name: Verify containerd service status
    ansible.builtin.systemd:
      name: containerd
      state: started
    register: containerd_status
    failed_when: containerd_status.status.ActiveState != "active"

  - name: Display deployment summary
    ansible.builtin.debug:
      msg: |
        容器运行时部署完成!
        Containerd 版本: {{ containerd_version_output.stdout }}
        服务状态: {{ containerd_status.status.ActiveState }}
```

**设计亮点**:
- 完整验证: 版本检查 + 服务状态检查
- 失败即停: 使用 failed_when 确保安装成功
- 信息透明: 显示部署摘要，包含版本和状态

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

### 第二阶段 (已完成) ✅
- ✅ 创建 env-manual/Vagrantfile
- ✅ 定义 Libvirt provider 配置
- ✅ 配置静态 IP 网络
- ✅ 创建 Ansible Inventory 和 Playbooks
- ✅ 集成 Vagrant + Ansible Provisioner

### 第三阶段 (进行中)
- [ ] 实现 os-prep 角色完整任务
- [ ] 实现 kernel-tuning 角色完整任务
- [ ] 实现 ssh-trust 角色完整任务
- [ ] 实现 containerd 角色完整任务
- [ ] 编写 Jinja2 模板文件
- [ ] 实现幂等性保证

### 第四阶段
- [ ] 整合 Vagrant + Ansible
- [ ] 端到端部署测试
- [ ] 验证脚本编写

### 第五阶段
- [ ] 幂等性测试 (重复执行验证)
- [ ] 错误处理策略验证
- [ ] 编写故障排查文档

---

## 架构演进历史

### v1.2 (2025-11-29 14:30)
- **新增**: ansible.cfg 配置文件 (角色路径管理)
- **优化**: 修复 ansible-lint 警告 - 消除角色路径引用
- **优化**: playbook 中角色引用简化 (4 处修改)
- **架构**: 添加 Ansible 配置层级优先级说明
- **最佳实践**: 符合 Ansible 社区规范和工业标准

### v1.1 (2025-11-29 13:25)
- **新增**: 环境 A 配置文件 (Vagrantfile, hosts.yml, playbooks)
- **新增**: 5 个文件的详细架构说明
- **优化**: 统一布尔值规范 (true/false)
- **优化**: 添加镜像凭据说明注释

### v1.0 (2025-11-29 13:00)
- **初始**: 项目骨架创建
- **初始**: 4 个公共 Ansible 角色目录结构
- **初始**: 架构文档初版

---

**文档维护**: 每完成一个实施阶段，必须更新本文档的相应章节。
**最后审阅**: 2025-11-29 14:30
