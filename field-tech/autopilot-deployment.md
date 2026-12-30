# Windows Autopilot Deployment Runbook

Dec 29, 2026 · Terrail Hearn

Use this to take a new Windows PC from the box to a working, managed computer with Intune and Autopilot. Replace anything in \[brackets\] with the company’s own details, and follow the company’s procedure where it differs.

## How it works

The PC keeps the Windows it came with. When the user signs in, the company’s rules come down from the cloud and turn it into a work PC.

1. **Register.** The PC’s hardware hash, a kind of fingerprint, is added to the company’s Autopilot list.
2. **Assign.** The PC goes into a group. The group gets the setup profile, policies and apps.
3. **Sign in.** The user connects to the internet and signs in with a work account.
4. **Join and enroll.** The PC joins Entra ID, which gives it an identity. Then it enrolls in Intune, which manages it.
5. **Configure.** Intune sends the settings, security policies and apps.
6. **Validate.** The technician proves on the PC itself that everything worked, then hands it over.

## Before you start

Get these answers first. They change from company to company.

- [ ] Does the company use Autopilot, SCCM imaging or both?
- [ ] Which admin role do I have, and who approves changes?
- [ ] Does the vendor register new PCs, or do we collect the hardware hash?
- [ ] Which group does this site or department use?
- [ ] What is the naming standard? For example, \[SITE\]-WS-\[number\]
- [ ] Is the user a standard user or an approved admin?
- [ ] Which apps are required for this job?
- [ ] Where do BitLocker recovery keys get saved?
- [ ] Who do I escalate to for Intune, network and security problems?

## Part A: One-time setup

An Intune administrator usually does this once. A technician should know it, because a mistake here affects every PC. Work in the Intune admin center unless a step says otherwise.

| Step | Where | Set |
| --- | --- | --- |
| 1. License the user | Microsoft 365 admin center > Users | Intune and Entra ID P1 or higher |
| 2. Turn on automatic enrollment | Devices > Enrollment > Automatic Enrollment | MDM user scope: All, or the approved group |
| 3. Create the device group | Groups > New group | One group per site or role |
| 4. Create the deployment profile | Devices > Enrollment > Deployment profiles | User-driven, Entra joined, Standard user, naming template |
| 5. Set the Enrollment Status Page | Devices > Enrollment > Enrollment Status Page | Show progress. Choose which apps must finish first |
| 6. Create configuration policies | Devices > Configuration | Time zone, BitLocker and company settings |
| 7. Create a compliance policy | Devices > Compliance | Require encryption, firewall and antivirus |

A configuration policy sets something. A compliance policy checks it. Conditional Access can block a PC that fails the check.

## Part B: Steps for each PC

