# monitor

文档：[monitor-document.pages.dev](https://monitor-document.pages.dev)，安装、配置、反向代理与主题开发都在这里。

主题站：[monitor-themes.pages.dev](https://monitor-themes.pages.dev)，在线预览各个公开页主题，复制地址即可在面板安装。

## 特性

- 实时监控：秒级实时数据展示
- 轻量高效：Rust 语言构建，低资源占用，极简高效
- 自托管：完全掌控数据隐私，部署简单
- 通知：节点掉线、流量、到期与登录，可同时推送到 Telegram、自定义 Webhook、SMTP 邮箱和钉钉群机器人

## 快速开始

### 1. 安装 Hub

在使用 systemd 的 Linux 服务器上运行以下命令，打开安装菜单。

```sh
curl -fsSL https://github.com/xubiaolin/monitor/releases/latest/download/install-hub.sh -o install-hub.sh &&
  chmod +x install-hub.sh &&
  sudo ./install-hub.sh
```

在菜单中选择「安装 / 升级」。安装器会在首次安装完成时显示初始密码。

Hub 默认监听 `127.0.0.1:28080`。配置反向代理，将 HTTPS 域名转发到这个地址，再访问 `https://你的域名/admin`，用初始密码登录。 [反向代理配置](https://monitor-document.pages.dev/install/reverse-proxy)

#### 使用 GitHub 加速镜像

安装或升级时，可设置 `MONITOR_GITHUB_MIRROR`，让安装器通过镜像查询版本、更新脚本并下载 Hub 和校验文件。留空时直接访问 GitHub。

```sh
MONITOR_GITHUB_MIRROR=https://git.mirrors.imoyuapp.win/https://github.com
curl -fsSL "$MONITOR_GITHUB_MIRROR/xubiaolin/monitor/releases/latest/download/install-hub.sh" -o install-hub.sh &&
  chmod +x install-hub.sh &&
  sudo MONITOR_GITHUB_MIRROR="$MONITOR_GITHUB_MIRROR" ./install-hub.sh
```

此示例需要 Release 中的 `install-hub.sh` 已支持该变量。

### 2. 接入监控节点

1. 在后台「节点」页点击「添加节点」，输入名称并保存。
2. 打开该节点的「安装 Agent」，复制安装命令。
3. 在待监控的 Linux 机器上运行命令，回到后台确认节点上线。

### 3. 配置通知

在后台「通知」页展开要使用的渠道并保存。配置多个渠道时，它们会同时接收通知。

- **邮箱（SMTP）**填写 SMTP 服务器、账号、密码或授权码，以及发件人和收件人邮箱。端口留空时，TLS 使用 465，STARTTLS 使用 587。
- **钉钉群机器人**在机器人安全设置中开启「加签」，将完整 Webhook 和加签密钥填入后台的 Webhook 和 Secret 字段。

点击「发送测试」，确认邮箱或钉钉群收到消息。要接收节点掉线和恢复通知，在同一页的「离线通知」中勾选节点并保存。

### 4. 升级 Hub

在原 Hub 服务器上重新运行上面的下载和安装命令，然后选择「安装 / 升级」。从上游迁移时，也用这条命令先下载 fork 的脚本。安装器会沿用原有的数据和端口。

## 组成

| 仓库 | 说明 |
|---|---|
| [monitor](https://github.com/xubiaolin/monitor) | hub：后台、API、公开页宿主 |
| [agent](https://github.com/monitor-probe/agent) | Linux agent |
| [monitor-theme-default](https://github.com/monitor-probe/monitor-theme-default) | 内置默认主题 |
| [themes](https://github.com/monitor-probe/themes) | 主题站：收录第三方主题，提供在线预览 |

```
agent (Linux)  ──WebSocket / JSON-RPC 2.0──▶  hub (axum + SQLite)  ──▶  后台 + 状态页
```
