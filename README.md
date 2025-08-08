ESP32-S3 & Wokwi 调试 demo
===

ref:
- https://docs.wokwi.com/guides/diagram-editor
- https://esp32.implrust.com/std-to-no-std/linker-script.html
- https://narukara.github.io/rust-on-esp-book-zh-cn/writing-your-own-application/generate-project/index.html
- https://github.com/wokwi/esp32-idf-hello-wifi/blob/main/.vscode/launch.json


### 环境准备

#### 安装 vscode 插件

- https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools
- https://marketplace.visualstudio.com/items?itemName=wokwi.wokwi-vscode

#### 准备 gdb 调试工具

如果是通过 `cargo build/run` 自动安装的 espidf 工具，那么会缺失 gdb 工具，需要手动下载，并放置到对应目录

可放置和 esp 工具链同目录中

![1754665435204](image/README/1754665435204.png)

xtensa-esp-elf-gdb 下载地址：https://github.com/espressif/binutils-gdb/releases/download/esp-gdb-v16.2_20250324/xtensa-esp-elf-gdb-16.2_20250324-x86_64-w64-mingw32.zip


### 调试

- 键盘输入 "F1" -> 选择 "Wokwi: Start Simulator and Wait for Debugger"

![1754665041099](image/README/1754665041099.png)

- .rs 文件设置断点

![1754665133756](image/README/1754665133756.png)

- 选择 Debug 菜单 -> 选择 "Wokwt GDB" 开始调试

![1754664997507](image/README/1754664997507.png)


### 注意
- wokwi 在使用过程中需要联网
- 每一次调试需要先启动 wokwi 模拟器
- 如果调试结束了，需要重新启动 wokwi 模拟器，才能重新调试
