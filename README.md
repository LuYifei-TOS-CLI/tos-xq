# xq for TerraMaster TOS

使用 `xq` 格式化 XML、HTML 或按 XPath 提取内容。上游开发者为 Alexey Yuzhakov，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-xq/releases)

从示例 XML 中提取 `name` 的文本，输出 `archive`。

```sh
printf '%s\n' '<root><name>archive</name></root>' | xq -x '/root/name/text()'
```

## 隐私与来源

示例读取标准输入并在 TNAS 上解析 XML。提取结果显示在终端。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/sibprogrammer/xq) · [二进制发行](https://github.com/sibprogrammer/xq/releases/tag/v1.5.1)
