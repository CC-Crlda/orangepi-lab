# 香橙派基础环境配置记录

## 1. 系统与网络
- 烧录系统镜像到 SD 卡
- 上电后通过串口/HDMI/SSH 连接开发板
- 配置 Wi-Fi 或有线网络，确认网络正常

## 2. 常用检查命令
- hostname
- uname -a
- ip a
- df -h
- free -h

## 3. 基础工具与 Git 配置
- sudo apt update
- sudo apt upgrade -y
- sudo apt install -y git vim python3 python3-pip
- git config --global user.name "CC-Crlda"
- git config --global user.email "chemistry_9@qq.com"

## 4. 学习记录
- 熟悉 Linux 目录与权限管理
- 掌握 SSH 远程连接
- 学会查看系统资源与网络状态
- 使用 Git 管理实验记录
