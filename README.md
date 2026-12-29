# `xudl` — Pure-Xu Platform Extension & Ergonomics Layer

[English](README.md) · [简体中文](README.zh-CN.md)

`xudl` (`github.com/xu-language/xudl`) is a slim pure-Xu extension layer built on top of the Xu standard library's `#internal/platform` driver under **Plan B**:

- **Core delegated to `xu` stdlib (`#window`, `#audio/stream`, `#gpu`, `#gpu/layout`, `#gpu/video`)**: zero duplicate OS window/audio/GPU drivers, zero `libSDL3` dependency, zero C/ObjC source files.
- **Unique `xudl` OS extensions (`backend/*_ext.xu`)**: `input` (gamepad polling & rumble), `sys` (displays, power/battery, theme, locale, native dialogs, URL open), `audio.list_devices()`, and `app.is_main_thread()`.
- **Utilities**: lock-free SPSC ring buffer (`core/ring.xu`), O(1) ring event queue with touch tracking (`events`), software RGBA8 framebuffer (`surface`), and nanosecond frame pacing (`app`).

## Packages

| Package | Responsibility |
| :--- | :--- |
| `core` | Geometry (`Rect`, `FRect`, `Color`), pixel format conversions & blitting, monotonic clock (`sleep_ns`/`sleep_ms`/`FramePacer`), lock-free C-heap `SpscRing`, process-local error slot |
| `events` | Portable HID scancode/keycode maps (macOS/Linux/Windows), gamepad constants, `#window/events` adapter (`from_stdlib`), O(1) circular UTF-8/IME-validated `Queue` with touch tracking |
| `backend` | Minimal 11-function OS extension contract (`$macos` / `$linux` / `$windows` / `$xuos`) for input, sys, audio device enumeration, and main-thread checks |
| `window` | Thin wrapper over `#window` exposing `scale`/`bordered`/`resizable` state fields and `xudl/events.Event` polling |
| `surface` | Pure-Xu RGBA8 `SoftwareSurface` presentation via `#window.present_rgba` |
| `audio` | Wrapper over `#audio/stream` plus `list_devices()` via `backend` |
| `gpu` | Re-exports `#gpu`, `#gpu/layout`, and `#gpu/video` constants/helpers, bridges `xudl/window.Window` to `#gpu.Surface`, and provides `probe_compute_caps()` / LUT3D helpers |
| `input` | Gamepad enumeration/polling & rumble (`GameController`, Linux `jsdev` non-blocking reads, Windows `XInput` mapped to `PAD_*`) |
| `sys` | Displays, power/battery status, system theme/locale, native message boxes & file dialogs, URL open |
| `app` | Main-thread guard (`is_main_thread`) & nanosecond-paced `pump_and_pace` loop helper |

## Quick Start

```sh
make test
make smoke
make check
make build-targets
```

## Documentation

- [Architecture](ARCHITECTURE.md) — Plan B slim layering rules and stdlib delegation.
- [SDL3 Parity Matrix](docs/SDL3_PARITY.md) — capability mapping across `xu` stdlib `#internal/platform` and `xudl`.
- [Integration Smoke](examples/integration_smoke.xu) — single-binary end-to-end smoke test covering `window`/`surface`/`app`, `gpu` compute & graphics, `audio`, `input`, `events`, and `sys`.

## References & Acknowledgments

See [REFERENCES.md](REFERENCES.md) for the academic papers, technical specifications, and standards cited by this repository (audited and updated before every release).

## License

Licensed under the [Xu Commercial License 1.0](LICENSE) (free for personal, non-commercial, and evaluation use; commercial, production, and AI/ML training uses require a separate written commercial license — see [xulang.org](https://xulang.org)).
