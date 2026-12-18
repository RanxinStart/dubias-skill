# 一句话提示词

> 请从 https://github.com/RanxinStart/dubias-skill/releases/latest 根据当前系统下载对应的 skill（Windows x64 使用 dubias-windows-x64.skill，Apple 芯片 Mac 使用 dubias-macos-arm64.skill），解压后阅读并执行 SKILL.md，使用本地参考库对当前模型生成的样本进行相似度对比，输出排名并说明结果的局限。

## dubias-skill

基于 [Ikaleio/dubias](https://github.com/Ikaleio/dubias) 的本地模型指纹相似度匹配 skill，非上游官方项目。无需 Codex 账号：采样后使用随包参考库在本地评分，无需 Bun、Node.js、Python 或外部 API。

## 下载与使用

从 [Release](https://github.com/RanxinStart/dubias-skill/releases/latest) 选择：

- `dubias-windows-x64.skill`：Windows x64。
- `dubias-macos-arm64.skill`：Apple 芯片 Mac（arm64）。macOS 版本已静态检查，尚未进行 Mac 实机测试。

同页的 `dubias-skill-source.zip` 包含源码及构建说明，源码也可直接在本仓库查看。GitHub 自动生成的 Source code 压缩包对应旧标签，不包含后续提交的源码。

需要 agent 能运行本地程序并启动三个独立子代理；不同 agent 的工具调用可能需要适配，尚未验证所有环境。子代理实际使用的模型及宿主限制会影响样本。结果只表示与参考库中模型的相似程度，不能证明实际来源。

## 来源与许可

SDK 与参考数据固定于上游 commit `99c77bca4a9e07c9d17b9f3e44fd0c274e3356b7`，SDK 的 TLS 后端改为 native-tls。上游 MIT 版权与许可声明随 skill 包以 `LICENSE-dubias` 提供，源码中为 `crates/lmfpd/LICENSE`。
