```powershell
# Variant: built-in oh-my-posh theme (no download), no z
oh-my-posh init pwsh | Invoke-Expression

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

Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -EditMode Windows

# Slow, non-essential stuff loads right after the first prompt appears instead of before it
$null = Register-EngineEvent -SourceIdentifier PowerShell.OnIdle -MaxTriggerCount 1 -Action {
    Import-OrInstallModule Terminal-Icons
    $choco = "$env:ChocolateyInstall\helpers\chocolateyProfile.psm1"
    if (Test-Path $choco) { Import-Module $choco -Global }
}

clear
```
