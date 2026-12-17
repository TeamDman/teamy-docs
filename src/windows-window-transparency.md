# Diagnose window transparency on Windows

An opaque or black window can come from different layers. Identify the effect first; do not start by changing every graphics setting or reinstalling a driver.

| Effect | What to check |
| --- | --- |
| Mica or Desktop Acrylic | Windows [system backdrops](https://learn.microsoft.com/en-us/windows/apps/develop/ui/system-backdrops) are materials requested by the application. Mica is a tinted material, not a live see-through view of arbitrary windows behind it. Check [Windows Transparency effects](https://support.microsoft.com/en-us/windows/experience/personalization/personalize-your-colors-in-windows) and the app's own appearance setting. |
| A transparent Bevy or game-engine window turns black | Check whether the app requests a transparent window, clears its background with alpha, and gets a compatible window-surface alpha mode. Record the GPU driver and actual renderer backend. Engine transparency is not evidence about a different desktop application's sidebar. |
| Only a sidebar stays opaque | Compare the app's setting off/on against the same background, window placement, theme and focus. Check another visible Windows backdrop as a control. If only one app is affected, record that app's build and compare its own composition; don't assume it draws the sidebar through Vulkan or OpenGL. |

## The Bevy and NVIDIA case

[Bevy #7544](https://github.com/bevyengine/bevy/issues/7544) tracks a transparent window appearing opaque on Windows. In the [April 30, 2025 report](https://github.com/bevyengine/bevy/issues/7544#issuecomment-2840720210), TeamDman reported that **Vulkan/OpenGL present method → Prefer native** in NVIDIA Control Panel restored transparency on his setup. A later participant also reported success. The post links a [Godot per-pixel transparency report](https://github.com/godotengine/godot/issues/76167#issuecomment-2042425498) as related prior art. This is a reported driver-setting workaround, not a universal fix or proof of which path fails on any other machine.

## Where the NVIDIA setting lives

1. In **NVIDIA App → Graphics → Program Settings**, check whether the exact setting is offered for the affected program. [NVIDIA's transition note](https://www.nvidia.com/en-gb/geforce/news/007-first-light-geforce-game-ready-driver/) describes the move of program settings from the old panel to the app. Availability of an individual setting can differ.
2. In **NVIDIA Control Panel → Manage 3D settings → Program Settings**, select or add the actual application executable. If the separate Control Panel is absent, use the [official Microsoft Store listing](https://apps.microsoft.com/detail/9nf8h0h7wmlt) rather than replacing the graphics driver just to look for the switch.
3. Note the original setting. If **Vulkan/OpenGL present method** is exposed, set **Prefer native**, apply, and fully quit and reopen the affected application. Repeat the same visual test. If there is no improvement, restore the original value. Do not change the global profile just to work around not being able to select a packaged app's executable.

**Codex status:** the Bevy report makes this a plausible experiment only if the relevant rendering path uses the setting. No Codex sidebar fix was established here. If the app cannot be matched to a per-program profile, leave the setting alone and report the app/OS versions and whether another app's backdrop works. See [screen capture and window inspection](screen-capture.md) for capturing comparable evidence without exposing unrelated windows.
