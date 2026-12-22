---
title: "DHH 的 Agent 编程工作流：Herdr + Tailscale + SSH + KVM"
date: 2026-12-22
tags: [AI, agent, herdr, tailscale, workflow, KVM, AI-generated]
description: "从 DHH 的 herdr + Tailscale + SSH + KVM 方案出发，厘清 KVM 概念、Agent 时代编程范式与完整工作流搭建。"
---

> **本文由 AI 辅助整理**，基于 DHH 公开访谈转述与 Omarchy / Herdr 官方文档，经人工审阅后发布。

DHH 最近分享了自己写代码的方式：不再打开 IDE、几乎不手写代码，而是同时驱动十几条 agent 线程完成工作。他的基础设施看起来只有四个词——**Herdr、Tailscale、SSH、KVM**。但真正值得拆开的，不只是工具清单，而是这套工具背后的编程范式转变。

本文先厘清这四个词（尤其是容易混淆的 KVM），再整理他的编程观念，最后给出一套可落地的完整工作流。

## 一、KVM 到底指什么？先分清两个概念

同一个缩写，对应两种完全不同的东西：

- **KVM 虚拟化（Kernel-based Virtual Machine）**：Linux 内核自带的虚拟化方案（配合 QEMU/libvirt）。在 agent 工作流里，它用来提供隔离环境——一个 agent 写代码，另一个 agent 在 VM 里验证；或者用来跑一个 Windows 虚拟机处理需要原生 Office 的场景（DHH 的 Omarchy 就有 `Install > Windows` 选项）。
- **IP-KVM 硬件**：一个独立小盒子，接在被控机的 HDMI、USB 和电源口上，通过网络给你 BIOS 级远程键盘、视频、鼠标以及开关机能力。DHH 实际用的是一批 **GL.iNet Comet KVM** 盒子，挂在多台 mini PC 上，盒子自带 Tailscale 支持。

两者的分工很清楚：**SSH 是操作系统活着时的日常入口；Herdr 是编排 agent 的工作界面；KVM 虚拟机负责隔离验证；IP-KVM 是 SSH 不通、系统起不来或要改 BIOS 时的带外救命绳。**

## 二、DHH 的编程范式：说问题，不说路径

### 从“补全”到“说问题”

DHH 把近几年的变化分成三个阶段：

1. **补全 + 聊天**：模型只是键盘上的加速器，人仍然手写代码。
2. **Sub-agent 可拆分**：人可以坐在驾驶座指方向、纠偏、审核，耗时明显下降。
3. **说问题，不说路径**：“我不再告诉它往哪走，我只告诉它我有什么问题。”他说 Omarchy 最后两个月的代码自己没有手写一行。

### 人的新位置：带宽与品味

当实现速度不再是瓶颈，**人的带宽和品味就成了瓶颈**。能同时跑多少 agent，取决于你能审多少，而不是机器能跑多少。

- 审代码是看 **shape**：架构、关键模型层的几行；UI 和辅助代码可以放手。
- 反馈说原则：“make it simpler”，让 agent 自己收敛复杂度。
- 终端优先，不用 GUI coding app；Neovim 只当项目浏览器和 diff 查看器（配 lazygit/hunk），看变更周围的上下文。

### 验证优先于生成

DHH 的 review 流水线是多层的：

- **agent 互审**：一个写，另一个在 VM 里验证。他引 Shopify 的数据说，agent-reviewed PR 的生产事故反而比人工 review 少。
- **跨模型互查**：例如用 Codex xHigh 审 Claude 的产出，再叠一层 Copilot 检查。
- **测试要显式要求**：agent 不会自发写测试，但明确要求时通常会照做。
- **并行会暴露隐性风险**：多 agent 并发会撞出手测漏掉的竞态条件。

### 架构纪律

- Token 是稀缺资源，这反而要求代码库**干净、易懂**——它会持续被 agent 读写。
- **反对过度预先规格化**：像敏捷一样，抵抗把实现路径提前说死的诱惑。
- 在大型既有代码库上 vibe coding 需要真实工程能力，否则会架构坍塌。

### 规模感

DHH 的饱和点约是 **16 条并行线程**：4–5 台 mini PC，每台约 3 个 agent。编排工具从 tmux 换成了 Herdr，因为它能在 agent 需要决策时通知你，并在侧栏展示状态。

## 三、完整工作流：五个层次

把四件套拼起来，是一个分层结构：

```text
验证层  测试 / 跨模型 review / KVM VM 隔离 / diff 查看
执行层  Claude Code / Codex CLI（每机约 3 个）
编排层  Herdr：Session → Workspace → Tab → Pane
接入层  SSH（~/.ssh/config + 密钥）
网络层  Tailscale（WireGuard 私有 mesh + MagicDNS）
硬件层  mini PC / 开发机 / VPS；IP-KVM 带外管理；VM 隔离
```

