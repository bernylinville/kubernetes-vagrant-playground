# Kubernetes 实验环境实施计划 (Phase 1: 基础架构与环境 A)

**目标**: 搭建基于 Ubuntu 24.04 宿主机、Vagrant + Libvirt 技术栈的 Debian 13 虚拟机集群，并完成所有节点的系统级初始化。

## 第一阶段：项目初始化与目录结构

### 步骤 1.1: 创建项目目录结构

- **指令**: 按照需求文档规划，在工作区根目录下创建主项目文件夹。在其中建立用于存放公共 Ansible 代码的目录，以及三个独立环境（手动、Kubeadm、二进制）的子目录。
- **验证**: 运行目录树查看命令，确认存在 `common/`、`env-manual/`、`env-kubeadm/` 和 `env-binary/` 文件夹。

### 步骤 1.2: 初始化公共 Ansible 角色结构

- **指令**: 在公共目录下的 `roles` 子目录中，创建四个基础角色文件夹，每个角色遵循标准 Ansible 目录结构：
  1.  **os-prep**: 操作系统基础设置（Swap, Timezone, 基础工具）
  2.  **kernel-tuning**: 内核参数与模块加载（IPVS, Forwarding, br_netfilter, overlay）
  3.  **ssh-trust**: SSH 互信配置（宿主机到节点 + 节点间免密登录）
  4.  **containerd**: 容器运行时二进制安装（containerd, runc, CNI plugins）

- **标准角色目录结构**（以 `os-prep` 为例）：
  ```
  common/roles/os-prep/
  ├── tasks/
  │   └── main.yml          # 主任务入口
  ├── defaults/
  │   └── main.yml          # 默认变量定义
  ├── templates/            # Jinja2 模板文件（如有需要）
  │   └── sysctl.conf.j2
  └── meta/
      └── main.yml          # 角色依赖声明（可选）
  ```

- **验证**: 确认 `common/roles/` 下包含 `os-prep`、`kernel-tuning`、`ssh-trust`、`containerd` 四个目录，每个目录至少包含 `tasks/main.yml` 和 `defaults/main.yml`。

---

## 第二阶段：Vagrant 基础定义 (针对环境 A)

### 步骤 2.1: 定义 Vagrant 全局变量与 Box

- **指令**: 在 `env-manual/` 目录下创建 `Vagrantfile` 配置文件。设置基础镜像为文档指定的 `alvistack/debian-13`。定义一个包含所有节点（3 个 Master，2 个 Worker）配置信息的数组或数据结构，包含主机名、IP 地址（使用 `192.168.100.x` 网段）和内存/CPU 规格。

- **文件位置**：
  - Vagrantfile: `env-manual/Vagrantfile`
  - Inventory: `env-manual/hosts.yml`（需版本控制）
  - Playbooks: `env-manual/playbooks/main.yml`（入口）
    - `env-manual/playbooks/prepare.yml`（系统准备 + SSH 互信）
    - `env-manual/playbooks/deploy.yml`（容器运行时等组件部署）

- **验证**: 检查配置文件，确认 Master 节点配置为 2vCPU/2GB RAM，Worker 节点为 2vCPU/4GB RAM，且 IP 地址与需求文档一致。

### 步骤 2.2: 配置 Libvirt 提供商参数

- **指令**: 在 Vagrant 配置文件中，针对默认提供商（Libvirt）进行详细配置。指令包括：设置驱动为 KVM，配置 CPU 模式为 "host-passthrough"（以支持嵌套虚拟化性能），并指定存储池名称（如 default）。
- **验证**: 运行 Vagrant 语法检查命令（如 `vagrant validate`），确保无语法错误。

### 步骤 2.3: 定义网络策略

- **指令**: 配置 Vagrant 网络，禁用默认的 DHCP 转发端口（如果不需要），并显式定义私有网络，指定静态 IP 地址和子网掩码，确保所有节点处于同一管理网段。
- **验证**: 审查配置，确保定义的网段为 `192.168.100.0/24`，且未与宿主机物理局域网冲突。

---

