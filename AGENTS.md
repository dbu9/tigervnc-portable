# Agent Notes

## Project

This directory is an extracted TigerVNC 1.16.2 x86_64 GNU/Linux package.
The goal is to run TigerVNC from this folder without installing it system-wide
and without root for normal use.

Important files:

- `vnc-local` - local no-install launcher created for this folder
- `build-appimage` - reproducible AppImage builder
- `build-portable-run` - no-FUSE self-extracting executable builder
- `README.md` - user-facing usage documentation
- `usr/bin/Xvnc` - bundled VNC X server binary
- `usr/bin/vncviewer` - bundled viewer
- `usr/bin/vncpasswd` - bundled password tool
- `.vnc-local/` - runtime state/logs/passwords created by `vnc-local`
- `dist/TigerVNC-Portable-1.16.2-x86_64.AppImage` - generated AppImage
- `dist/TigerVNC-Portable-1.16.2-x86_64.run` - generated no-FUSE executable

## Key Constraints

This folder is relocatable, but not fully self-contained.

The binaries are dynamically linked and depend on host x86_64 GNU/Linux
libraries such as glibc, X11-related libraries, PAM, and other system libs.
It will not work on every Linux system as-is, especially Alpine/musl, ARM, old
distros, or hosts missing required libraries.

The folder does not include a desktop environment. `Xvnc` can run, but a visible
desktop/app must come from the host system or be provided by the user.

The AppImage bundles TigerVNC files and common runtime libraries, but it still
does not bundle a desktop environment, browser, Snap runtime, or every possible
host system library.

## AppImage

Build:

```bash
./build-appimage
```

Output:

```text
dist/TigerVNC-Portable-1.16.2-x86_64.AppImage
```

The builder downloads `appimagetool` into `build-appimage-tools/`, creates
`dist/TigerVNC-Portable.AppDir`, copies `usr/`, `etc/`, `vnc-local`, docs, icon,
and non-glibc runtime libraries detected by `ldd`, then packages the AppImage.

Build-time default password support:

Builds embed a default VNC password unless disabled. If `VNC_PASSWORD` and
`VNC_PASSWORD_FILE` are not supplied, the default password is `test1234`.

```bash
VNC_PASSWORD='secret' ./build-appimage
VNC_PASSWORD='secret' ./build-portable-run
```

or preferably:

```bash
printf '%s\n' 'secret' > /tmp/tigervnc-password
VNC_PASSWORD_FILE=/tmp/tigervnc-password ./build-appimage
VNC_PASSWORD_FILE=/tmp/tigervnc-password ./build-portable-run
rm -f /tmp/tigervnc-password
```

Disable embedding:

```bash
VNC_NO_DEFAULT_PASSWORD=1 ./build-appimage
VNC_NO_DEFAULT_PASSWORD=1 ./build-portable-run
```

This creates `default-passwd` in the AppDir/package using `vncpasswd -f`.
`AppRun` copies it to `$VNC_CONFIG_DIR/passwd` only when that file does not
exist. Existing runtime passwords are not overwritten. The embedded VNC password
file is obfuscated, not a strong secret.

The AppImage `AppRun` sets:

- `PATH` to include bundled `usr/bin` and `usr/sbin`
- `LD_LIBRARY_PATH` to include bundled `usr/lib` and `usr/lib64`
- `LIBGL_DRIVERS_PATH` to include bundled `usr/lib64`
- `VNC_CONFIG_DIR` to `~/.local/state/tigervnc-portable` when not set

AppImage command mapping:

```bash
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage passwd
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage start
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage stop 2
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage status 2
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage viewer localhost:5902
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage xvnc -version
```

Verified locally:

```bash
dist/TigerVNC-Portable-1.16.2-x86_64.AppImage status 77
dist/TigerVNC-Portable-1.16.2-x86_64.AppImage xvnc -version
APPIMAGE_EXTRACT_AND_RUN=1 dist/TigerVNC-Portable-1.16.2-x86_64.AppImage status 78
```

