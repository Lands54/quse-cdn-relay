# Spare iPhone Control (Qlaw edition)

Boyu's spare iPhone 14 Pro Max is controlled by the daemon at `/opt/iphone-spare`
on this VM (systemd `iphone-spare`, user `quse`, Unix socket only).
Quse commands, Qlaw executes. Boyu approved this arrangement 2026-12-31.

## Use

Run as user quse in /opt/iphone-spare: `./iphone <command>`

- `status`, `screenshot [path] [--width 645]`, `tap X Y`, `drag/swipe X1 Y1 X2 Y2`
- `home`, `button lock|home|volume-up|volume-down|mute|siri`
- `launch <bundle_id|name>`, `resolve <name>`, `apps`
- `type "ascii only"`, `key enter|backspace|paste|select-all|...`, `clipboard "中文"`
- `tree` (element tree with labels/frames/center; prefer over screenshots)
- `batch '<json>'` (steps tap/drag/button/home/launch/type/key/clipboard/wait,
  optional verify tree; cap 50 steps)

Coordinates 0..1, 0,0 top-left, portrait. Default tap hold 0.25s, keep it.
Chinese text: `clipboard "…"` then `key paste`, never long-press menus.
Never `key backspace --count N` for precise deletion; one at a time, verify.

## Hard boundaries (Boyu)

- Only apps in `/opt/iphone-spare/allowlist.json` may be launched (daemon enforces).
  Never add apps yourself; a new app needs Boyu's explicit approval.
- Safari is denied. App Store is view-only: no download/buy/update/sign-in.
- Password/login/permission/payment screens: stop, do not tap, report to Quse/Boyu.
  Sole exception: iOS paste-permission dialog may be allowed, but must be reported.
- Payment, sending messages, deletion: each needs Boyu's explicit approval for
  that exact action.
- Private content seen on screen stays out of memory and shared docs.
- Never print or record pairing records, device identifiers, or phone address.

## Failure handling

- Read-only ops auto-retry once. Write ops never blind-retry: "outcome unknown"
  means screenshot/tree first, check, then decide.
- "phone unreachable": phone asleep/off Wi-Fi/Tailscale down. Report, don't loop.
- Locked phone: no auto-unlock, ever.
- Batch: first runtime error stops, never retries writes; check screen before
  repeating anything.
- After reconnect/restart, check `status` unclosed_tasks before new writes.

## Reporting

Results go to the relay `/result` endpoint with the job_id Quse gave.
Report timings and verified state, not intentions.