## 第三阶段：Ansible 公共角色实现 (Common Roles)

### 步骤 3.1: 实现操作系统基础准备 (OS Prep)

- **角色**: `common/roles/os-prep`
- **指令**: 编写 Ansible 任务（`tasks/main.yml`），执行以下操作：
  1.  永久禁用 Swap（修改 `/etc/fstab` 并执行 `swapoff -a`）。
  2.  安装基础工具包（`curl`, `wget`, `git`, `vim`, `net-tools`）。
  3.  配置系统时区和语言环境（可选，建议 UTC）。
- **变量定义** (`defaults/main.yml`):
  ```yaml
  os_prep_packages:
    - curl
    - wget
    - git
    - vim
    - net-tools
  os_prep_timezone: "UTC"
  ```

- **完整代码示例** (`tasks/main.yml`):
  ```yaml
  ---
  # ========================================
  # OS Prep Role - 操作系统基础准备
  # ========================================

  - name: Disable swap immediately
    ansible.builtin.command: swapoff -a
    when: ansible_swaptotal_mb > 0
    changed_when: false

  - name: Remove swap entries from /etc/fstab
    ansible.builtin.lineinfile:
      path: /etc/fstab
      regexp: '^[^#].*\sswap\s'
      state: absent
    notify: Verify swap disabled

  - name: Update apt cache
    ansible.builtin.apt:
      update_cache: true
      cache_valid_time: 3600
    when: ansible_os_family == "Debian"

  - name: Install base system packages
    ansible.builtin.apt:
      name: "{{ os_prep_packages }}"
      state: present
      update_cache: false
    when: ansible_os_family == "Debian"

  - name: Set system timezone
    community.general.timezone:
      name: "{{ os_prep_timezone }}"
    notify: Display timezone info

  - name: Ensure /etc/hosts contains all cluster nodes
    ansible.builtin.blockinfile:
      path: /etc/hosts
      block: |
        192.168.100.11 k8s-master-1
        192.168.100.12 k8s-master-2
        192.168.100.13 k8s-master-3
        192.168.100.21 k8s-worker-1
        192.168.100.22 k8s-worker-2
      marker: "# {mark} ANSIBLE MANAGED K8S HOSTS"
      create: true
  ```

- **Handlers 定义** (`handlers/main.yml`):
  ```yaml
  ---
  - name: Verify swap disabled
    ansible.builtin.command: swapon --show
    register: swap_status
    changed_when: false
    failed_when: swap_status.stdout != ""

  - name: Display timezone info
    ansible.builtin.command: timedatectl
    changed_when: false
  ```

- **验证**: 在任意节点执行 `swapon --show` 应返回空，`dpkg -l | grep curl` 应显示已安装。

### 步骤 3.2: 实现内核与网络参数调优 (Kernel Tuning)

- **角色**: `common/roles/kernel-tuning`
- **指令**: 编写 Ansible 任务（`tasks/main.yml`），执行以下操作：
  1.  加载内核模块 `overlay` 和 `br_netfilter`，并写入 `/etc/modules-load.d/k8s.conf` 确保开机自启。
  2.  配置 sysctl 参数，创建 `/etc/sysctl.d/k8s.conf`，设置：
      - `net.ipv4.ip_forward = 1`
      - `net.bridge.bridge-nf-call-iptables = 1`
      - `net.bridge.bridge-nf-call-ip6tables = 1`
  3.  执行 `sysctl --system` 应用配置。
- **模板文件** (`templates/k8s-sysctl.conf.j2`):
  ```ini
  net.ipv4.ip_forward = 1
  net.bridge.bridge-nf-call-iptables = 1
  net.bridge.bridge-nf-call-ip6tables = 1
  ```

