# xiaohongshu-mcp Docker 部署配置

这个仓库包含了小红书微控制平台（MCP）的Docker部署配置文件。

## 项目简介
小红书微控制平台是一个基于Go语言开发的服务，用于自动化与小红书平台的交互操作，支持登录、获取内容、发布内容、搜索和评论等功能。

## 部署说明
本仓库提供了使用Docker和docker-compose快速部署小红书MCP服务的配置文件。

## 使用方法
1. 克隆本仓库
2. 根据需要修改docker-compose.yml文件中的配置参数
3. 运行 `docker-compose up -d` 启动服务

## 配置参数
- 端口映射
- 环境变量
- 数据卷挂载

## 注意事项
- 确保Docker和docker-compose已正确安装
- 根据实际需求调整资源限制
- 定期备份重要数据