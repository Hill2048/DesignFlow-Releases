# DesignFlow

DesignFlow Windows 安装包、更新包与版本公告。

## 下载

打开 [最新版本](https://github.com/Hill2048/DesignFlow-Releases/releases/latest)，下载 `DesignFlow-Setup-<版本>.exe`。

- 适用 Windows x64，无需安装 Node、Git 或 npm。
- 新用户双击 EXE，选择程序目录与工作区目录，安装后启动。
- 0.1.5 起通过公开通道检查和下载更新，无需 GitHub 登录、仓库权限或 Token。
- 0.1.2–0.1.4 的旧安装需要通过新版安装器明确迁移更新通道，不能只替换前端页面。迁移前请保存画布并等待生成任务结束。
- 更新用 ZIP 和 `SHA256SUMS.txt` 位于同一发布页，校验文件覆盖 EXE 与 ZIP。
- 当前 EXE 未代码签名，Windows 可能显示未知发布者或 SmartScreen 提示。

## 数据与权限

安装包不包含用户 API Key、GitHub Token、私人项目或工作区数据。
图片生成使用用户自行配置的服务与额度，软件公开下载不代表包含模型额度。
安装、迁移和更新应保留现有软件配置与工作区，不要删除用户数据来解决安装问题。

本仓库仅用于成品分发，不存放开发源码或源码仓库历史。