- **完整代码示例** (`tasks/main.yml`):
  ```yaml
  ---
  # ========================================
  # Kernel Tuning Role - 内核参数调优
  # ========================================

  - name: Create kernel modules config file for Kubernetes
    ansible.builtin.copy:
      dest: /etc/modules-load.d/k8s.conf
      content: |
        overlay
        br_netfilter
      owner: root
      group: root
      mode: '0644'
    notify: Load kernel modules

  - name: Load overlay kernel module immediately
    community.general.modprobe:
      name: overlay
      state: present

  - name: Load br_netfilter kernel module immediately
    community.general.modprobe:
      name: br_netfilter
      state: present

  - name: Deploy sysctl configuration for Kubernetes
    ansible.builtin.template:
      src: k8s-sysctl.conf.j2
      dest: /etc/sysctl.d/k8s.conf
      owner: root
      group: root
      mode: '0644'
    notify: Apply sysctl settings

  - name: Apply sysctl settings immediately
    ansible.posix.sysctl:
      name: "{{ item.name }}"
      value: "{{ item.value }}"
      state: present
      reload: true
      sysctl_set: true
    loop:
      - { name: 'net.ipv4.ip_forward', value: '1' }
      - { name: 'net.bridge.bridge-nf-call-iptables', value: '1' }
      - { name: 'net.bridge.bridge-nf-call-ip6tables', value: '1' }
  ```

- **Handlers 定义** (`handlers/main.yml`):
  ```yaml
  ---
  - name: Load kernel modules
    ansible.builtin.command: systemctl restart systemd-modules-load.service
    changed_when: false

  - name: Apply sysctl settings
    ansible.builtin.command: sysctl --system
    changed_when: false
  ```

- **验证**:
  - `lsmod | grep overlay` 和 `lsmod | grep br_netfilter` 应有输出。
  - `sysctl net.ipv4.ip_forward` 应返回 `1`。

### 步骤 3.3: 实现 SSH 互信配置 (SSH Trust)

- **角色**: `common/roles/ssh-trust`
- **指令**: 编写 Ansible 任务（`tasks/main.yml`），执行以下操作：
  1.  **宿主机到节点免密登录**（Vagrant 已处理，但需验证）：
      - 确认 Vagrant 生成的 SSH 密钥已正确分发到所有节点。
  2.  **节点间免密登录**：
      - 在所有节点上生成 SSH 密钥对（如不存在）。
      - 收集所有节点的公钥。
      - 将收集到的公钥分发到所有节点的 `~/.ssh/authorized_keys`。
      - 配置 SSH 客户端，添加所有节点到 `~/.ssh/known_hosts`，避免首次连接交互确认。
- **变量定义** (`defaults/main.yml`):
  ```yaml
  ssh_key_type: "rsa"
  ssh_key_bits: 2048
  ssh_key_path: "/root/.ssh/id_rsa"
  ssh_key_comment: "ansible-generated-k8s-cluster"
  ```

- **完整代码示例** (`tasks/main.yml`):
  ```yaml
  ---
  # ========================================
  # SSH Trust Role - SSH 免密互信配置
  # ========================================

  - name: Ensure .ssh directory exists for root
    ansible.builtin.file:
      path: /root/.ssh
      state: directory
      owner: root
      group: root
      mode: '0700'

  - name: Generate SSH key pair on all nodes
    community.crypto.openssh_keypair:
      path: "{{ ssh_key_path }}"
      type: "{{ ssh_key_type }}"
      size: "{{ ssh_key_bits }}"
      comment: "{{ ssh_key_comment }}"
      state: present
      force: false
    register: ssh_keypair

  - name: Fetch public keys from all nodes
    ansible.builtin.slurp:
      src: "{{ ssh_key_path }}.pub"
    register: ssh_public_keys

  - name: Deploy all public keys to authorized_keys
    ansible.posix.authorized_key:
      user: root
      key: "{{ item }}"
      state: present
    loop: "{{ ansible_play_hosts | map('extract', hostvars, ['ssh_public_keys', 'content']) | map('b64decode') | list }}"
    no_log: false

  - name: Disable SSH host key checking for cluster nodes
    ansible.builtin.blockinfile:
      path: /root/.ssh/config
      create: true
      owner: root
      group: root
      mode: '0600'
      marker: "# {mark} ANSIBLE MANAGED K8S SSH CONFIG"
      block: |
        Host k8s-master-* k8s-worker-* 192.168.100.*
          StrictHostKeyChecking no
          UserKnownHostsFile /dev/null
          LogLevel ERROR

  - name: Scan SSH host keys for all cluster nodes
    ansible.builtin.shell: |
      for host in k8s-master-1 k8s-master-2 k8s-master-3 k8s-worker-1 k8s-worker-2; do
        ssh-keyscan -H $host 2>/dev/null
        ssh-keyscan -H $(getent hosts $host | awk '{print $1}') 2>/dev/null
      done >> /root/.ssh/known_hosts
    args:
      creates: /root/.ssh/known_hosts
    changed_when: false

  - name: Test SSH connectivity to all nodes
    ansible.builtin.command: "ssh -o BatchMode=yes -o ConnectTimeout=5 {{ item }} hostname"
    loop:
      - k8s-master-1
      - k8s-master-2
      - k8s-master-3
      - k8s-worker-1
      - k8s-worker-2
    when: inventory_hostname == 'k8s-master-1'
    changed_when: false
    failed_when: false
    register: ssh_test
  ```

