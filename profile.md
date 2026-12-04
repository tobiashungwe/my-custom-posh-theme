```powershell
# Theme: use a local copy of the GitHub theme (fetching it on every start costs ~400 ms).
# The copy is refreshed in the background once a day, so pushed theme changes show up the next day (or delete the file).
$ThemeUrl  = 'https://raw.githubusercontent.com/tobiashungwe/my-custom-posh-theme/main/Theme/tobiashungwe.omp.json'
$ThemeFile = "$env:LOCALAPPDATA\oh-my-posh\tobiashungwe.omp.json"
if (-not (Test-Path $ThemeFile)) {
    New-Item -ItemType Directory -Force (Split-Path $ThemeFile) | Out-Null
    Invoke-WebRequest $ThemeUrl -OutFile $ThemeFile -UseBasicParsing
}
oh-my-posh init pwsh --config $ThemeFile | Invoke-Expression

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
    if ((Get-Item $ThemeFile).LastWriteTime -lt (Get-Date).AddDays(-1)) {
        try { Invoke-WebRequest $ThemeUrl -OutFile $ThemeFile -UseBasicParsing -TimeoutSec 5 } catch {}
    }
}

clear
```
