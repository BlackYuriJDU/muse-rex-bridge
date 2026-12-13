# Demo: muse-rex-bridge alongside a Rex client (RexPocket-style)

Does the bridge fight with a Rex client viewing the same session? This
is a live run answering that: a second client attached to the session
while the bridge captured, watched, and — only with approval — typed.

Run 2026-12-13 on Windows, Rex Server 1.0.1, muse-rex-bridge 0.7.0,
session `chris-pc` (PowerShell), Rex built-in Tailscale HTTPS in
owner-only mode (`rex.<tailnet>.ts.net`).

## Real vs simulated — read this first

**Real:** the Rex server, the session, the bridge
(`doctor`/`sessions`/`capture`/`watch`/`send`), the Tailscale HTTPS
endpoint, and a protocol client speaking the same protocol
[RexPocket](https://github.com/leizhiyuan/rexpocket) (an unofficial
Android Rex client) speaks: WSS `/api/control`, subprotocol
`rex.control.v1`, `api_revision=17`, `session.list`,
`session.attach`, event stream, `session.detach`.

**Simulated:** the phone UI. No Android device or emulator ran. The
protocol client attached and received session events but did not take
pane ownership (`own_block`), resize the pane, or render the
`/api/data` terminal stream. Pane text below is the bridge's real
`capture` of the same pane a phone client would display. Android
rendering and pane-resize behavior remain untested.

![RexPocket coexistence demo replay](demo-rexpocket.gif)

*Animated replay of the real transcript below; phone UI simulated, no device involved.*

## Setup

- Rex server with built-in Tailscale on, owner-only admission
  (default). On Windows this is the safe RexPocket path: its SSH
  mode runs a Unix remote command, so it does not work against a
  Windows OpenSSH host. Never use a plaintext
  `--allow-anonymous` listener as a fallback.
- RexPocket itself is unofficial and, at audit time, had no LICENSE
  file upstream. Treat it as a sideloaded app with full terminal
  access once connected: verify the release hash, keep the phone
  locked, and prefer tailnet-only access with no SSH password stored
  on the phone.

## Transcript (trimmed)

Baseline, client attached:

```text
$ muse-rex doctor
  version    : 1.0.1
  status     : OK — Rex server reachable
$ muse-rex sessions
1 Rex session(s):
  chris-pc                 session:01a26bb8-7422-79...

16:14:01 HANDSHAKE HTTP/1.1 101 Switching Protocols
16:14:01 WELCOME api_revision=17
16:14:01 SESSION_LIST count=1
16:14:01 ATTACH ok
45 session events streamed during the demo
```

A fake agent runs in the pane: it builds, then waits on a prompt.

```powershell
Write-Host "agent: building demo..."
Start-Sleep 3
$a = Read-Host "agent: deploy demo? [y/n]"
Write-Host "agent: answer=$a - demo complete"
```

The bridge notices the wait — no babysitting, no screen scraping by
the human:

```text
$ muse-rex watch chris-pc --interval 1 --idle-polls 3 --timeout 30
state=waiting target=chris-pc polls=4 elapsed=3.773s
  last line: agent: deploy demo? [y/n]:
exit=2

$ muse-rex capture chris-pc
agent: building demo...
agent: deploy demo? [y/n]:
```

Approved answer goes through the guard, then the bridge confirms
completion:

```text
$ muse-rex send chris-pc --yes y
sent to session 'chris-pc'

$ muse-rex watch chris-pc --interval 1 --idle-polls 3 --timeout 30
state=done target=chris-pc polls=4 elapsed=3.775s
  last line: PS C:\Users\kathe>
exit=0

$ muse-rex capture chris-pc
agent: building demo...
agent: deploy demo? [y/n]: y
agent: answer=y - demo complete
PS C:\Users\kathe>
```

Client detached cleanly; session left at a clean prompt. No
pane-size or ownership disruption observed.

## Results

| State | `watch` output | Exit code |
| --- | --- | --- |
| Agent waiting on `[y/n]` | `state=waiting … elapsed=3.773s` | 2 |
| Agent finished, prompt back | `state=done … elapsed=3.775s` | 0 |

## Limitations

- Android UI rendering, background alerts, and pane ownership/resize
  (`own_block`) from a real RexPocket device are untested.
- RexPocket is unofficial, sideloaded, and debug-signed; a security
  audit found it safe enough to install with conditions, not risk-free.
- The bridge's `done` is inference from a quiet screen; a silent
  compile also looks done.

## Reproduce outline

1. Enable Rex built-in Tailscale (owner-only) and note the
   `rex.<tailnet>.ts.net` address from `rex server status`.
2. Attach a Rex client to your session (RexPocket on Android, or any
   client speaking `rex.control.v1`).
3. From the bridge: `doctor`, `sessions`, `capture <session>`.
4. Start something in the pane that waits on a prompt, then
   `muse-rex watch <session> --interval 1` and check for
   `state=waiting`, exit 2.
5. Approve the answer, `muse-rex send <session> --yes <answer>`,
   then `watch` again for `state=done`, exit 0.