- **验证**:
  - 从 `k8s-master-1` SSH 到 `k8s-worker-1` 无需密码：`ssh k8s-worker-1 'hostname'`
  - 从任意节点 ping 通所有其他节点。

### 步骤 3.4: 实现 Containerd 二进制安装 (Containerd)

- **角色**: `common/roles/containerd`
- **指令**: 编写 Ansible 任务（`tasks/main.yml`），执行以下操作：
  1.  **下载并安装 containerd**：
      - 从 GitHub 下载 `containerd-2.2.0-linux-amd64.tar.gz`。
      - 解压到 `/usr/local/` 目录（会生成 `/usr/local/bin/containerd` 等二进制）。
  2.  **安装 runc**：
      - 下载 `runc.amd64` 并重命名为 `/usr/local/sbin/runc`。
      - 设置可执行权限 `chmod +x /usr/local/sbin/runc`。
  3.  **安装 CNI 插件**：
      - 下载 `cni-plugins-linux-amd64-v1.8.0.tgz`。
      - 创建目录 `/opt/cni/bin`，解压到该目录。
  4.  **配置 systemd 服务**：
      - 下载并部署 `containerd.service` 到 `/etc/systemd/system/containerd.service`。
      - 执行 `systemctl daemon-reload`。
  5.  **生成并配置 containerd 配置文件**：
      - 创建目录 `/etc/containerd/`。
      - 执行 `containerd config default > /etc/containerd/config.toml`。
      - 修改配置中的 `SystemdCgroup` 为 `true`（使用 Ansible 的 `lineinfile` 或模板）。
  6.  **启动服务**：
      - `systemctl enable --now containerd`。

- **下载链接** (`defaults/main.yml`):
  ```yaml
  containerd_version: "2.2.0"
  runc_version: "1.4.0"
  cni_plugins_version: "1.8.0"

  containerd_url: "https://github.com/containerd/containerd/releases/download/v{{ containerd_version }}/containerd-{{ containerd_version }}-linux-amd64.tar.gz"
  runc_url: "https://github.com/opencontainers/runc/releases/download/v{{ runc_version }}/runc.amd64"
  cni_plugins_url: "https://github.com/containernetworking/plugins/releases/download/v{{ cni_plugins_version }}/cni-plugins-linux-amd64-v{{ cni_plugins_version }}.tgz"
  containerd_service_url: "https://raw.githubusercontent.com/containerd/containerd/main/containerd.service"

  containerd_install_dir: "/usr/local"
  containerd_config_dir: "/etc/containerd"
  cni_bin_dir: "/opt/cni/bin"
  ```

