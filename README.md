🌐 [English Version](README.en.md) | [中文版](README.md)

# 🐧 dong - Mac 终端专用 SSH 主机管理脚本

这是为 **Mac 用户** 打造的 Bash 工具脚本，用于统一管理和快速连接多个 SSH 主机。  
无需任何第三方软件，完全依赖 **macOS 自带终端 + ~/.ssh/config**，极简、稳定、可靠。  

作者：刘学东  
Email：997177663@qq.com  

---

## ✨ 核心功能
- **原生终端体验**  
  不需要额外安装软件，Mac 自带终端即可使用。  
- **主机集中管理**  
  自动解析mac系统的 `~/.ssh/config` 文件，按表格显示备注、到期日、月租、剩余天数。  
- **到期提醒**  
  到期前 7 天黄色提醒，过期红色提示；支持 “∞ 无限期”。  
- **心跳机制防掉线**  
  内置 `ServerAliveInterval` 配置，让 Mac 终端保持长时间 SSH 在线。  
- **快速连接**  
  输入编号或 Host 名即可一键 SSH 登录，自动提示 “已成功连接”。  
- **续期工具**  
  一键将主机到期日延长一个月，免去手工改配置。  
- **彩色美化**  
  带 Logo、表格、彩色高亮，信息一目了然。  
- **多命令别名**  
  文件名可随意改，比如 `dong` / `zhangsan` / `lisi`，命令行前缀就跟着变化。  

---

## 📸 效果演示

![效果截图](images/demo.png)

---

## 🔧 安装方法

### 1. 放置脚本
把脚本文件（`dong`）放到以下目录之一：  
- `/usr/local/bin/`  
- `~/bin/`  

确保目录已加入系统环境变量 `$PATH`：  
```bash
chmod +x dong
mv dong /usr/local/bin/
```

此后在 Mac 终端输入 `dong` 即可直接使用。  

---

### 2. 配置 SSH 主机文件
脚本依赖 `~/.ssh/config`，这是 macOS 默认 SSH 配置文件。  

如无则手动创建：  
```bash
mkdir -p ~/.ssh
touch ~/.ssh/config
chmod 600 ~/.ssh/config
```

---

## 📂 配置模板（真实案例 + 心跳机制）

```ssh-config
# NAS 服务器
Host nas
    HostName 192.168.3.11
    User root
    IdentityFile /Users/YouMac/ssh/rsa

#  DongC10
Host dong-centos
    HostName 192.168.3.12
    User root
    IdentityFile /Users/YouMac/ssh/rsa

# 月租:3000
# 20250601-20251030
# AliCloudHK
Host dong-hk
    HostName 1.2.3.4
    User root
    IdentityFile ~/.ssh/id_rsa

# 心跳机制（全局生效，防止 Mac SSH 超时断开）
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 5
    TCPKeepAlive yes
```

说明：  
- `# 月租:3000` → 显示月租费用  
- `# 20250601-20251030` → 起始-到期日（YYYYMMDD）；也可写 `长期` / `∞`  
- `IdentityFile` → 支持私钥认证免密登录；可留空使用密码登录  
- `Host *` → 全局心跳机制，所有主机继承，Mac 终端不会掉线  

---

## 🖥️ 使用命令

```bash
dong             # 显示主机简要列表
dong i           # 显示详细列表
dong r 1         # 连接编号为1的主机
dong r dong-hk   # 连接指定Host
dong renew 1     # 为编号1的主机续期一个月
dong ii          # 打开 ~/.ssh/config 编辑
dong pwd         # 显示脚本路径
dong info        # 显示帮助信息
```

示例：  
```bash
dong r 2       # 一键登录 192.168.3.12
lisi i         # 如果脚本文件改名为 lisi，命令自动换成 lisi
```

---

## 💻 Mac 支持范围
- **macOS 10.15 Catalina ~ macOS 15 Sequoia**  
- 默认终端：macOS 自带 Terminal / iTerm2  
- 不依赖任何第三方 SSH 管理软件  

---

## 🚀 特点总结
✅ 完全基于 Mac 原生终端  
✅ 心跳机制防超时断开  
✅ 支持备注 / 租金 / 到期 / 无限期  
✅ 多命令别名灵活调用  
✅ 一键 SSH / 一键续期 / 一键展示  

---
