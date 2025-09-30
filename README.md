# 🐧 dong - SSH 管理脚本使用说明

这是一个 **Bash 脚本**，用于统一管理和快速连接多个 SSH 主机，带有备注、月租、到期时间管理等功能。  
作者：刘学东  

---

## ✨ 功能概览
- **主机列表管理**  
  自动解析 `~/.ssh/config` 文件中的 Host 信息，显示为带备注的表格。  
- **过期提醒**  
  自动计算剩余天数，到期前 7 天黄色提醒，过期红色提示。  
- **快速连接**  
  输入编号或 Host 名即可一键 SSH 登录。  
- **连接提示**  
  成功连接后自动显示 “已成功连接 xxx 服务器”。  
- **续费工具**  
  支持一键续期（在配置文件中更新到期日）。  
- **彩色美化**  
  支持 Logo、表格、彩色高亮，体验更直观。  

---

## 📂 脚本结构
- `show_logo`  
  打印 ASCII 艺术 Logo（超级核心数据中心）。  
- `parse_config`  
  解析 `~/.ssh/config` 文件，提取 Host、HostName、User、备注、月租、起止时间。  
- `show_hosts`  
  显示简要主机列表（带备注、租金、日期、剩余天数）。  
- `show_hosts_detailed`  
  显示详细信息（完整 HostName、User、备注、到期日等）。  
- `ssh_connect`  
  执行 SSH 登录，带成功提示。  
- `renew_host`  
  续期一个月，自动修改配置文件里的到期日。  
- `edit_config`  
  快速打开 `~/.ssh/config` 文件进行手工编辑。  
- `show_info`  
  显示帮助信息。  
- `show_script_path`  
  显示脚本本身的路径。  

---

## 🔧 配置方法
脚本依赖 `~/.ssh/config` 文件，示例：  

```ssh-config
# 月租:100
# 20240901-20241001
# 香港节点
Host hk-server
    HostName 192.168.1.10
    User root

# 月租:50
# 20240901-长期
# 美国节点
Host us-server
    HostName 1.2.3.4
    User ubuntu
```

- `# 月租:100` → 月租金额（会显示在表格里）。  
- `# 20240901-20241001` → 起始-到期日（支持“长期”）。  
- `# 香港节点` → 备注说明。  

---

## 🖥️ 使用方法
脚本命令前缀为 `dong`：  

```bash
dong            # 显示主机简要列表
dong i          # 显示详细列表
dong r 1        # 连接编号为1的主机
dong r hk-server # 连接指定Host
dong renew 1    # 为编号为1的主机续期1个月
dong ii         # 编辑配置文件 ~/.ssh/config
dong pwd        # 显示脚本路径
dong info       # 显示帮助信息
```

---

## 🚀 特别说明
- 脚本会自动在连接成功后打印：  
  ✅ `已成功连接 xxx 服务器`  
- 仅支持基于 `~/.ssh/config` 的配置，不会显示 `Host *` 或 `Host *.xxx` 这种通配符块。  
- 颜色显示需要终端支持 ANSI 色彩。  
- 续期逻辑只会修改配置文件中的日期格式（YYYY-MM-DD）。  