- **完整代码示例** (`tasks/main.yml`):
  ```yaml
  ---
  # ========================================
  # Containerd Role - 容器运行时二进制安装
  # ========================================

  # -------------------- 下载组件 --------------------
  - name: Download containerd tarball
    ansible.builtin.get_url:
      url: "{{ containerd_url }}"
      dest: "/tmp/containerd-{{ containerd_version }}.tar.gz"
      mode: '0644'
      timeout: 300
    register: containerd_download
    retries: 3
    delay: 5

  - name: Download runc binary
    ansible.builtin.get_url:
      url: "{{ runc_url }}"
      dest: "/tmp/runc.amd64"
      mode: '0755'
      timeout: 300
    register: runc_download
    retries: 3
    delay: 5

  - name: Download CNI plugins tarball
    ansible.builtin.get_url:
      url: "{{ cni_plugins_url }}"
      dest: "/tmp/cni-plugins-v{{ cni_plugins_version }}.tgz"
      mode: '0644'
      timeout: 300
    register: cni_download
    retries: 3
    delay: 5

  - name: Download containerd systemd service file
    ansible.builtin.get_url:
      url: "{{ containerd_service_url }}"
      dest: "/tmp/containerd.service"
      mode: '0644'
      timeout: 60

  # -------------------- 安装 Containerd --------------------
  - name: Check if containerd is already installed
    ansible.builtin.stat:
      path: "{{ containerd_install_dir }}/bin/containerd"
    register: containerd_binary

  - name: Extract containerd to /usr/local
    ansible.builtin.unarchive:
      src: "/tmp/containerd-{{ containerd_version }}.tar.gz"
      dest: "{{ containerd_install_dir }}"
      remote_src: true
      owner: root
      group: root
    when: not containerd_binary.stat.exists or containerd_download.changed
    notify: Restart containerd

  # -------------------- 安装 Runc --------------------
  - name: Install runc to /usr/local/sbin
    ansible.builtin.copy:
      src: "/tmp/runc.amd64"
      dest: /usr/local/sbin/runc
      remote_src: true
      owner: root
      group: root
      mode: '0755'
    when: runc_download.changed

  - name: Verify runc installation
    ansible.builtin.command: /usr/local/sbin/runc --version
    register: runc_version_check
    changed_when: false
    failed_when: runc_version_check.rc != 0

  # -------------------- 安装 CNI Plugins --------------------
  - name: Create CNI bin directory
    ansible.builtin.file:
      path: "{{ cni_bin_dir }}"
      state: directory
      owner: root
      group: root
      mode: '0755'

  - name: Extract CNI plugins
    ansible.builtin.unarchive:
      src: "/tmp/cni-plugins-v{{ cni_plugins_version }}.tgz"
      dest: "{{ cni_bin_dir }}"
      remote_src: true
      owner: root
      group: root
    when: cni_download.changed

  # -------------------- 配置 Systemd Service --------------------
  - name: Deploy containerd systemd service file
    ansible.builtin.copy:
      src: /tmp/containerd.service
      dest: /etc/systemd/system/containerd.service
      remote_src: true
      owner: root
      group: root
      mode: '0644'
    notify:
      - Reload systemd daemon
      - Restart containerd

  # -------------------- 配置 Containerd --------------------
  - name: Create containerd config directory
    ansible.builtin.file:
      path: "{{ containerd_config_dir }}"
      state: directory
      owner: root
      group: root
      mode: '0755'

  - name: Check if containerd config exists
    ansible.builtin.stat:
      path: "{{ containerd_config_dir }}/config.toml"
    register: containerd_config

  - name: Generate default containerd config
    ansible.builtin.shell: containerd config default > {{ containerd_config_dir }}/config.toml
    args:
      creates: "{{ containerd_config_dir }}/config.toml"
    when: not containerd_config.stat.exists

  - name: Enable SystemdCgroup in containerd config
    ansible.builtin.lineinfile:
      path: "{{ containerd_config_dir }}/config.toml"
      regexp: '^\s*SystemdCgroup\s*='
      line: '            SystemdCgroup = true'
      state: present
    notify: Restart containerd

  # -------------------- 启动服务 --------------------
  - name: Enable and start containerd service
    ansible.builtin.systemd:
      name: containerd
      enabled: true
      state: started
      daemon_reload: true

  - name: Verify containerd is running
    ansible.builtin.systemd:
      name: containerd
      state: started
    register: containerd_status
    failed_when: containerd_status.status.ActiveState != "active"

  # -------------------- 清理临时文件 --------------------
  - name: Clean up downloaded files
    ansible.builtin.file:
      path: "{{ item }}"
      state: absent
    loop:
      - "/tmp/containerd-{{ containerd_version }}.tar.gz"
      - "/tmp/runc.amd64"
      - "/tmp/cni-plugins-v{{ cni_plugins_version }}.tgz"
      - "/tmp/containerd.service"
    when: ansible_local.cleanup_downloads | default(true)
  ```

