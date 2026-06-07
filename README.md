# Portable TigerVNC Server

This folder contains an extracted TigerVNC x86_64 GNU/Linux package. It can be
used without installing TigerVNC system-wide and without root privileges.

The local helper script is:

```bash
./vnc-local
```

It runs `usr/bin/Xvnc` from this folder and stores runtime files in:

```bash
.vnc-local/
```

## AppImage

This folder can also be packaged as a single AppImage:

```bash
./build-appimage
```

The generated file is:

```text
dist/TigerVNC-Portable-1.16.2-x86_64.AppImage
```

Use it like the local helper:

```bash
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage passwd
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage start
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage status 2
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage stop 2
```

Connect with the bundled viewer:

```bash
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage viewer localhost:5902
```

Run the bundled `Xvnc` directly:

```bash
./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage xvnc -version
```

The AppImage is read-only when mounted, so its runtime state defaults to:

```text
~/.local/state/tigervnc-portable/
```

Override it if needed:

```bash
VNC_CONFIG_DIR=/tmp/my-vnc-state ./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage start
```

The AppImage bundles the TigerVNC files and common runtime libraries. It still
does not bundle a full desktop environment, browser, Snap runtime, or every
possible Linux system library.

### Build With A Default Password

Builds embed a default VNC password so first run does not require `passwd`.
If no password is supplied, the default is:

```text
test1234
```

Recommended for real use: put a deployment-specific password in a temporary
file and build from that file:

```bash
printf '%s\n' 'change-me-now' > /tmp/tigervnc-password
VNC_PASSWORD_FILE=/tmp/tigervnc-password ./build-appimage
VNC_PASSWORD_FILE=/tmp/tigervnc-password ./build-portable-run
rm -f /tmp/tigervnc-password
```

Inline form:

```bash
VNC_PASSWORD='change-me-now' ./build-appimage
VNC_PASSWORD='change-me-now' ./build-portable-run
```

Disable the embedded default password:

```bash
VNC_NO_DEFAULT_PASSWORD=1 ./build-appimage
VNC_NO_DEFAULT_PASSWORD=1 ./build-portable-run
```

The generated package contains an obfuscated TigerVNC password file. It is not
strong encryption; anyone with the artifact should be treated as someone who may
eventually recover or reuse that password. Use a deployment-specific password.

At runtime, the package copies the embedded default password to the writable
state directory only when no password exists yet. Existing user passwords are not
overwritten.

Most AppImages need the FUSE 2 compatibility library. On Ubuntu 24.04 and newer
that package is normally:

```bash
sudo apt install libfuse2t64
```

If you cannot or do not want to install FUSE, use AppImage extract-and-run mode:

```bash
APPIMAGE_EXTRACT_AND_RUN=1 ./dist/TigerVNC-Portable-1.16.2-x86_64.AppImage start
```

or build/use the no-FUSE self-extracting executable:

```bash
./build-portable-run
./dist/TigerVNC-Portable-1.16.2-x86_64.run passwd
./dist/TigerVNC-Portable-1.16.2-x86_64.run start
./dist/TigerVNC-Portable-1.16.2-x86_64.run viewer localhost:5902
```

The `.run` file extracts once into:

```text
~/.cache/tigervnc-portable/1.16.2/
```

Remove that extracted cache with:

```bash
./dist/TigerVNC-Portable-1.16.2-x86_64.run --clean
```

## Requirements

This is not a universal Linux binary bundle. It is portable only across
compatible x86_64 GNU/Linux systems that already have the required runtime
libraries.

The host system must provide enough standard Linux/X11 libraries for these
binaries to run. The desktop session shown inside VNC also comes from the host
system unless you explicitly provide your own session command.

Useful host tools, if available:

- `xauth`
- `dbus-launch`
- a desktop session such as XFCE, MATE, GNOME, KDE Plasma, Openbox, Fluxbox, or
  at least `xterm`

If no desktop session is found, `Xvnc` can still start with a blank display.

## First Run

Create a VNC password:

```bash
./vnc-local passwd
```

Start VNC. The helper auto-selects a free display:

```bash
./vnc-local start
```

The command prints the selected display and port. For example, if it selected
`:2`, connect to it locally:

```bash
./usr/bin/vncviewer localhost:5902
```

Stop it:

```bash
./vnc-local stop 2
```

Check status:

```bash
./vnc-local status 2
```

## Display Numbers and Ports

VNC port numbers are calculated as:

```text
5900 + display number
```

Examples:

```bash
./vnc-local start

./vnc-local start 1
./usr/bin/vncviewer localhost:5901

./vnc-local start 2
./usr/bin/vncviewer localhost:5902

./vnc-local start 9
./usr/bin/vncviewer localhost:5909
```

If a display is already in use, choose another number or omit the display number
and let the helper select one.

## Screen Size

Set the VNC screen size with `VNC_GEOMETRY`:

```bash
VNC_GEOMETRY=1280x720 ./vnc-local start 2
VNC_GEOMETRY=1920x1080 ./vnc-local start 2
VNC_GEOMETRY=2560x1440 ./vnc-local start 2
```

## Color Depth

Set color depth with `VNC_DEPTH`:

```bash
VNC_DEPTH=24 ./vnc-local start 2
```

## Desktop Session

By default, `vnc-local` auto-detects a session from the host system.

It first tries common VNC-friendly commands such as:

