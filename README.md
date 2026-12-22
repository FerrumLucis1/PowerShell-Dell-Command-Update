# Silent Dell Command Update (PowerShell)

Runs Dell Command | Update silently across a Dell fleet — BIOS, driver, and firmware updates apply without touching every machine by hand or interrupting users with update prompts. Written for deployment through an RMM (Action1) and for clean, readable results in the deployment console.

## What it does

- **Skips tablets** — checks the chassis type first and exits cleanly on tablet form factors where Dell Command Update isn't wanted
- **Prevents sleep mid-update** — sets standby timeouts to never (AC and DC) before starting, so a machine can't suspend halfway through a BIOS/driver install
- **Finds `dcu-cli.exe`** in either `Program Files` or `Program Files (x86)`, exits with an error if Dell Command Update isn't installed
- **Applies updates silently** with reboot disabled: `/applyUpdates -silent -reboot=disable`, logging to `C:\DCU_LOGS\ApplyUpdates.log`
- **Translates exit codes** into plain language for the deployment console:

  | Code | Meaning |
  |---|---|
  | 0 | Completed successfully. No reboot pending. |
  | 1 | Completed successfully. Reboot required to finish. |
  | 2 | Completed successfully. Hard reboot required to finish. |
  | 5 | A previous update is still pending a reboot. Nothing was applied. |
  | 500 | Nothing to install. No updates available. |

- **Prompts the user when it matters** — if a previous update is stuck waiting on a reboot (code 5) and someone is signed in, it pops a message asking them to save work and restart
- **Reports success correctly to the RMM** — "nothing to install" (500) is mapped to exit 0 so up-to-date machines don't show as failures

## Usage

Requires Dell Command | Update installed on the target. Run elevated or deploy through your RMM:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Invoke-DellCommandUpdate.ps1
