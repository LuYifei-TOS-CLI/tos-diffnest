# diffnest for TerraMaster TOS

在终端运行 diffnest，可忽略指定的大小写和空值差异，比较 JSON 与 YAML 文件。上游开发者为 sters，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-diffnest/releases)

```sh
diffnest -ignore-value-case original.json exported.yaml
```

示例适合核对两个导出工具生成的配置，同时忽略字符串大小写差异。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/sters/diffnest/releases/tag/v1.7.0) · [对应版本源码](https://github.com/sters/diffnest/tree/v1.7.0)