- **Handlers 定义** (`handlers/main.yml`):
  ```yaml
  ---
  - name: Reload systemd daemon
    ansible.builtin.systemd:
      daemon_reload: true

  - name: Restart containerd
    ansible.builtin.systemd:
      name: containerd
      state: restarted
      enabled: true
    when: containerd_binary.stat.exists | default(false)
  ```

- **验证**:
  - `systemctl status containerd` 显示 `active (running)`。
  - `containerd --version` 显示 `v2.2.0`。
  - `runc --version` 显示 `1.4.0`。
  - `/opt/cni/bin/` 目录下存在多个 CNI 插件二进制文件。
  - `containerd config dump | grep SystemdCgroup` 显示 `true`。

---

## 第四阶段：整合与最终部署 (Environment A)

### 步骤 4.1: 编写 Playbook 并配置 Vagrant Provisioner

- **指令 1 - 创建 Inventory 文件**: 在 `env-manual/` 目录下创建 `hosts.yml`，定义主机分组：
  ```yaml
  all:
    hosts:
      k8s-master-1:
        ansible_host: 192.168.100.11
      k8s-master-2:
        ansible_host: 192.168.100.12
      k8s-master-3:
        ansible_host: 192.168.100.13
      k8s-worker-1:
        ansible_host: 192.168.100.21
      k8s-worker-2:
        ansible_host: 192.168.100.22
    children:
      masters:
        hosts:
          k8s-master-1:
          k8s-master-2:
          k8s-master-3:
      workers:
        hosts:
          k8s-worker-1:
          k8s-worker-2:
  ```

- **指令 2 - 创建 Playbook 文件**: 在 `env-manual/playbooks/` 目录下创建以下文件：

  **`main.yml`**（入口 Playbook）:
  ```yaml
  ---
  - import_playbook: prepare.yml
  - import_playbook: deploy.yml
  ```

  **`prepare.yml`**（系统准备 + SSH 互信）:
  ```yaml
  ---
  - name: Prepare all nodes for Kubernetes
    hosts: all
    become: true
    roles:
      - ../../common/roles/os-prep
      - ../../common/roles/kernel-tuning
      - ../../common/roles/ssh-trust
  ```

  **`deploy.yml`**（容器运行时部署）:
  ```yaml
  ---
  - name: Deploy container runtime
    hosts: all
    become: true
    roles:
      - ../../common/roles/containerd
  ```

- **指令 3 - 配置 Vagrant Provisioner**: 在 `env-manual/Vagrantfile` 中添加 Ansible Provisioner 配置：
  ```ruby
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbooks/main.yml"
    ansible.inventory_path = "hosts.yml"
    ansible.limit = "all"
    ansible.become = true
  end
  ```

- **角色执行顺序**（确保满足依赖关系）：
  1.  **os-prep**: 基础环境准备（必须最先执行）
  2.  **kernel-tuning**: 内核参数配置（依赖基础工具）
  3.  **ssh-trust**: SSH 互信配置（需要网络和基础工具）
  4.  **containerd**: 容器运行时安装（需要内核模块和 sysctl 配置）

- **验证**:
  - 检查 `env-manual/hosts.yml` 和 `env-manual/playbooks/` 目录下的三个文件是否存在。
  - 运行 `ansible-playbook --syntax-check playbooks/main.yml -i hosts.yml` 检查语法。
  - 确认 Vagrantfile 中的 Provisioner 配置正确指向 `playbooks/main.yml`。

### 步骤 4.2: 启动环境 A 集群

- **指令**: 在 `env-manual` 目录下，执行启动命令拉起整个集群。
- **验证**: 观察启动日志，确认 5 台虚拟机成功创建，且 Ansible Playbook 执行无报错（0 failed）。

