# Notifications are off

All notifications were turned off on December 7, 2026. The ThinkPad hardware
monitor still runs and logs prices, but nothing restarts it if it hangs.

| Notification | How it was turned off |
|---|---|
| Daily Steam email | Repository variable `ENABLE_STEAM=false`; the Steam check is skipped too |
| Hardware pushes and daily email | `"mode": "paused"` in `C:\ProgramData\DealAlerter\ui\watches.json` |
| Monitor outage pushes | Scheduled task `DealAlerter-Watchdog` disabled |

Rerunning the ThinkPad installer or updater may turn the watchdog back on.

## Turn them back on

Outage pushes and automatic restarts, in an admin PowerShell on the ThinkPad:

```powershell
Enable-ScheduledTask -TaskName DealAlerter-Watchdog
```

Hardware pushes and daily email, in PowerShell on the ThinkPad:

```powershell
$p='C:\ProgramData\DealAlerter\ui\watches.json'; [IO.File]::WriteAllText($p, [IO.File]::ReadAllText($p).Replace('"mode": "paused"', '"mode": "all"'))
```

Daily Steam email, from any computer signed in to `gh`:

```bash
gh variable set ENABLE_STEAM --body true -R jcscocca/deal-alerter
```

Delete this file and its link in the README once everything is back on.