Most AppImages require FUSE 2. On Ubuntu 24.04+ the compatibility package is
typically `libfuse2t64`; without it, use:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 dist/TigerVNC-Portable-1.16.2-x86_64.AppImage start
```

or build the no-FUSE `.run` artifact:

```bash
./build-portable-run
dist/TigerVNC-Portable-1.16.2-x86_64.run status 79
dist/TigerVNC-Portable-1.16.2-x86_64.run xvnc -version
```

The `.run` file extracts to `~/.cache/tigervnc-portable/1.16.2/` and can clean
that cache with:

```bash
dist/TigerVNC-Portable-1.16.2-x86_64.run --clean
```

## Launcher Behavior

`./vnc-local` supports:

- `passwd`
- `start [display]`
- `stop [display]`
- `status [display]`

State defaults to `.vnc-local/`.

If `start` is run without an explicit display, the script auto-selects a free
display from `:1` through `:99`.

If a display is explicitly requested, the script refuses to use it when a live
lock/socket exists. It removes stale `/tmp/.X<N>-lock` files only when the PID
inside is no longer running.

VNC is started with `-localhost`, so remote access should use SSH forwarding.

Session auto-detection prefers VNC-friendly commands first:

- `startxfce4`
- `mate-session`
- `openbox-session`
- `fluxbox`
- `xterm`
- `xmessage`

Then it falls back to `/usr/share/xsessions/*.desktop`.

Explicit `VNC_SESSION=xterm` is expanded to a visible command:

```bash
xterm -geometry 100x30+40+40 -bg white -fg black -fa Monospace -fs 12
```

Explicit `VNC_SESSION=xmessage` is expanded to:

```bash
xmessage -center "TigerVNC is running. No desktop session was started."
```

Explicit `VNC_SESSION=firefox` is expanded to use `--no-remote` and a
display-specific profile under `.vnc-local/`.

The session subshell forces an X11-oriented environment:

- `XDG_SESSION_TYPE=x11`
- `GDK_BACKEND=x11`
- `QT_QPA_PLATFORM=xcb`
- `MOZ_ENABLE_WAYLAND=0`
- `WAYLAND_DISPLAY`, `GNOME_SETUP_DISPLAY`, and `DBUS_SESSION_BUS_ADDRESS` unset

It prefers `dbus-run-session`, then `dbus-launch`, then plain `sh`.

Modern GNOME apps such as Ptyxis, GNOME Terminal, Files, and Firefox may
otherwise attach to the existing Wayland/DBus session and open on the main
desktop instead of the VNC display. This is an app/session integration issue,
not an Xvnc issue.

`VNC_DBUS` can tune DBus handling:

- `private` - default; unset host bus and run under `dbus-run-session` or
  `dbus-launch`
- `host` - keep the current user bus; useful for Ubuntu Snap Firefox/Chromium
- `none` - unset `DBUS_SESSION_BUS_ADDRESS` and run without a private bus

Ubuntu Snap-packaged Firefox/Chromium can fail under `private` mode with portal
or snap cgroup errors. Try:

```bash
VNC_DBUS=host VNC_SESSION=firefox ./vnc-local start
VNC_DBUS=host VNC_SESSION=chromium ./vnc-local start
VNC_DBUS=host VNC_SESSION=chromium-browser ./vnc-local start
```

If the browser opens on the main desktop, it is reusing the host session. Prefer
`xterm`, `ptyxis`, or a real lightweight session for VNC.

Browser black screens can also be caused by running the browser as the only VNC
session with no window manager/compositor/portal environment, or by GPU/WebRender
setup under `Xvnc`. The launcher sets `LIBGL_ALWAYS_SOFTWARE=1`,
`MOZ_WEBRENDER=0`, and adds Chromium `--disable-gpu --disable-dev-shm-usage`.
Still prefer launching browsers inside XFCE/MATE/Openbox instead of as the
session command.

## Fedora Live Findings

Fedora Live may already use display `:1`. That is normal and not a TigerVNC
failure. Use:

```bash
./vnc-local start
```

or an explicit free display such as:

```bash
./vnc-local start 2
```

Black VNC screens observed so far were session/app issues, not VNC server
issues:

- `xterm: command not found`
- `mate-session: command not found`
- `/usr/share/xsessions/` empty

Minimal working test after installing `xterm`:

```bash
VNC_SESSION='xterm -geometry 100x30+40+40 -bg white -fg black -e /bin/bash' ./vnc-local start 2
./usr/bin/vncviewer localhost:5902
```

For a real desktop on Fedora, install a VNC-friendly session group:

```bash
sudo dnf install @xfce-desktop-environment
VNC_SESSION=startxfce4 ./vnc-local start
```

or:

```bash
sudo dnf install @mate-desktop-environment
VNC_SESSION=mate-session ./vnc-local start
```

Use these checks before blaming VNC:

```bash
command -v mate-session startxfce4 xfce4-session openbox-session fluxbox xterm xmessage
ls /usr/share/xsessions/
cat .vnc-local/session-<display>.log
cat .vnc-local/Xvnc-<display>.log
```

## Common Commands

Create password:

```bash
./vnc-local passwd
```

Start and auto-select display:

```bash
./vnc-local start
```

Connect:

```bash
./usr/bin/vncviewer localhost:5902
```

Stop:

```bash
./vnc-local stop 2
```

Check linked host libraries:

```bash
ldd usr/bin/Xvnc
ldd usr/bin/vncviewer
ldd usr/bin/vncpasswd
```