```text
startxfce4
mate-session
openbox-session
fluxbox
xterm
xmessage
```

Then it checks:

```text
/usr/share/xsessions/*.desktop
```

You can override the session command:

```bash
VNC_SESSION=startxfce4 ./vnc-local start 2
VNC_SESSION=mate-session ./vnc-local start 2
VNC_SESSION=openbox-session ./vnc-local start 2
VNC_SESSION=xterm ./vnc-local start 2
```

If the session needs a matching name:

```bash
VNC_SESSION=startxfce4 VNC_SESSION_NAME=xfce ./vnc-local start 2
```

## Localhost Binding

The helper starts VNC with `-localhost`, so the server listens only on the local
machine.

For remote access, use SSH forwarding:

```bash
ssh -L 5902:localhost:5902 user@remote-host
```

Then connect from your local machine:

```bash
./usr/bin/vncviewer localhost:5902
```

## Runtime Files

The helper stores local state in:

```text
.vnc-local/
```

Common files:

```text
.vnc-local/passwd
.vnc-local/Xauthority
.vnc-local/Xvnc-<display>.pid
.vnc-local/session-<display>.pid
.vnc-local/Xvnc-<display>.log
.vnc-local/session-<display>.log
```

To use another state directory:

```bash
VNC_CONFIG_DIR=/tmp/my-vnc-state ./vnc-local start 2
```

## Troubleshooting

If start fails, read the logs:

```bash
cat .vnc-local/Xvnc-2.log
cat .vnc-local/session-2.log
```

If the display is in use:

```text
Display :1 appears to be in use
```

Use another display, or let the helper choose:

```bash
./vnc-local start
./vnc-local start 2
```

On some Fedora Live sessions, the current graphical login may already use
display `:1`. That is normal; it does not mean TigerVNC is already running.

If you killed VNC with `kill -9` or `pkill -9`, a stale lock may remain in
`/tmp`. The launcher removes stale lock files when the recorded process is no
longer running. Prefer the normal stop command:

```bash
./vnc-local stop 1
```

If no desktop appears, the host may not have a desktop session installed. Try a
specific command:

```bash
VNC_SESSION=xterm ./vnc-local start 2
```

If the VNC viewer connects but shows only a black screen, the VNC server is
running but the desktop/session command did not create a visible usable window.
Check the session log:

```bash
cat .vnc-local/session-2.log
```

For a minimal visibility test, start a new display with:

```bash
VNC_SESSION=xmessage ./vnc-local start
```

Modern GNOME applications such as Firefox, Ptyxis, GNOME Terminal, Files, and
other single-instance/DBus-activated apps may open on the main desktop instead
of inside VNC if they attach to the existing Wayland or DBus session. The helper
tries to isolate the VNC session by forcing X11-related environment variables,
unsetting `WAYLAND_DISPLAY`, and using a private DBus session when available.
For reliable VNC testing, prefer simple X11 applications such as `xterm` or a
lightweight desktop session like XFCE/MATE/Openbox.

Firefox can be forced to use a separate profile:

```bash
VNC_SESSION=firefox ./vnc-local start
```

On Ubuntu, Firefox and Chromium may be Snap packages. Snap-packaged browsers can
fail under an isolated/private DBus session, or attach to the existing desktop
session if they use the host DBus session. If the browser exits quickly or the
VNC screen stays black, try the host DBus mode:

```bash
VNC_DBUS=host VNC_SESSION=firefox ./vnc-local start
VNC_DBUS=host VNC_SESSION=chromium ./vnc-local start
VNC_DBUS=host VNC_SESSION=chromium-browser ./vnc-local start
```

`VNC_DBUS` accepts:

```text
private  default; creates an isolated DBus session
host     keeps the current user DBus session
none     unsets DBUS_SESSION_BUS_ADDRESS and starts without a private bus
```

If the browser opens on the main desktop instead of VNC, it is reusing the
existing desktop session. In that case, prefer `xterm`, `ptyxis`, or a full
lightweight session such as XFCE/MATE/Openbox for VNC.

If the browser connects but shows a black VNC screen, the browser may have
started without a usable window manager/compositor/portal environment, or it may
be failing GPU/WebRender setup under `Xvnc`. The helper disables Wayland and
requests software rendering for browser sessions, but browsers are still less
reliable as the only VNC session command. Prefer starting a lightweight desktop
or window manager first, then launch the browser inside it.

On Fedora Live, the available session may be GNOME. GNOME often does not start
cleanly inside a standalone VNC server. Installing Fedora to disk is usually not
the important difference; having a VNC-friendly session is. Try installing or
providing a lightweight session such as XFCE, MATE, Openbox, Fluxbox, or xterm,
then start with an explicit session command:

```bash
VNC_SESSION=startxfce4 ./vnc-local start 2
VNC_SESSION=openbox-session ./vnc-local start 2
VNC_SESSION=xterm ./vnc-local start 2
```

If the binary does not run, check missing libraries:

```bash
ldd usr/bin/Xvnc
ldd usr/bin/vncviewer
ldd usr/bin/vncpasswd
```

## Limitations

This folder is no-install, user-level, and relocatable, but it is not fully
self-contained.

It does not include:

- all shared Linux runtime libraries
- a full desktop environment
- a window manager
- fonts for every system
- system service integration

For true "drop on any Linux system and run" behavior, build or package a more
self-contained runtime, such as an AppImage-style bundle, a container image, or
a custom build with bundled dependencies.
