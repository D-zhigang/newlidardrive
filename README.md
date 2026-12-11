# 速腾驱动 1.5.18 独立编译包

来自用户提供的 Desktop.rar / rslidar_sdk_emx_fairy_20260330/rs_driver/src/rs_driver。替代旧 1.5.5 驱动；保留镭神驱动及原 mlc_* C ABI。
新增可选型号 RSEMX、RSFAIRY、RSEM4、RSAIRY。新增型号真实数据尚未验证。

## GitHub Actions
1. 使用原来的私有 multi-lidar-driver 仓库。先备份旧版本，确认公司允许将驱动上传到私有云端仓库。
2. 删除仓库内原 drivers/native 目录（不要删除 .git），复制本包 drivers/native 和 .github/workflows/build-native-drivers.yml 至仓库相同位置。避免覆盖混合旧版本文件。
3. GitHub Desktop Commit + Push。Actions -> Build lightweight lidar driver libraries -> Run workflow -> main。
4. 下载三个 artifacts，按 dist 内 drivers/ 子目录将对应 DLL/SO 复制到标定工具的 drivers/ 对应平台目录。关闭工具后替换，保留旧库备份。
5. 如需要新增型号，下方另附的网页适配包需覆盖 v2.0.1 的 drivers/__init__.py 和 web/app.js。先备份。重启工具并刷新网页。

## 改动说明
- 新驱动头文件替代旧版本，保留原厂许可证。
- 移除 EMX 已被 #if 0 禁用的项目队列依赖声明及 EMX/FAIRY 中项目专用计时日志；不修改原点云坐标计算公式。
- 增加 array 头文件、IMU 空回调（仅点云模式）和基本包长检查，新增四种型号映射。
- 仍由 Python 接收 UDP，原生库解析；不启用 PCAP、PCL、ROS、Qt。
- 当前 Linux x86_64 环境构建成功，13 种速腾型号的创建/销毁接口烟测通过；未测试真实 UDP 报文、Windows/ARM64 编译和 Ubuntu 20.04 ABI。
- GitHub 工作流在 Ubuntu 20.04 容器构建两个 Linux 架构；Windows 使用 MSVC。以实际 Actions 日志为准。
