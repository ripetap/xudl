# `xudl` — 纯 Xu 平台扩展与上层辅助库

[English](README.md) · [简体中文](README.zh-CN.md)

`xudl`（`github.com/xu-language/xudl`）是基于 **Plan B** 架构的轻量级纯 Xu 平台扩展层，直接复用 Xu 标准库 `#internal/platform` 驱动：

- **核心能力委托给 `xu` 标准库（`#window`、`#audio/stream`、`#gpu`、`#gpu/layout`、`#gpu/video`）**：零重复底层驱动代码、零 `libSDL3` 依赖、零 C/ObjC 源码文件。
- **`xudl` 独有系统扩展（`backend/*_ext.xu`）**：`input`（手柄轮询与震动）、`sys`（显示器、电源/电池、系统主题、区域语言、原生弹窗/文件对话框、打开 URL）、`audio.list_devices()` 与 `app.is_main_thread()`。
- **基础工具**：无锁 C 堆 SPSC 环形缓冲（`core/ring.xu`）、支持触控追踪的 O(1) 环形事件队列（`events`）、纯 Xu RGBA8 软件帧缓冲（`surface`）与纳秒级帧率节拍（`app`）。

## 包概览

| 包 | 职责 |
| :--- | :--- |
| `core` | 几何（`Rect`、`FRect`、`Color`）、像素转换与位图块拷贝、单调时钟（`sleep_ns`/`sleep_ms`/`FramePacer`）、无锁 C 堆 `SpscRing`、错误槽 |
| `events` | 可移植 HID 键码映射（macOS/Linux/Windows）、手柄常量、`#window/events` 转换（`from_stdlib`）、O(1) 环形 UTF-8/IME 校验事件队列（含触控追踪） |
| `backend` | 精简的 11 函数跨平台系统扩展契约（`$macos` / `$linux` / `$windows` / `$xuos`） |
| `window` | `#window` 薄封装，补充 `scale`/`bordered`/`resizable` 状态与 `xudl/events.Event` 转换 |
| `surface` | 纯 Xu RGBA8 `SoftwareSurface`，直接经由 `#window.present_rgba` 呈递 |
| `audio` | `#audio/stream` 封装，叠加 `backend` 提供的 `list_devices()` |
| `gpu` | 透传 `#gpu` / `#gpu/layout` / `#gpu/video` 常量与辅助函数，桥接 `xudl/window.Window` 到 `#gpu.Surface`，提供 `probe_compute_caps()` 与 LUT3D 辅助 |
| `input` | 手柄枚举/轮询与震动（`GameController`、Linux `jsdev` 非阻塞读取、Windows `XInput` 并映射至 `PAD_*`） |
| `sys` | 显示器、电源/电池状态、主题/语言、弹窗与文件对话框、打开 URL |
| `app` | 主线程检测（`is_main_thread`）与纳秒级控帧循环辅助（`pump_and_pace`） |

## 快速开始

```sh
make test
make smoke
make check
make build-targets
```

## 文档

- [架构说明](ARCHITECTURE.md) — Plan B 瘦身层次规则与标准库委托关系。
- [SDL3 能力对照矩阵](docs/SDL3_PARITY.md) — `xu` 标准库 `#internal/platform` 与 `xudl` 的能力映射。
- [集成冒烟测试](examples/integration_smoke.xu) — 单文件端到端覆盖 `window`/`surface`/`app`、`gpu` 计算与图形、`audio`、`input`、`events` 和 `sys`。

## 参考文献与致谢

请参见 [REFERENCES.md](REFERENCES.md) 获取本仓库引用的学术论文、技术规范与标准（每次发布前审计更新）。

## 许可证

基于 [Xu Commercial License 1.0](LICENSE) 许可（个人、非商业与评估用途免费；商业、生产及 AI/ML 训练用途需单独书面商业授权，详见 [xulang.org](https://xulang.org)）。
