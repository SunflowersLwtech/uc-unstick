# uc-unstick

Fix for a macOS Universal Control failure. You move the pointer onto another Mac, it moves fine, but **clicks do nothing and the pointer won't go back**.

In the case we hit, the cause was that the target Mac believed its left mouse button was still held down. `uc-unstick` checks for that state and clears it. It is a single zsh script that uses only what ships with macOS.

Reported to Apple as **FB25785181**.

## Symptoms

- The pointer reaches the other Mac and moves, but clicks are ignored.
- Pushing it back toward the source Mac does nothing, every time.
- On the stuck Mac, `log show --predicate 'process == "UniversalControl"'` shows this sequence on every attempt:

  ```
  IDS <peer>: preparing drag session
  [DRAG] controller: drag send() without active drag: NSOSStatusErrorDomain (-6757)
  IDS <peer>: Failed preflighting (preflightingDragControllerSend), remain connected
  ```

  A healthy crossing logs `skipping drag session` instead.

The Mac thinks a button is held, so it treats each crossing as a drag. There is nothing to drag, the drag preflight fails, and Universal Control gives up on the handoff. Clicks don't register for the same reason: the button is already "down".

## Install

```sh
sudo mkdir -p /usr/local/bin
sudo curl -fsSLo /usr/local/bin/uc-unstick https://raw.githubusercontent.com/SunflowersLwtech/uc-unstick/main/uc-unstick
sudo chmod 755 /usr/local/bin/uc-unstick
```

`/usr/local/bin` is on the default `PATH`, but a fresh Apple silicon Mac may not have the folder yet, hence the `mkdir`.

Install it on the Mac that gets stuck. That is usually the Mac you share *to*, but installing it on both doesn't hurt.

## Use

When you are stuck, run it **on the stuck Mac**:

```sh
uc-unstick            # check, and release any button that reads as held
uc-unstick --check    # only report; exit status 1 if a button reads as held
uc-unstick --logs     # show the Universal Control log lines for this failure (last 30m)
```

You probably can't type on the stuck Mac, because its pointer and keyboard are held by the broken session. Two ways around that:

- **From the other Mac over SSH** (enable *System Settings › General › Sharing › Remote Login* on the target first):
  ```sh
  ssh user@stuck-mac.local uc-unstick
  ```
- **Without any tools:** press and release a button on a mouse plugged into the stuck Mac.

Example:

```
$ uc-unstick
stuck: left button reads as held
released: left -> no buttons held
```

### Keep it fixed automatically (optional)

`--watch` checks every few seconds. It releases a button only after the button has read as held for `--hold` seconds in a row (default 20). A real drag rarely lasts that long, but if you hold buttons down for long stretches on purpose, raise `--hold`.

```sh
uc-unstick --watch --hold 20 --interval 5
```

To run it at login, save this as `~/Library/LaunchAgents/tech.sunflowers.uc-unstick.plist`, then run `launchctl load ~/Library/LaunchAgents/tech.sunflowers.uc-unstick.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>tech.sunflowers.uc-unstick</string>
  <key>ProgramArguments</key><array>
    <string>/usr/local/bin/uc-unstick</string><string>--watch</string>
    <string>--hold</string><string>20</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>/tmp/uc-unstick.log</string>
  <key>StandardErrorPath</key><string>/tmp/uc-unstick.log</string>
</dict></plist>
```

## Permissions

Releasing the button means posting a synthetic mouse-up event. That needs **Accessibility** permission for whatever runs the script, such as Terminal or iTerm, or `sshd-keygen-wrapper` for SSH sessions. Without the permission macOS drops the event silently. `uc-unstick` notices that the state didn't change and tells you which setting to change.

**The LaunchAgent has no Accessibility permission by default.** In our test on macOS 27.2, `--watch` running as a LaunchAgent detected a held left button after 20 seconds, but every release was dropped, and the log showed the permission message. Running it manually over SSH worked. macOS attributes the LaunchAgent to `/bin/zsh`, the shell that runs the script, not to `uc-unstick`: on the agent's first run it recorded a denied Accessibility entry for `/bin/zsh`. We have not tested allowing that entry. Allowing it would also give the permission to any other zsh script run as a LaunchAgent. If you allow it anyway, run the held-button test: create a held button, wait about 25 seconds, and check `/tmp/uc-unstick.log` for `released:`.

Reading the state (`--check`) needs no permission.

## How it works

- Reads `NSEvent.pressedMouseButtons` (the bitmask of buttons the window server considers down).
- For each set bit, posts the matching mouse-up event (`kCGEventLeftMouseUp`, `kCGEventRightMouseUp`, `kCGEventOtherMouseUp`) at the current pointer position through `kCGHIDEventTap`.
- Reads the state again and reports whether it cleared.

Releasing a button that isn't really held changes nothing, so the script is safe to run at any time.

## Tested

On macOS 27.2 (Mac mini, M6) we put a button into the held state with a synthetic mouse-down, then ran each mode:

- `--check` reported it with exit status 1.
- `uc-unstick` cleared it and exited 0.
- `--watch --hold 3` cleared a held right button after 3 seconds.

On the real failure, posting the same mouse-up returned `pressedMouseButtons` to 0, and clicks and crossings back to the source Mac worked again right away.

## What is still unknown

We don't know what put the button into the held state in the first place. Candidates are a USB mouse attached to the target Mac, or a release that got lost while crossing an edge with the trackpad pressed. If you can reproduce it, add details to an issue here. Better still, file your own Feedback Assistant report and mention FB25785181.

## Other macOS failures documented here

- [External display "No Signal" while macOS still sees it](display-no-signal.md) — headless Mac mini (M6) diagnosis over SSH: hot-plug bouncing at QHD 120Hz plus aggressive display re-sleep, and the two-command fix (`caffeinate -d` + `displayplacer` pin to 60Hz).

## License

MIT
