# UNDO 2.0.0: Briefing on changes from 1.0.0

- **Document:** Briefing on the changes in UNDO 2.0.0
- **Status:** Draft
- **Authority:** UNDO 2.0.0 specification

The numeric figures are acceptance targets, unless a sentence in the specification gives a different status. No 2.0.0 component is built or measured yet.

## The command

Version 1.0.0 is one Python file. It needs an interpreter and can show reports. In 2.0.0, `undo` is one static executable for each platform. It makes one system call: process exit. It writes no output and accepts no arguments.

## The companion components

- `undo-env` checks, creates, runs and releases the qualified launch environment. This environment is a disposable virtual machine.
- `undo-observe` is the independent observer. It compares a run with a control and issues a verdict.
- `undo-install` records each installed file in a receipt. It uses the receipt to reverse the installation.
- `undo-shell` is the shell integration. Its function returns the exit status that preceded the call.
- `undo-report` shows the version, help, scope and plan.

## Exit status

A direct launch returns `3`. If you supply an argument, it returns `2`. A qualified launch uses `undo-env run`, which can return these statuses:

- `0`: The observer found the run within budget for the named profile and manifest.
- `1`: An operational error occurred.
- `2`: The arguments are incorrect.
- `4`: A minimum of one difference was more than the budget.
- `5`: The host or profile did not qualify, and the command did not start.
- `6`: The measurement is not complete, or the audit export has no acknowledgement.

## Limitation register

| Disposition | Entries |
|---|---:|
| Closed | 4 |
| Moved | 5 |
| Reduced | 4 |
| Carried forward | 2 |
| New | 4 |
| Total | 19 |

Two entries are carried forward:

- **L-06, audit records:** These records belong to the authorities that collect them, and no component is permitted to change them.
- **L-08, human memory:** No technical inverse exists.

## Documentation

FAQ entry 16 of 1.0.0 is withdrawn. Its number is retired.

## Migration procedure

1. Suspend each scheduler entry, script and unit that starts 1.0.0.
2. Run `undo-install fetch`. Verify the signature.
3. Run `undo-install apply`. Do not install over the 1.0.0 file.
4. Run `undo-install verify`.
5. Run `/opt/undo/bin/undo`. Make sure that the status is `3`.
6. Change each launch line to `/opt/undo/bin/undo`. Remove the interpreter and all flags.
7. Use `undo-report` for the version, help, scope and plan.
8. Set each job to accept `3`. Disable automatic retry.
9. Remove Python imports of 1.0.0 functions.
10. Resume one entry. Make sure that one run is complete. Resume the other entries.
11. Keep the 1.0.0 file until you do not need it. Verify its digest. Remove it manually.
12. Replace local copies of the 1.0.0 documentation. Remove references to FAQ entry 16.

An invalid call shows no message. A keyboard interrupt stops the command by signal.

## Platforms

Version 2.0.0 supports Linux on x86-64 and AArch64. On other platforms, stay on 1.0.0 until 2.1.0. The plan for 2.1.0 has these items:

- A feasibility study and budgets for macOS and Windows
- Native commands for each approved platform
- SSO for distribution administration only
- Energy and storage-device counters in the manifest