### 1. Tailscale：先组网

每台机器（包括需要远程管理的 IP-KVM 盒子）加入同一个 tailnet：

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale status
```

用 MagicDNS 主机名（`dev1.tailxxxx.ts.net`）访问，不暴露公网端口；再用 ACL 限制笔记本只能访问开发机。

### 2. SSH：日常入口

```bash
ssh-keygen -t ed25519
ssh-copy-id you@dev1.tailxxxx.ts.net
```

`~/.ssh/config` 里配好别名即可复用：

```sshconfig
Host dev1
  HostName dev1.tailxxxx.ts.net
  User you
  IdentityFile ~/.ssh/id_ed25519
  ServerAliveInterval 30
```

### 3. Herdr：编排 agent

每台被控机安装 Herdr，两种接法都行：

```bash
# 先 ssh 进去再启动
ssh dev1 && cd /path/to/project && herdr

# 或者本机直接远程接入（远端跑进程，本机画界面）
herdr --remote dev1
```

核心概念是 `Session → Workspace → Tab → Pane`：一个项目一个 workspace，tab 分 agent、测试、日志。

```text
默认 Session
└── Workspace: <repo>
    ├── Tab: agent
    │   ├── Pane: Claude Code / Codex
    │   └── Pane: 测试 / git diff / 构建
    └── Tab: logs
```

Herdr 会识别常见 agent 并在侧栏展示状态：`working` 不用管，`blocked` 立刻处理（最高优先级），`done` 去审，`idle` 派活。离开时 `q` detach，远端进程继续跑。多机任务用 `herdr --session work` 隔离。

### 4. KVM：两层兜底

- **IP-KVM 硬件**：接 HDMI/USB/电源并加入 tailnet。SSH 不通或内核/网络挂了时，用它远程看屏幕、按键、改 BIOS、冷重启。
- **KVM 虚拟机**：用 libvirt/qemu（或 Omarchy 安装菜单）起一个 VM 给 agent 当沙箱或验证机，快照可随时回滚。

### 5. 验证与合并

- 同仓多 agent 并行用 `git worktree` 隔离，避免互相踩文件。
- PR 前：测试 + agent 互审 + 跨模型 review。
- 人只看 shape 和关键 diff，合并后清理 worktree 和 VM 快照。

## 四、日常循环

1. 笔记本通过 Tailscale 接入：`herdr --remote dev1`。
2. 每个 workspace 一个 agent pane + 一个验证 pane；并行任务分布到多台机器（每机约 3 个为参考）。
3. 盯侧栏状态，`blocked` 优先响应。
4. 随时 detach，断 SSH 或合盖都不影响远端工作。
5. 审查 → 测试 → 合并 → 清理。

## 五、几个容易踩的坑

- **tmux 嵌套**：外层 tmux 会先抢走 `Ctrl+B`；Herdr pane 内也不能再启动 Herdr。从普通终端启动，或修改其中一层的 prefix（`~/.config/herdr/config.toml` 的 `[keys] prefix`）。
- **状态保留边界**：detach/断 SSH 进程继续；Herdr server 或主机重启则不保活，只有布局和受支持的 agent 会话可尝试恢复；pane 屏幕历史默认不持久化。
- **并行数不是越多越好**：个人带宽决定上限。先跑独立的 Parallel 模式，再上 Supervisor（一拆多），Supervisor 自己不要下场写代码。
- **同仓冲突**：多 agent 同目录并行必须用 worktree；并发引入的竞态要多跑测试。
- **安全**：agent 是能执行命令的主体。敏感操作加审批，破坏性任务放 VM/容器，Tailscale 上配好 ACL。

## 六、最小起步

不必一开始就买 KVM 硬件或搭多机：

1. 一台常开的 Linux 开发机加入 Tailscale。
2. 配好 SSH 密钥和 `~/.ssh/config` 别名。
3. 开发机装 Herdr，`herdr --remote <host>` 接入。
4. 一个 agent pane + 一个验证 pane，跑通「派活 → blocked 处理 → 审查 → 测试 → 合并」闭环。
5. 稳定后再复制到多机、加 IP-KVM、提高并行数。

---

参考：

- [Omarchy 官网](https://omarchy.org/)
- [Omarchy 中文手册](https://blog.3vyd.com/docs/omarchy-docs.html)
- [DHH on programming with AI agents](https://zensoftware.cloud/articles/dhh-on-programming-with-ai-agents)
- [Lex × DHH agentic programming 笔记](https://github.com/nolimitkun/ai-kol-wiki/blob/main/wiki/videos/20260826-lex-dhh-agentic-programming-omarchy.md)
- [Herdr 多 Agent 工作流最佳实践](https://blog.mushroom.cv/blog/herdr-best-practices-multi-agent-workflow/)
- [Herdr 官方文档](https://herdr.dev/)
