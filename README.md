# WSL 保活方案

> Windows 开机自动启动 WSL，无需保持终端窗口打开，无需管理员权限。

## 问题

WSL 2 发行版在最后一个进程退出后约 8 秒自动终止。关闭所有 Windows Terminal 窗口后，运行在 WSL 内的 Docker、systemd 服务、AI 助手等全部掉线。

常见的应对——永远保留一个终端窗口——又丑又不可靠。

## 方案

**三层保活 + 一个开机触发器：**

```
┌─ Windows 层：  vmIdleTimeout=0
│   禁止 WSL 2 虚拟机因空闲被回收
│
├─ 发行版层：    systemd=true
│   systemd 作为 PID 1 永不退出
│
├─ 用户层：      linger=yes + 你的后台服务
│   用户级 systemd 服务不依赖登录会话
│
└─ 开机触发器：  启动文件夹 VBS 脚本
    登录时碰一下 WSL——之后所有机制自动保活
```

## 快速部署

### 1. WSL 全局配置（Windows 侧）

创建或编辑 `%USERPROFILE%\.wslconfig`：

```ini
[wsl2]
vmIdleTimeout=0
```

### 2. 发行版配置（WSL 内部）

编辑 `/etc/wsl.conf`：

```ini
[boot]
systemd=true
```

### 3. 启用 linger（WSL 内部）

```bash
loginctl enable-linger $USER
```

### 4. 开机触发器

将以下内容存为 `.vbs` 文件，放入 Windows 启动文件夹：

**位置**（在文件管理器地址栏输入）：`shell:startup`

**文件名**：`wsl-auto-start.vbs`

```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "wsl --distribution Ubuntu-24.04", 0, False
```

> 将 `Ubuntu-24.04` 替换为你的发行版名称（`wsl -l -v` 查看）。

部署完成。重启电脑后，WSL 自动在后台运行。

## 工作原理

| 组件 | 作用 |
|------|------|
| `vmIdleTimeout=0` | 阻止 WSL 2 轻量虚拟机因空闲被回收 |
| `systemd=true` | systemd 作为发行版 PID 1 持续运行 |
| `linger=yes` | 用户 systemd 服务开机自启，注销后仍存活 |
| 启动文件夹 VBS | 开机登录时静默触发 WSL，窗口完全隐藏 |

一旦发行版被唤醒，systemd + linger 会永久保持其存活。随便开关终端窗口，WSL 不受影响。

## 验证

```bash
# 查看 WSL 启动时间
uptime -s

# 检查后台服务
systemctl --user is-active 你的服务名
```

## 卸载

删除启动文件夹中的 VBS 文件：

```bash
# 在 WSL 中执行：
rm "/mnt/c/Users/$USER/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup/wsl-auto-start.vbs"
```

或在文件管理器地址栏输入 `shell:startup`，手动删除。

无注册表残留，无任务计划，无管理员权限要求。就一个文件。

## 环境要求

- Windows 10/11 + WSL 2
- 发行版支持 systemd（Ubuntu 22.04+、Debian 12+ 等）

## 许可证

MIT
