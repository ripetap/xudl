# `xudl` Architecture (Plan B Slim Extension Layer)

Core windowing, surface presentation, audio streams, and Metal/Vulkan/D3D12 GPU drivers live directly inside the **Xu standard library (`#internal/platform`)** — zero `libSDL3` dependency and zero duplicate driver code in `xudl`.

`xudl` is a lightweight pure-Xu extension and ergonomics layer built on top of Xu stdlib:

```text
                       app (main-thread guard & ns-paced loop)
                  /     |       |        |       \
             window  surface  audio     gpu    input / sys
               |        |       |        |         |
               |   #window   #audio    #gpu     backend (OS ext only:
               |   (stdlib)  /stream  (stdlib)  $macos/$linux/$windows/$xuos)
               |             (stdlib)              |
               +----------------+------------------+
                                |
                             events (O(1) ring queue, HID maps, touch tracking)
                                |
                              core (geometry, pixels, clock, SPSC ring, error slot)
```

## Layer Rules

1. `core` depends only on Xu stdlib (`#errors`, `#ffi`, `#math`, `#time`).
2. `events` depends only on `core` and pure Xu stdlib (`#unicode/utf8`, `#window/events`). Zero `#ffi` or OS calls.
3. `backend` implements **only** the 11 OS-extension entry points absent from Xu stdlib: `be_is_main_thread`, `be_audio_list_devices`, `be_input_poll_gamepads`, `be_input_gamepad_rumble`, `be_sys_displays`, `be_sys_power_info`, `be_sys_theme`, `be_sys_locale`, `be_sys_message_box`, `be_sys_file_dialog`, `be_sys_open_url`.
4. `window`, `surface`, `audio`, and `gpu` delegate directly to `#window`, `#audio/stream`, `#gpu`, `#gpu/layout`, and `#gpu/video` (with `audio.list_devices` calling `backend`). No custom `NSWindow`/`NSView` subclasses are registered by `xudl`, so `xudl` coexists cleanly with `#window` and `#ui` in the same process.
5. `input`, `sys`, and `app` expose the OS-extension APIs and nanosecond frame pacing.

## Real-Time Audio Safety

`core/ring.xu` provides a standalone lock-free C-heap SPSC ring buffer (`ffi.calloc`) using atomic 64-bit load/store/CAS counters (`spsc_read_into` executes with zero Xu heap allocations, strings, slices, channels, or locks; gain clamped to `0.0..16.0`).
