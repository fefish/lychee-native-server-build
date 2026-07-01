# lychee-native-server-build

一次性的 CI 仓：把 `lychee-arena-server.jar` 编成**防反编译的 Windows 原生 exe**（GraalVM native-image）。

- `lychee-arena-server.jar` 已内嵌 native-image 配置（反射/资源配置 + `native-image.properties` 构建参数）与 fastjson 关 ASM 补丁，因此 CI 只需一行 `native-image -jar ... -o ...`，**不含源码、不需 Maven**。
- 推送或手动触发 `Build Windows native exe` 工作流 → 在该次运行的 **Artifacts** 里下载 `lychee-arena-server-windows-x64`（即 `lychee-arena-server.exe`）。
- exe 为原生机器码，运行不需要 Java，二进制内无 Java 字节码。

> 私有仓：jar 可被反编译，切勿公开。exe 才是发给选手的产物。
