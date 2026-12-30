# Case study: Intune sync failed because the clock was slow

**Environment:** Home lab, one Windows 11 virtual PC managed by Intune. December 29, 2026.

## Summary

I noticed that the clock was slow and measured it, but I deployed an app before fixing it. The Company Portal sync then failed. I already knew about the clock, so I corrected it first, and the next sync worked.

## Timeline

Times are actual Central time. Until the fix, the PC's own clock showed about an hour earlier.

| Time | What happened |
| --- | --- |
| About 9:23 PM | Noticed the clock was about an hour slow |
| 9:34 PM | Measured it with `w32tm` |
| 9:51 PM | Uploaded and assigned 7-Zip with the clock still wrong |
| 9:59 PM | Company Portal sync failed, so I corrected the clock |
| 10:03 PM | Sync worked |
| 10:04 PM | 7-Zip was installed |

## What I checked before the sync failed

| Check | Result |
| --- | --- |
| Time zone (`tzutil /g`) | Central Standard Time, which was correct |
| Clock against a time server | 3,578 seconds slow, or 59 minutes 38 seconds |
| Time server reachable | Yes, so basic internet access worked |
| Can the user fix it? | No. The user is a standard user and got an admin prompt |

```powershell
tzutil /g
w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly
```

![Correct time zone, with the clock about 3,578 seconds behind the time server](clock-offset.png)

## Why it wasn't the time zone

The zone was already correct. A time zone mistake is also normally off by a whole or half hour. This was 59 minutes 38 seconds. The taskbar shows only hours and minutes, so in the screenshots it looks like a full hour.

## Fix

After the sync failed, I corrected the known clock problem before checking the app or its assignment.

1. Opened **Settings > Time & language > Date & time**.
2. Selected **Sync now** and approved it with admin credentials.
3. Confirmed that the clock was correct.
4. Ran the Company Portal sync again.

## Result

| Time on the PC | Sync |
| --- | --- |
| 8:59:34 PM, about 9:59 PM actual | Failed |
| 10:03:17 PM, clock corrected | Successful |

7-Zip was installed when I checked about a minute later. I didn't see any failed sync before the 9:59 PM one. Correcting the clock was the main change between the two syncs, so it is the likely cause.

## What I don't know for sure

The virtual PC had been paused and restored from a snapshot that evening. That probably caused the lost time, but I didn't prove it.

## How I'd prevent it

- Fix a known clock problem before deploying apps.
- Use the clock check in the [PC handoff checklist](../templates/pc-handoff-checklist.md).
- Check the clock after restoring or resuming a virtual machine.
- On a company network, confirm that PCs sync from the approved time source.
