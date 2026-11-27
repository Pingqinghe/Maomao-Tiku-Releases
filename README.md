# 猫猫题库 · Mac 公开构建

本仓库运行 Mac 空题库包构建和验收。程序从私有仓库读取，含题订单包由原私有发布流程处理。

在 Actions 中手动运行 **Build and verify Mac empty-bank package**，输入与仓库变量 `APPROVED_SOURCE_COMMIT` 一致的完整提交 SHA。默认在 Apple Silicon 和 Intel 上使用各自的专用测试码完成首次激活、保存与重启。关闭 `runtime_acceptance` 时只验实际 ZIP、签名、架构和空库。

两个验收作业读取同一个加密构建工件。填写同一提交的成功构建运行编号 `package_run_id` 可在工件过期前复验，直接复用原包。运行摘要只包含提交、架构、ZIP 哈希和验收状态。此工作流不创建 Releases。
