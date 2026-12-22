# 鱼板启动器 · iOS 构建

运行 **Actions → Build YuBan iOS → Run workflow**，下载 `yuban-ios-1.0.1` 构建产物。目标为 iOS ARM64，包含标准及精简的 IPA、TIPA 和 SHA-256 校验表。侧载包不包含个人签名证书。本仓库不发布到 Releases。

`Yuban-iOS-source.zip` 为可复现构建输入，解压后包含 Rust、Objective-C、Web 界面、构建脚本和原说明；解压在空目录后也可在已安装依赖的 Mac 上运行 `bash scripts/build_ios.sh`。构建使用固定提交的 [Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS/tree/f98c4133c72d39e06ceac42b57cc4477c52105fc)。运行时及第三方依赖遵循各自许可。

公开版不含 CurseForge 密钥，相关服务可能受限。自动检查包结构、原生可执行文件、应用标识、界面和运行时；不代表已经完成真机运行测试。

### 1.0.1 · iOS 整合包安装修复
首页和下载页共用安装流程。内置清单绑定官方发布文件的字节数和 SHA-256；解压后核对模组和实例，再显示安装完成。1.8.9 仍需兼容的移动端发布版，不会替换为原版。构建检查与真机游戏运行是两项独立验证。
