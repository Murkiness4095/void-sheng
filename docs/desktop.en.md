# Desktops

[Project home](../README.en.md) · [简体中文](desktop.md)

Both layouts offer the same profiles.

Firefox includes the Simplified Chinese language pack and requests Simplified Chinese first. Graphical images include UPower, power-profiles-daemon and the Freedesktop sound theme. Available power profiles depend on the backend. The tested Sheng system reports a placeholder driver, and power savings remain unmeasured.

Niri and Umbriel expose the desktop session bus at the path used by MiPPS notifications. Notification delivery was tested on the device. The complete fast-charger notification sequence still needs verification.

| Profile | Session | Login |
| --- | --- | --- |
| `tty` | Text console | Console login |
| `kde` | KDE Plasma, Dolphin and Konsole | SDDM |
| `gnome` | GNOME | GDM |
| `niri` | Niri with Noctalia | greetd and Noctalia Greeter |
| `umbriel` | Umbriel with Noctalia | greetd and Noctalia Greeter |

Every profile includes Fastfetch, Firefox, Fcitx5 and Rime. Graphical applications need a graphical session. In a graphical session, use Ctrl+Space to toggle the input method. KWin starts Fcitx5 as the Wayland input method on KDE. GNOME starts it through desktop autostart. Niri and Umbriel start it from the compositor configuration.

## Niri and Umbriel

Noctalia supplies the bar, Luciole the file manager, Fuzzel the application launcher and Kitty the terminal.

Niri uses `xwayland-satellite` for X11 applications. Umbriel starts its integrated Xwayland session on demand with the packaged `xorg-server-xwayland` server.

| Action | Niri | Umbriel |
| --- | --- | --- |
| Fuzzel / Luciole / Kitty | Super+D / E / Enter | Super+D / E / Enter |
| Open terminal | Super+T | Super+Enter |
| Noctalia launcher / control center | Super+Space / Super+S | Tap Super / Super+S |
| Focus / move | Super+arrows / Super+Ctrl+arrows | Super+arrows / Super+Shift+arrows |
| Previous / next workspace | Super+Page Up / Page Down | Super+Page Up / Page Down |
| Close window | Super+Q | Super+Q |
| Region / full-screen / window screenshot | Print / Ctrl+Print or Ctrl+F4 / Alt+Print | Print / Ctrl+Print or Ctrl+F4 / Alt+Print |
| Leave session | Super+Shift+E | Super+Escape |

The image copies the [Niri](../profiles/niri/config.kdl) or [Umbriel](../profiles/umbriel/config.toml) configuration into the new user's home directory. Include the profile and Actions run when reporting device behavior.
