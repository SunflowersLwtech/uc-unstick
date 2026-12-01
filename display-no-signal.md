# Mac mini "no signal" on an external display that macOS still sees

A second macOS failure we debugged on the same Mac mini (M6, macOS 27.2), documented here because the diagnosis path is reusable and the link-instability part looks like a reportable bug. Unlike uc-unstick, the fix is two commands, not a script.

## Symptoms

- External monitor shows **"No Signal"** after sleep/wake or input switching; reseating every cable changes nothing.
- The Mac is fully alive: SSH works, `system_profiler SPDisplaysDataType` lists the monitor as `Online: Yes`.
- The display briefly lights up when poked remotely, then goes dark again seconds later.
- Over time the negotiated mode flaps on its own: `2560x1440 @ 120Hz` ↔ `1920x1080 @ 60Hz`, and the display name alternates between its EDID name ("Mi Monitor") and a generic "Display".

## Environment

- Mac mini (Mac18,5, Apple M6), macOS 27.2 (26B123), headless (SSH only, no keyboard/mouse attached).
- 27" Xiaomi "Mi Monitor", 2560x1440, capable of 120Hz, connected **HDMI direct** (all Thunderbolt ports empty).
- Same monitor works fine from a MacBook Air through a USB-C dock on a different input.

## Diagnosis (all remote, over SSH)

1. **The Mac never lost the display.** `system_profiler` showed `Online: Yes` the whole time, with `Display Asleep: Yes`. So "no signal" on the monitor did not mean the GPU stopped outputting — two different states were being conflated.
2. **The link physically drops and re-enumerates.** At one moment `displayplacer` returned `Unable to find screen <id>` — the display was gone from the display list entirely, not asleep — then it reappeared seconds later. The 120Hz ↔ 60Hz mode flapping and the EDID name appearing/disappearing are the same hot-plug bounce seen from the other side.
3. **Aggressive re-sleep explains "lights up then dies".** `pmset -g` showed `displaysleep 10`. On a headless machine the user-idle timer is always far past 10 minutes, so a short wake pulse (`caffeinate -u -t 2`) lights the panel and the system puts it straight back to sleep the moment the assertion expires. This is configured behavior, not a bug, but it perfectly mimics a dead display.
4. **Cross-check isolated the path.** MacBook Air → dock → same monitor: stable. So the monitor panel and the dock path are good; suspicion concentrates on the mini's HDMI cable/port or the monitor's HDMI input, which only the mini uses.

## Fix

```sh
# 1. Stop the display from ever sleeping (no sudo needed; survives until reboot)
nohup caffeinate -d >/dev/null 2>&1 &

# 2. Wake the output and pin a mode the link can actually hold
brew install displayplacer   # if missing
caffeinate -u -t 2
displayplacer "id:<persistent-screen-id> res:2560x1440 hz:60 color_depth:8 scaling:off origin:(0,0) degree:0"
```

Get `<persistent-screen-id>` from `displayplacer list`. Verify with:

```sh
pmset -g assertions | grep PreventUserIdleDisplaySleep   # must be 1
system_profiler SPDisplaysDataType                        # Online: Yes, no "Display Asleep"
```

Result: display stayed on at 2560x1440 @ 60Hz, stable across repeated checks. The permanent version of step 1 is System Settings › Lock Screen › "Turn display off when inactive" → Never (or `sudo pmset -a displaysleep 0`); `caffeinate -d` does not survive a reboot.

## What is still unknown

- Whether the hot-plug bouncing at 120Hz is the cable (bandwidth marginal), the mini's HDMI port, or the monitor's HDMI input. A certified HDMI 2.1 cable or USB-C→DP path is the next isolation step; 60Hz is stable enough to keep using meanwhile.
- Whether macOS could surface this better: a display that is `Online` but whose link keeps retraining looks identical to a healthy one in `system_profiler`, and the monitor's "No Signal" banner sends you to reseat cables that are fine.

## Feedback Assistant draft

Suggested report (reference the uc-unstick report FB25785181 as the same hardware):

> **Title:** Mac mini (M6) HDMI link repeatedly re-enumerates at 2560x1440@120Hz; display shows "No Signal" while macOS reports Online
>
> **Mac mini Mac18,5 (M6), macOS 27.2 (26B123), Xiaomi Mi Monitor 27" QHD 120Hz over HDMI.**
> After wake or input switching the monitor reports "No Signal" although `system_profiler SPDisplaysDataType` shows the display `Online: Yes`. The negotiated mode flaps between 2560x1440@120 and 1920x1080@60 without user action; the EDID name alternates between "Mi Monitor" and generic "Display"; `displayplacer` intermittently reports the screen missing entirely, then it returns. Pinning 2560x1440@60 with displayplacer plus `caffeinate -d` makes it stable. Same monitor is stable from a MacBook Air via USB-C dock. Request: investigate HDMI link training on M6 mini at QHD 120Hz, and distinguish "link retraining / no mode" from a healthy Online state in system reporting.

Attach `system_profiler SPDisplaysDataType` output from both the flapping and the pinned state, and `pmset -g assertions`.