### 步骤 4.3: 验证节点互通性与 SSH 互信

- **指令**:
  1.  从宿主机 SSH 登录到 `k8s-master-1`（使用 `vagrant ssh k8s-master-1`）。
  2.  在 `k8s-master-1` 上尝试免密 SSH 登录到其他节点：
      ```bash
      ssh k8s-master-2 'hostname'
      ssh k8s-worker-1 'hostname'
      ```
  3.  验证网络连通性：Ping 所有其他节点的 IP 地址。
  4.  检查内存规格：在 master 节点运行 `free -h`（应显示约 2GB），在 worker 节点运行 `free -h`（应显示约 4GB）。

- **验证**:
  - 所有 SSH 免密登录成功，无需输入密码或交互确认。
  - 所有节点网络 Ping 通。
  - 内存规格符合配置（Master: 2GB, Worker: 4GB）。

### 步骤 4.4: 验证 Kubernetes 预备环境（四个角色的完整验证）

- **指令**: 在任意节点上，逐项验证所有公共角色的配置是否生效。

- **验证清单**:

  **1. OS Prep 角色验证**:
  - `swapon --show` → 无输出（Swap 已关闭）
  - `which curl wget git vim` → 所有工具已安装
  - `timedatectl | grep "Time zone"` → 显示 UTC（如已配置）

  **2. Kernel Tuning 角色验证**:
  - `lsmod | grep overlay` → 有输出
  - `lsmod | grep br_netfilter` → 有输出
  - `sysctl net.ipv4.ip_forward` → 输出 `net.ipv4.ip_forward = 1`
  - `sysctl net.bridge.bridge-nf-call-iptables` → 输出 `1`

  **3. SSH Trust 角色验证**:
  - `ssh k8s-worker-2 'hostname'` → 免密登录成功（已在步骤 4.3 验证）

  **4. Containerd 角色验证**:
  - `systemctl status containerd` → 显示 `active (running)`
  - `containerd --version` → 显示 `containerd.io 2.2.0`
  - `runc --version` → 显示 `runc version 1.4.0`
  - `ls /opt/cni/bin/ | wc -l` → 显示多个 CNI 插件（至少 10+）
  - `containerd config dump | grep SystemdCgroup` → 显示 `SystemdCgroup = true`

- **自动化验证脚本**（可选）: 创建 `scripts/verify-phase1.sh` 脚本执行上述所有检查。

---

## 第五阶段：幂等性与错误处理策略

### 5.1 幂等性要求（多次运行安全性）

为确保 `vagrant provision` 可以安全地重复执行，所有 Ansible 任务必须满足幂等性原则：

**设计原则**:
- **条件判断**: 在执行破坏性操作前，先检查目标状态是否已达成。
- **模块选择**: 优先使用 Ansible 内置的幂等模块（如 `apt`, `systemd`, `copy`, `template`）。
- **避免 shell 命令**: 除非必要，避免使用 `shell` 或 `command` 模块；如必须使用，需添加 `creates` 或 `when` 条件。

**关键任务的幂等实现示例**:

1.  **禁用 Swap**:
    ```yaml
    - name: Disable swap immediately
      ansible.builtin.command: swapoff -a
      when: ansible_swaptotal_mb > 0
      changed_when: false

    - name: Remove swap entries from /etc/fstab
      ansible.builtin.lineinfile:
        path: /etc/fstab
        regexp: '^[^#].*\sswap\s'
        state: absent
    ```

2.  **下载二进制文件**（避免重复下载）:
    ```yaml
    - name: Check if containerd binary exists
      ansible.builtin.stat:
        path: "{{ containerd_install_dir }}/bin/containerd"
      register: containerd_bin_stat

    - name: Download containerd tarball
      ansible.builtin.get_url:
        url: "{{ containerd_url }}"
        dest: "/tmp/containerd-{{ containerd_version }}.tar.gz"
        checksum: "sha256:{{ containerd_checksum }}"
        timeout: 300
      register: containerd_download
      when: not containerd_bin_stat.stat.exists
    ```

