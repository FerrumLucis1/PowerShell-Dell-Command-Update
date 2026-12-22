$chassis = (Get-CimInstance Win32_SystemEnclosure).ChassisTypes
if ($chassis | Where-Object { $_ -in 30, 31, 32 }) {
    Write-Output "SKIPPED: This device is a tablet (chassis type $($chassis -join ', ')). Dell Command Update did not run."
    exit 0
}

$logDir = "C:\DCU_LOGS"; $logFile = "$logDir\ApplyUpdates.log"
New-Item $logDir -ItemType Directory -Force | Out-Null
Remove-Item $logFile -Force -ErrorAction SilentlyContinue

powercfg /change standby-timeout-ac 0
powercfg /change standby-timeout-dc 0

$dcu = "C:\Program Files\Dell\CommandUpdate\dcu-cli.exe", "C:\Program Files (x86)\Dell\CommandUpdate\dcu-cli.exe" |
    Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $dcu) { Write-Error "Dell Command Update CLI not found."; exit 1 }

$p = Start-Process $dcu "/applyUpdates -silent -reboot=disable -outputLog=$logFile" -Wait -PassThru -NoNewWindow
Get-Content $logFile -ErrorAction SilentlyContinue

$results = @{
    0   = "Completed successfully. No reboot pending."
    1   = "Completed successfully. Reboot required to finish."
    2   = "Completed successfully. Hard reboot required to finish."
    5   = "A previous update is still pending a reboot. Nothing was applied."
    500 = "NOTHING TO INSTALL. No updates available."
}
"RESULT ($($p.ExitCode)): " + $(if ($results.ContainsKey($p.ExitCode)) { $results[$p.ExitCode] } else { "Check log for details." })

if ($p.ExitCode -eq 5) {
    quser 2>$null | Out-Null
    if ($?) { msg.exe * "This machine has pending updates that require a restart. Please save your work and reboot as soon as possible." }
}
exit $(if ($p.ExitCode -eq 500) { 0 } else { $p.ExitCode })
