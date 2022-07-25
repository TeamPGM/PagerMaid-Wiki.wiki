# PagerMaid
## 简介
PagerMaid 是一个开源的 Telegram 人形自走 Bot 方案，基于 Python 开发，功能强大而丰富，它通过响应账号通过其他客户端发出的命令来自动执行一系列任务，可以帮助你打造专属的便利功能。
## 隐私政策与免责声明
a.您在使用本项目代码时即表示您已经同意本隐私协议并且允许我们以评估负载和修复代码的目的记录您 Bot 的在线状态和报错文件。除可能使用的信息之外，我们不会记录与收集任何信息。    
b.本项目代码完全遵循此隐私政策，您可以随时在此项目中审查我们的源代码。    
c.本项目无法承诺 Userbot 行为不会被 Telegram 官方滥权，也无法承诺所有功能能在自建项目上成功运行。    
d.使用 Userbot 所带来的损失或可能产生的任何责任由搭建者自行承担。
## 搭建
### 一键脚本
Linux:
```
wget https://cdn.staticaly.com/gh/TeamPGM/PagerMaid-Pyro/development/utils/install.sh -O install.sh&& chmod +x install.sh && bash install.sh
```
Docker:
```
wget https://raw.githubusercontent.com/TeamPGM/PagerMaid-Pyro/development/utils/docker.sh -O docker.sh && chmod +x docker.sh && bash docker.sh
```
>一键脚本出现任何问题请转手动搭建。
### 手动搭建
[Linux (Ubuntu/Debian)](https://owo.cab/32)    
[Windows](https://owo.cab/72)    
[Docker](https://blog.ixiaocai.net/2022/05/28/PagerMaid-ARM-Docker.html)
## 特别提醒
由于 Userbot 的特殊性，请不要相信任何能够免费提供服务器给您搭建的人。    
尤其是需要保护好 `pagermaid.session` 文件，任何拥有此文件的人都可以进行包括读取聊天记录、修改二次验证密码、更改手机号等敏感操作。
## 基本功能
### 基础命令
#### `help`    
显示命令列表或单个命令的帮助。    
使用方法：`,help` `,help <命令>`    
#### `apt`
用于管理安装到 PagerMaid 的插件。    
使用方法：`,apt {update|search|show|status|install|remove|enable|disable|upload|export} <插件名称/文件>`    
#### `update`
用于更新 PagerMaid 。    
使用方法：`,update`
### 插件
#### 插件仓库
[Github](https://github.com/TeamPGM/PagerMaid_Plugins_Pyro)
仓库中文件夹名称即为插件名称，可以直接通过 [apt 命令](https://github.com/TeamPGM/PagerMaid-Wiki/wiki#apt) 安装。
#### 常见问题
如安装插件后遇到插件加载失败的情况，请按照以下步骤解决：    
1.重新安装插件。    
2.使用 `,restart` 命令或在终端中输入 `systemctl restart pagermaid_pyro` 使程序重启。    
3.在任意对话中发送 `,sh rm -rf ./plugins/*` ，然后重新安装插件（请注意，执行此操作后已安装的所有插件都会被删除）。    
4.检查环境 Python 版本是否为 Python 3.8+ 。    
如仍然不能解决，请重新搭建 PagerMaid-Pyro 。