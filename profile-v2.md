```powershell
# Theme: use a local copy of the GitHub theme (fetching it on every start costs ~400 ms).
# The copy is refreshed in the background once a day, so pushed theme changes show up the next day (or delete the file).
$ThemeUrl  = 'https://raw.githubusercontent.com/tobiashungwe/my-custom-posh-theme/main/Theme/tobiashungwe.omp.json'
$ThemeFile = "$env:LOCALAPPDATA\oh-my-posh\tobiashungwe.omp.json"
if (-not (Test-Path $ThemeFile)) {
    New-Item -ItemType Directory -Force (Split-Path $ThemeFile) | Out-Null
    # First run: give GitHub 2 s at most; offline/failed -> default theme this session, retried next start
    $ProgressPreference = 'SilentlyContinue'
    try { Invoke-WebRequest $ThemeUrl -OutFile $ThemeFile -UseBasicParsing -TimeoutSec 2 }
    catch { Remove-Item $ThemeFile -ErrorAction SilentlyContinue }
    $ProgressPreference = 'Continue'
}
if (Test-Path $ThemeFile) { oh-my-posh init pwsh --config $ThemeFile | Invoke-Expression }
else { oh-my-posh init pwsh | Invoke-Expression }

Enable-PoshTransientPrompt
Enable-PoshTooltips
$env:POSH_GIT_ENABLED = $true

# Import a module, installing it from PSGallery first if this machine doesn't have it yet
function Import-OrInstallModule($Name) {
    try { Import-Module -Name $Name -Global -ErrorAction Stop }
    catch {
        Install-Module -Name $Name -Repository PSGallery -Scope CurrentUser -AllowClobber -Force
        Import-Module -Name $Name -Global
    }
}

# z must load now: it records every directory you visit
Import-OrInstallModule z

Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -EditMode Windows

# Slow, non-essential stuff loads right after the first prompt appears instead of before it
$null = Register-EngineEvent -SourceIdentifier PowerShell.OnIdle -MaxTriggerCount 1 -Action {
    Import-OrInstallModule Terminal-Icons
    $choco = "$env:ChocolateyInstall\helpers\chocolateyProfile.psm1"
    if (Test-Path $choco) { Import-Module $choco -Global }
    # Daily theme refresh in a hidden separate process, so a slow/failed fetch never blocks this shell.
    # Downloads to a temp file and only swaps it in on success, so a failed fetch can't corrupt the theme.
    if ((Test-Path $ThemeFile) -and (Get-Item $ThemeFile).LastWriteTime -lt (Get-Date).AddDays(-1)) {
        Start-Process powershell -WindowStyle Hidden -ArgumentList '-NoProfile', '-Command',
            "`$ProgressPreference='SilentlyContinue'; try { Invoke-WebRequest '$ThemeUrl' -OutFile '$ThemeFile.tmp' -UseBasicParsing -TimeoutSec 10; Move-Item -Force '$ThemeFile.tmp' '$ThemeFile' } catch { Remove-Item '$ThemeFile.tmp' -ErrorAction SilentlyContinue }"
    }
}

clear

```
