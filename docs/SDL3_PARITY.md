# SDL3 Parity Matrix (`xu` Stdlib `#internal/platform` + Slim `xudl`)

Under **Plan B**, core windowing, surface presentation, audio streams, and Metal/Vulkan/D3D12 GPU drivers live solely in **`xu` stdlib (`#internal/platform`)** — zero duplicate drivers, zero C/ObjC source files, and zero `libSDL3` runtime dependency. `xudl` delegates those domains directly to stdlib and provides the upper OS extension & utility layer (`input`, `sys`, `audio.list_devices`, `app`, `events.Queue`, `surface.SoftwareSurface`).

| SDL3 Domain | Provider | Public API | Notes |
| :--- | :--- | :--- | :--- |
| Init, Clock & Errors | `xudl/core` + `xudl/app` | `core.take_error`, `core.ticks_ns`/`ms`, `core.sleep_ns`/`ms`, `app.is_main_thread` | `pthread_main_np` / `gettid==getpid` / `GetCurrentThreadId` / XuOS `true` |
| Window Lifecycle & Desktop Extensions | `xu` `#window` (wrapped by `xudl/window`) | `window.open`, `close`, `show`, `hide`, `set_title`, `resize`, `state`, `safe_area`, `set_min_size`, `set_max_size`, `set_bordered`, `set_resizable`, `minimize`, `maximize`, `restore`, `raise`, `set_hit_test_margins`, `set_live_resize_callback` | Coexists cleanly with `#window`/`#ui` (no duplicate `NSWindow`/`NSView` subclasses) |
| Clipboard & Cursors | `xu` `#window` (wrapped by `xudl/window`) | `window.clipboard_text`, `set_clipboard_text`, `set_cursor`, `set_custom_cursor`, `set_cursor_visible` | Backed directly by `#internal/platform` |
| Events & Input Queue | `xu` `#window/events` + `xudl/events` | `window.pump`, `poll`, `events.from_stdlib`, `events.Queue` (O(1) ring + touch tracking), HID key maps | Pure Xu, zero `#ffi` |
| Software Surface | `xudl/surface` + `xu` `#window` | `surface.SoftwareSurface`, `surface.present_rgba`, `present`, `present_dirty` | Commits via `#window.present_rgba` |
| Audio Streams | `xu` `#audio/stream` (wrapped by `xudl/audio`) | `audio.open_playback`, `open_dummy_playback`, `submit_pcm16`, `submit_pcm16_i64`, `submit_f32`, `queued_bytes`/`frames`, `pause`, `set_gain`, `clear`, `driver_name` | Plus lock-free `core.SpscRing` utility (`0.0..16.0` gain) |
| Audio Device Enumeration | `xudl/audio` + `xudl/backend/*_ext.xu` | `audio.list_devices` | CoreAudio property query on macOS; `/proc/asound/cards` on Linux; default output fallback on Windows/XuOS |
| GPU Device, Render & Compute | `xu` `#gpu` / `#gpu/layout` / `#gpu/video` (re-exported by `xudl/gpu`) | `gpu.open`, `open_headless`, `open_surface`, `probe_compute_caps`, `create_lut3d_rgba8`/`16f`, `create_video_planes`, `nv12_plane_descs`, `p010_plane_descs` | Full 27 pixel formats, stencil, instanced draws, anisotropic/compare samplers, staged IOSurface/DMA-BUF import |
| Gamepads & Rumble | `xudl/input` + `xudl/backend/*_ext.xu` | `input.poll_gamepads`, `gamepad_count`, `set_rumble` | `GameController` (macOS, incl. `PAD_GUIDE`), non-blocking `/dev/input/js*` (Linux), cached `XInput` with `PAD_*` remap (Windows) |
| Displays, Power, Theme, Locale, Dialogs, URL | `xudl/sys` + `xudl/backend/*_ext.xu` | `sys.displays`, `power_info`, `system_theme`, `system_locale`, `message_box`, `open_file_dialog`, `save_file_dialog`, `pick_folder_dialog`, `open_url` | Native `NSScreen`/IOKit/`NSAlert`/`NSOpenPanel`/`NSWorkspace`, X11 + sysfs `BAT0`/`BAT1`, Win32 `SPI_GETWORKAREA`/`GetSystemPowerStatus`/`RegGetValueW`/`MessageBoxW`/`ShellExecuteW`, XuOS `XU_SYS_LOCALE_GET` |

## Ecosystem Status

Downstream repositories (`horizon`, `xum`, and `nexus`) already consume `xu` stdlib `#window`, `#audio/stream`, `#gpu`, `#gpu/layout`, and `#gpu/video` directly (`libSDL3` and `nexus_audio.xulib` are retired). `xudl/compat/` has been removed accordingly.