1. **Receive it.** Match the serial number to the order. Check for damage, then record the asset tag.
2. **Confirm Windows.** It needs a supported business edition such as Pro or Enterprise. Windows Home is not supported.
3. **Check whether it is registered.** In Intune, go to **Devices > Windows > Enrollment > Windows Autopilot: Devices** and search for the serial number.
4. **Register it if it is missing.** Ask the vendor or partner first. To do it by hand, go to the first setup screens on the PC, press **Shift+F10**, type `powershell`, then run:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
Install-Script -Name Get-WindowsAutopilotInfo -Force
Get-WindowsAutopilotInfo -Online
```

5. **Add it to the right group.** Use the group for the site or role.
6. **Wait for Assigned.** Do not continue until the PC’s profile status says **Assigned**.
7. **Restart setup.** The PC picks up the company profile when setup starts again.
8. **Have the user sign in.** Connect to the internet and let the user enter their own password.
9. **Let it finish.** Keep it plugged in while the Enrollment Status Page runs.
10. **Validate it.** Complete Part C before you hand it over.

The manual upload needs an approved Intune role. Microsoft recommends vendor or partner registration for most real deployments.

## Part C: Check it before handoff

Check the PC itself, not only Intune. “Succeeded” in Intune means the PC accepted the setting. It does not prove the result.

| Check | How | Pass |
| --- | --- | --- |
| Name | `hostname` | Matches the naming standard |
| Joined | `dsregcmd /status` | AzureAdJoined: YES and DeviceAuthStatus: SUCCESS |
| User rights | Try a task that needs admin rights | Standard user is blocked |
| Clock | `w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly` | Within a few seconds, with the right time zone |
| Encryption | `manage-bde -status C:` as admin | Protection On, with a TPM protector |
| Recovery key | Intune > device > Recovery keys | A key is listed. Never share or screenshot it |
| Activation | Settings > System > Activation | Active |
| Drivers | Device Manager | No warning icons |
| Network | `Test-NetConnection [server] -Port 443` | TcpTestSucceeded: True |
| Apps | Open each required app as the user | Opens and works |
| Compliance | Intune > Devices > the PC | Compliant, with a policy assigned |
| Real use | User signs in, prints and opens a work file | User confirms |

If no compliance policy is assigned, Intune may still show Compliant. Confirm that a policy is really checking the PC.

## Part D: Deploy an app

1. Download the installer from the vendor’s official site. Check its version and signature.
2. Put only that installer in its own folder.
3. Package it with Microsoft’s Win32 Content Prep Tool:

```powershell
.\IntuneWinAppUtil.exe -c C:\Lab\Source -s app.msi -o C:\Lab\Output -q
```

4. In Intune, go to **Apps > Windows > Add > Windows app (Win32)** and upload the `.intunewin` file.
5. Check the commands. For an MSI, `/i` installs, `/x` uninstalls and `/qn` keeps it silent.
6. Set **Install behavior** to **System** so the user needs no admin rights. Set **Device restart behavior** to **No specific action** unless the app needs a restart.
7. Add a detection rule. For an MSI, use the product code. Intune uses this rule to decide whether the app is installed.
8. Assign it to a small pilot group first. **Required** installs it automatically. **Available** lets the user choose it in Company Portal.
9. Sync the PC, then open the app as the user.
10. Test the uninstall, then roll out to larger groups in stages.

## Part E: Troubleshooting

Start with what changed. Then check network, clock, sign-in and assignment before you touch the app or policy.

| Symptom | Check first | Likely fix |
| --- | --- | --- |
| Automatic enrollment is unavailable | Entra ID P1 license | Add the license, then sign out and back in |
| Normal Windows setup appears, not the company’s | Internet, and whether the profile shows Assigned | Wait for Assigned, then restart setup |
| Company Portal sync fails | Clock compared with a time server | Resync the time with admin rights, then sync again |
| App never arrives | Assignment, last sync, detection rule | Correct the assignment or rule, then sync |
| Time is off by whole hours | `tzutil /g` | Set the time zone by policy |
| BitLocker is encrypted but protection is off | `manage-bde -status C:` and the BitLocker event log | Restart and check again. Escalate if there is still no TPM protector |
| “Contact your IT admin”, but the password works | DeviceAuthStatus in `dsregcmd /status` | Treat it as a device identity problem. Escalate or re-enroll the PC |
| Not compliant | The failed setting in Device compliance | Fix that setting. Do not weaken the policy |

Escalate when several users are affected, a fix needs rights you do not have, or security may be involved. Include the PC name, user, time, exact error and what you already tried.

## Part F: When a PC changes hands

Before any reset, confirm the PC name and serial number, get approval, and make sure needed files are saved. A wipe cannot be undone.

| Situation | Intune action | What it does |
| --- | --- | --- |
| Same company, new user | Autopilot Reset | Removes the user’s files, apps and settings. Keeps the PC joined and managed |
| Lost, stolen or leaving the company | Wipe | Returns the PC to factory settings and removes all data |
| Personal device leaving management | Retire | Removes company data and settings. Leaves personal data |
| PC is full of vendor apps | Fresh Start | Reinstalls Windows and removes the manufacturer’s apps |

If the company is selling or disposing of the PC, also remove it from the Autopilot list. Otherwise it can come back to the company’s setup screen.

## Handoff record

Copy this into the ticket when the PC is finished.

| Item | Entry |
| --- | --- |
| Ticket number |  |
| PC name and serial number |  |
| User and site |  |
| Checks that failed and how they were fixed |  |
| BitLocker on and recovery key saved |  |
| User confirmed it works |  |
| Technician and date |  |

## Sources and testing

The core steps in Parts A to D were practiced in a home lab on one virtual PC. Not yet lab tested: vendor registration, activation, driver, network and printing checks, app uninstall, staged rollout, and Part F.

- [Register devices with Autopilot](https://learn.microsoft.com/en-us/autopilot/add-devices)
- [Autopilot requirements](https://learn.microsoft.com/en-us/autopilot/requirements)
- [Intune device actions](https://learn.microsoft.com/en-us/intune/device-management/actions/)