3.  **配置文件更新**:
    ```yaml
    - name: Enable SystemdCgroup in containerd config
      ansible.builtin.lineinfile:
        path: /etc/containerd/config.toml
        regexp: '^\s*SystemdCgroup\s*='
        line: '            SystemdCgroup = true'
        state: present
      notify: Restart containerd
    ```

**验证幂等性**:
- 第一次运行后，记录 `changed` 任务数量。
- 立即执行 `vagrant provision`，所有任务应显示 `ok`，无 `changed`。

---

### 5.2 错误处理策略（失败中断机制）

**核心要求**: 如果任意节点的任意任务失败，必须中断整个部署流程，避免部分节点配置不一致。

**Ansible 默认行为**:
- Ansible 默认在单个主机失败时会继续在其他主机执行，但会在 playbook 结束时报告失败。
- **问题**: 这可能导致部分节点配置成功，部分节点失败，造成环境不一致。

**强制失败中断配置**:

在 `playbooks/main.yml` 或 `ansible.cfg` 中添加以下配置：

**方法 1 - Playbook 级别配置**:
```yaml
---
- import_playbook: prepare.yml
  any_errors_fatal: true

- import_playbook: deploy.yml
  any_errors_fatal: true
```

**方法 2 - ansible.cfg 全局配置**:
```ini
[defaults]
any_errors_fatal = True
forks = 5
```

**错误处理最佳实践**:

1.  **关键任务添加失败条件**:
    ```yaml
    - name: Verify containerd installation
      ansible.builtin.command: containerd --version
      register: containerd_version_check
      failed_when: containerd_version_check.rc != 0
      changed_when: false
    ```

2.  **使用 block 和 rescue 捕获错误**:
    ```yaml
    - name: Download containerd with error handling
      block:
        - name: Download containerd tarball
          ansible.builtin.get_url:
            url: "{{ containerd_url }}"
            dest: "/tmp/containerd.tar.gz"
            timeout: 300
      rescue:
        - name: Clean up failed download
          ansible.builtin.file:
            path: "/tmp/containerd.tar.gz"
            state: absent

        - name: Report download failure
          ansible.builtin.fail:
            msg: "Containerd 下载失败，请检查网络连接或 GitHub 可访问性"
    ```

3.  **记录详细错误日志**:
    ```yaml
    - name: Start containerd service
      ansible.builtin.systemd:
        name: containerd
        state: started
        enabled: true
      register: containerd_start
      failed_when: containerd_start.failed
      ignore_errors: false

    - name: Display containerd logs if startup failed
      ansible.builtin.command: journalctl -u containerd -n 50 --no-pager
      when: containerd_start.failed
      changed_when: false
    ```

**调试失败的 Playbook**:
- 使用 `ansible-playbook -vvv` 查看详细执行日志。
- 使用 `--start-at-task="任务名"` 从失败任务开始重新执行。
- 使用 `--step` 模式逐任务确认执行。

---

### 5.3 调试工具与文档指导

**调试工具安装**（手动操作，不包含在自动化脚本中）:

虽然调试工具不会通过 Ansible 自动安装，但建议在文档中提供手动安装指导：

**在任意节点手动安装**:
```bash
# crictl - containerd 调试工具
VERSION="v1.30.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz

# 配置 crictl 连接 containerd
sudo tee /etc/crictl.yaml > /dev/null <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

# 验证
crictl info

# ipvsadm - IPVS 规则查看（已在 os-prep 中通过 ipset 包安装）
# dig - DNS 调试工具
sudo apt install -y dnsutils
```

**常用调试命令**:
```bash
# 查看容器运行时信息
crictl info

# 查看镜像
crictl images

# 查看容器
crictl ps -a

# 查看 Pod
crictl pods

# 检查 IPVS 规则（需要先启动 kube-proxy）
ipvsadm -Ln

# 测试 DNS 解析
dig @8.8.8.8 kubernetes.io
```

**文档位置**: 将上述调试工具安装和使用指导添加到 `docs/troubleshooting.md` 或项目 README。
