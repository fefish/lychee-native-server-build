# lychee-native-server-build

一次性的 CI 仓：把 `lychee-arena-server.jar` 编成**防反编译的原生二进制**（GraalVM native-image），**Windows 和 Linux 各一个**。

- `lychee-arena-server.jar` 已内嵌 native-image 配置（反射/资源配置 + `native-image.properties` 构建参数）与 fastjson 关 ASM 补丁，因此 CI 每个平台只需一行 `native-image -jar ... -o ...`，**不含源码、不需 Maven**。
- 推送或手动触发 `Build native server (Windows exe + Linux ELF)` 工作流，跑完在该次运行的 **Artifacts** 里下载：
  - `lychee-arena-server-windows-x64` → `lychee-arena-server.exe`（Windows PE，给 Windows 选手）
  - `lychee-arena-server-linux-x64` → `lychee-arena-server`（Linux ELF，给 Linux 选手）
- 两个都是原生机器码，运行不需要 Java，二进制内无 Java 字节码。原生二进制**跟操作系统绑定**：exe 只能 Windows 跑，ELF 只能 Linux 跑。

> 私有仓：jar 可被反编译，切勿公开。发给选手的是 exe / ELF。
