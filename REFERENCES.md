# References & Acknowledgments

> **Maintenance Rule**: This file is audited and updated before every release (and whenever new algorithms, papers, protocols, or technical standards are introduced).

**`xudl`** (`github.com/xu-language/xudl`) provides a slim pure-Xu peripheral, system-utility, and ergonomics layer built atop Xu stdlib (`#window`, `#audio/stream`, `#gpu`), informed by the following platform APIs and open specifications.

## Graphics, Input, Audio & OS Specifications

- **GPU & Video Layout**: Khronos [*Vulkan Specification*](https://registry.khronos.org/vulkan/) and Apple Metal, delegated via Xu stdlib `#gpu`, `#gpu/layout`, and `#gpu/video` (`gpu/`).
- **Audio Device Enumeration**: Apple CoreAudio Hardware Services (`backend/macos_ext.xu`), Linux ALSA `/proc/asound/cards` (`backend/linux_ext.xu`), Windows WASAPI (`backend/windows_ext.xu`).
- **Input & Peripherals**: USB-IF [*HID Usage Tables*](https://usb.org/hid) (`events/keys.xu`); Apple `GameController.framework` (`backend/macos_input.xu`), Linux Joystick API `jsdev` (`backend/linux_ext.xu`), Windows XInput (`backend/windows_ext.xu`).
- **System Services & Display**: Apple AppKit (`NSScreen`, `NSAlert`, `NSOpenPanel`, `NSSavePanel`, `NSWorkspace`) and IOKit Power Sources (`backend/macos_sys.xu`); Linux X11 `XDisplayWidth`/`XDisplayHeight` and sysfs `power_supply` (`backend/linux_ext.xu`); Windows Win32 `SystemParametersInfoW`, `GetSystemPowerStatus`, `RegGetValueW`, `MessageBoxW`, `ShellExecuteW` (`backend/windows_ext.xu`).
- **API Parity Reference**: Simple DirectMedia Layer (SDL3) capability mapping (`docs/SDL3_PARITY.md`).
