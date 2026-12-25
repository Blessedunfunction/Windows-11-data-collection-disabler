<p align="center">
  • <a href="#requirements">Requirements</a> • <a href="#features">Features</a> • <a href="#installation--update">Installation</a> • <a href="#uninstall">Uninstall</a>
</p>

# Requirements

* Windows 11
* PowerShell 5.1 or later

# Features

- **Telemetry service disabling** — stops DiagTrack and related services
- **Diagnostic level enforcement** — forces minimum telemetry policy
- **Scheduled task disabling** — blocks Compatibility Appraiser and CEIP triggers
- **Advertising ID removal** — disables per-user ad identifier
- **Activity history blocking** — stops timeline upload and storage
- **Location lockout** — policy-level and consent-store denial
- **Search telemetry blocking** — disables Bing and Cortana data flows
- **Edge telemetry reduction** — lowers browser diagnostic reporting
- **Input personalization blocking** — stops ink/text/contact harvesting
- **Recall/AI analysis blocking** — disables Windows AI data analysis
- **Hosts DNS blocking** — null-routes telemetry domains
- **Firewall egress blocking** — drops telemetry executables outbound
- **Compliance verification** — pass/fail audit of every control

# Installation / Update

<details open>
<summary>PowerShell Installation</summary>

Copy the script → Run WindowsPowershell as a administrator → paste the script

<!-- ============================================================ -->
<!-- PASTE YOUR INSTALL POWERSHELL SCRIPT BELOW.                  -->
<!-- KEEP THE ```powershell AND CLOSING ``` LINES INTACT.         -->
<!-- DO NOT DELETE THEM OR THE SPOILER WILL BREAK.                -->
<!-- ============================================================ -->
```powershell
[# ============================================================
# Windows 11 Data Collection Disabler — Interactive Menu Edition
# Defense-in-Depth Telemetry Reduction Tool
# ============================================================

[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

if (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
    Clear-Host
    Write-Host "╔════════════════════════════════════════════════╗" -ForegroundColor Red
    Write-Host "║  ERROR: Run this script as Administrator!      ║" -ForegroundColor Red
    Write-Host "╚════════════════════════════════════════════════╝" -ForegroundColor Red
    Read-Host "Press Enter to exit"
    exit 1
}

# ============================================================
# ANIMATION HELPERS
# ============================================================

function Write-Typewriter {
    param([string]$Text, [int]$Delay = 12, [string]$Color = "White")
    foreach ($char in $Text.ToCharArray()) {
        Write-Host -NoNewline $char -ForegroundColor $Color
        Start-Sleep -Milliseconds $Delay
    }
    Write-Host ""
}

function Show-Spinner {
    param([string]$Message, [int]$Seconds = 1, [string]$Color = "Cyan")
    $spin = @('|','/','-','\')
    $end = (Get-Date).AddSeconds($Seconds)
    $i = 0
    while ((Get-Date) -lt $end) {
        Write-Host -NoNewline "`r  $($spin[$i % 4]) $Message  " -ForegroundColor $Color
        Start-Sleep -Milliseconds 100
        $i++
    }
    Write-Host -NoNewline "`r$(' ' * ($Message.Length + 12))`r"
}

function Show-ProgressBar {
    param([string]$Activity, [string]$Status, [int]$DelayMs = 12)
    for ($i = 0; $i -le 100; $i += 5) {
        Write-Progress -Activity $Activity -Status "$Status $i%" -PercentComplete $i
        Start-Sleep -Milliseconds $DelayMs
    }
    Write-Progress -Activity $Activity -Completed
}

$script:FirstBannerShown = $false

function Show-Banner {
    param([switch]$Force)
    Clear-Host

    if ($script:FirstBannerShown -and -not $Force) {
        Write-Host "  ╔══════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
        Write-Host "  ║   W11DCD — Data Collection Disabler              ║" -ForegroundColor DarkCyan
        Write-Host "  ╚══════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
        Write-Host ""
        return
    }

    $colors = @('Magenta','Blue','Cyan','Green','Yellow','Red')

    $art = @(
        "██╗    ██╗  ██╗  ██╗ ██████╗   ██████╗ ██████╗ ",
        "██║    ██║ ███║ ███║ ██╔══██╗ ██╔════╝ ██╔══██╗",
        "██║ █╗ ██║ ╚██║ ╚██║ ██║  ██║ ██║      ██║  ██║",
        "██║███╗██║  ██║  ██║ ██║  ██║ ██║      ██║  ██║",
        "╚███╔███╔╝  ██║  ██║ ██████╔╝ ╚██████╗ ██████╔╝",
        " ╚══╝╚══╝   ╚═╝  ╚═╝ ╚═════╝   ╚═════╝ ╚═════╝ "
    )

    $innerWidth = 50
    $banner = @("")
    $banner += "  ╔" + ("═" * $innerWidth) + "╗"
    $banner += "  ║" + (" " * $innerWidth) + "║"
    foreach ($row in $art) {
        $banner += "  ║ " + $row.PadRight($innerWidth - 2) + " ║"
    }
    $banner += "  ║" + (" " * $innerWidth) + "║"
    $banner += "  ╚" + ("═" * $innerWidth) + "╝"
    $banner += ""

    $i = 0
    foreach ($line in $banner) {
        Write-Host $line -ForegroundColor $colors[$i % $colors.Length]
        $i++
        Start-Sleep -Milliseconds 35
    }

    Write-Typewriter "  Initializing systems..." 22 "DarkGray"
    Start-Sleep -Milliseconds 200
    Write-Host ""
    $script:FirstBannerShown = $true
}

# ============================================================
# LAYER FUNCTIONS
# ============================================================

function Invoke-Layer1 {
    Show-Banner
    Show-Spinner "Scanning telemetry services..." 1
    Write-Host "[Layer 1] Disabling telemetry-related services..." -ForegroundColor Cyan
    Write-Host ""

    $services = @(
        "DiagTrack","dmwappushservice","WerSvc",
        "diagnosticshub.standardcollector.service",
        "Wecsvc","wercplsupport","uhssvc","diagsvc"
    )
    foreach ($svc in $services) {
        if (Get-Service -Name $svc -ErrorAction SilentlyContinue) {
            try {
                Stop-Service -Name $svc -Force -ErrorAction SilentlyContinue
                Set-Service -Name $svc -StartupType Disabled -ErrorAction Stop
                Write-Host "  [OK] Disabled service: $svc" -ForegroundColor Green
            } catch {
                Write-Host "  [!!] Could not disable $svc : $($_.Exception.Message)" -ForegroundColor Yellow
            }
        } else {
            Write-Host "  [--] Not present: $svc" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 80
    }
    Show-ProgressBar "Layer 1" "Services disabled"
}

function Invoke-Layer2 {
    Show-Banner
    Show-Spinner "Applying diagnostic policy..." 1
    Write-Host "[Layer 2] Setting diagnostic data policy..." -ForegroundColor Cyan
    Write-Host ""

    $dcPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection"
    if (-not (Test-Path $dcPath)) { New-Item -Path $dcPath -Force | Out-Null }
    Set-ItemProperty -Path $dcPath -Name "AllowTelemetry" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $dcPath -Name "DoNotShowFeedbackNotifications" -Value 1 -Type DWord -Force

    Write-Host "  [OK] AllowTelemetry = 0" -ForegroundColor Green
    Write-Host "  [OK] Feedback notifications disabled" -ForegroundColor Green
    Show-ProgressBar "Layer 2" "Diagnostic policy applied"
}

function Invoke-Layer3 {
    Show-Banner
    Show-Spinner "Enumerating scheduled tasks..." 1
    Write-Host "[Layer 3] Disabling telemetry scheduled tasks..." -ForegroundColor Cyan
    Write-Host ""

    $tasksToDisable = @(
        "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
        "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
        "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
        "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
        "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
        "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
    )

    $ceipPath = '\Microsoft\Windows\Customer Experience Improvement Program\'
    $ceipTasks = Get-ScheduledTask -TaskPath $ceipPath -ErrorAction SilentlyContinue
    if ($ceipTasks) {
        $ceipTasks | ForEach-Object {
            $tasksToDisable += (Join-Path $_.TaskPath $_.TaskName)
        }
    }
    $tasksToDisable = $tasksToDisable | Select-Object -Unique

    foreach ($task in $tasksToDisable) {
        $parts = $task -split '(?<=\\)(?=[^\\]+$)'
        if ($parts.Count -eq 2) {
            $tPath = $parts[0]; $tName = $parts[1]
            try {
                $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction Stop
                $t | Disable-ScheduledTask -ErrorAction Stop | Out-Null
                Write-Host "  [OK] Disabled task: $tName" -ForegroundColor Green
            } catch {
                Write-Host "  [--] Not found or inaccessible: $task" -ForegroundColor DarkGray
            }
        }
        Start-Sleep -Milliseconds 60
    }
    Show-ProgressBar "Layer 3" "Scheduled tasks disabled"
}

function Invoke-Layer4 {
    Show-Banner
    Show-Spinner "Writing privacy registry values..." 1
    Write-Host "[Layer 4] Applying privacy registry policies..." -ForegroundColor Cyan
    Write-Host ""

    function Set-RegValue {
        param($Path, $Name, $Value, $Type = "DWord")
        if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
        Set-ItemProperty -Path $Path -Name $Name -Value $Value -Type $Type -Force
    }

    $regs = @(
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection"; V=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection"; V=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs"; V=0 },
        @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled"; V=0 },
        @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions"; V=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation"; V=1 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location"; N="Value"; V="Deny"; T="String" },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis"; V=1 }
    )

    $count = 0
    foreach ($r in $regs) {
        $t = if ($r.T) { $r.T } else { "DWord" }
        try {
            Set-RegValue -Path $r.P -Name $r.N -Value $r.V -Type $t
            Write-Host "  [OK] $($r.N) = $($r.V)" -ForegroundColor Green
            $count++
        } catch {
            Write-Host "  [!!] Failed: $($r.N)" -ForegroundColor Yellow
        }
        Start-Sleep -Milliseconds 50
    }
    Write-Host ""
    Write-Host "  Applied $count of $($regs.Count) registry values." -ForegroundColor Gray
    Show-ProgressBar "Layer 4" "Registry policies applied"
}

function Invoke-Layer5 {
    Show-Banner
    Show-Spinner "Configuring network blocks..." 1
    Write-Host "[Layer 5] Adding network-level telemetry blocks..." -ForegroundColor Cyan
    Write-Host ""

    $hostsFile = "$env:SystemRoot\System32\drivers\etc\hosts"
    $telemetryDomains = @(
        "vortex.data.microsoft.com",
        "settings-win.data.microsoft.com",
        "watson.telemetry.microsoft.com",
        "telemetry.microsoft.com",
        "df.telemetry.microsoft.com",
        "diagnostics.support.microsoft.com",
        "feedback.windows.com"
    )
    $hostsContent = Get-Content $hostsFile -ErrorAction SilentlyContinue
    foreach ($domain in $telemetryDomains) {
        $entry = "0.0.0.0 $domain"
        if ($hostsContent -notcontains $entry) {
            Add-Content -Path $hostsFile -Value "`n# Telemetry block: $domain`n$entry" -ErrorAction SilentlyContinue
            Write-Host "  [OK] Hosts block: $domain" -ForegroundColor Green
        } else {
            Write-Host "  [--] Already blocked: $domain" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 70
    }

    $firewallRules = @(
        @{ Name = "Block-DiagTrack-Outbound"; Program = "$env:SystemRoot\System32\diagtrack.dll" },
        @{ Name = "Block-CompatTelRunner-Outbound"; Program = "$env:SystemRoot\System32\CompatTelRunner.exe" },
        @{ Name = "Block-WerFault-Outbound"; Program = "$env:SystemRoot\System32\WerFault.exe" }
    )
    foreach ($rule in $firewallRules) {
        if (Get-NetFirewallRule -DisplayName $rule.Name -ErrorAction SilentlyContinue) {
            Write-Host "  [--] Rule exists: $($rule.Name)" -ForegroundColor DarkGray
        } else {
            try {
                New-NetFirewallRule -DisplayName $rule.Name -Direction Outbound -Program $rule.Program -Action Block -Profile Any -ErrorAction Stop | Out-Null
                Write-Host "  [OK] Firewall block: $($rule.Name)" -ForegroundColor Green
            } catch {
                Write-Host "  [!!] Could not create rule $($rule.Name): $($_.Exception.Message)" -ForegroundColor Yellow
            }
        }
        Start-Sleep -Milliseconds 80
    }
    Show-ProgressBar "Layer 5" "Network blocks applied"
}

# ============================================================
# QUICK STATUS VIEWER (summary)
# ============================================================

function Show-Status {
    Show-Banner
    Write-Typewriter "  === Current Status ===" 10 "Cyan"
    Write-Host ""

    Write-Host "  [Services]" -ForegroundColor Yellow
    $svcList = @("DiagTrack","dmwappushservice","WerSvc","diagnosticshub.standardcollector.service","Wecsvc","wercplsupport","uhssvc","diagsvc")
    foreach ($s in $svcList) {
        $svc = Get-Service -Name $s -ErrorAction SilentlyContinue
        if ($svc) {
            $state = $svc.StartType
            $color = if ($state -eq "Disabled") { "Green" } else { "Red" }
            Write-Host "    $s : $state" -ForegroundColor $color
        }
        Start-Sleep -Milliseconds 40
    }

    Write-Host ""
    Write-Host "  [Diagnostic Policy]" -ForegroundColor Yellow
    try {
        $val = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -ErrorAction Stop).AllowTelemetry
        $color = if ($val -eq 0) { "Green" } else { "Red" }
        Write-Host "    AllowTelemetry = $val" -ForegroundColor $color
    } catch {
        Write-Host "    AllowTelemetry : NOT SET" -ForegroundColor Red
    }

    Write-Host ""
    Write-Host "  [Hosts File Blocks]" -ForegroundColor Yellow
    $hosts = Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" -ErrorAction SilentlyContinue
    $blocked = ($hosts | Select-String "telemetry.microsoft.com|vortex.data|watson.telemetry|settings-win").Count
    $color = if ($blocked -gt 0) { "Green" } else { "Red" }
    Write-Host "    Telemetry domain entries: $blocked" -ForegroundColor $color

    Write-Host ""
    Write-Host "  [Firewall Rules]" -ForegroundColor Yellow
    foreach ($r in @("Block-DiagTrack-Outbound","Block-CompatTelRunner-Outbound","Block-WerFault-Outbound")) {
        if (Get-NetFirewallRule -DisplayName $r -ErrorAction SilentlyContinue) {
            Write-Host "    [OK] $r" -ForegroundColor Green
        } else {
            Write-Host "    [--] $r (missing)" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 50
    }

    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# FULL COMPLIANCE VERIFICATION
# ============================================================

function Test-Compliance {
    Show-Banner
    Write-Host ""
    Write-Typewriter "  === COMPLIANCE VERIFICATION ===" 15 "Cyan"
    Write-Host ""

    $total = 0
    $passed = 0

    # --- Layer 1 ---
    Write-Host "  [Layer 1] Telemetry Services" -ForegroundColor Yellow
    $svcList = @("DiagTrack","dmwappushservice","WerSvc","diagnosticshub.standardcollector.service","Wecsvc","wercplsupport","uhssvc","diagsvc")
    foreach ($s in $svcList) {
        $svc = Get-Service -Name $s -ErrorAction SilentlyContinue
        if ($svc) {
            $total++
            if ($svc.StartType -eq "Disabled") {
                $passed++
                Write-Host "    [PASS] $s : Disabled" -ForegroundColor Green
            } else {
                Write-Host "    [FAIL] $s : $($svc.StartType) (expected Disabled)" -ForegroundColor Red
            }
        } else {
            Write-Host "    [SKIP] $s : not installed" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 40
    }

    # --- Layer 2 ---
    Write-Host ""
    Write-Host "  [Layer 2] Diagnostic Policy" -ForegroundColor Yellow
    $total++
    try {
        $val = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -ErrorAction Stop).AllowTelemetry
        if ($val -eq 0) { $passed++; Write-Host "    [PASS] AllowTelemetry = 0" -ForegroundColor Green }
        else { Write-Host "    [FAIL] AllowTelemetry = $val (expected 0)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] AllowTelemetry : NOT SET" -ForegroundColor Red }

    $total++
    try {
        $fb = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "DoNotShowFeedbackNotifications" -ErrorAction Stop).DoNotShowFeedbackNotifications
        if ($fb -eq 1) { $passed++; Write-Host "    [PASS] DoNotShowFeedbackNotifications = 1" -ForegroundColor Green }
        else { Write-Host "    [FAIL] DoNotShowFeedbackNotifications = $fb (expected 1)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] DoNotShowFeedbackNotifications : NOT SET" -ForegroundColor Red }

    # --- Layer 3 ---
    Write-Host ""
    Write-Host "  [Layer 3] Scheduled Tasks" -ForegroundColor Yellow
    $tasks = @(
        "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
        "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
        "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
        "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
        "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
        "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
    )
    foreach ($task in $tasks) {
        $parts = $task -split '(?<=\\)(?=[^\\]+$)'
        $tPath = $parts[0]; $tName = $parts[1]
        $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction SilentlyContinue
        if ($t) {
            $total++
            if ($t.State -eq "Disabled") { $passed++; Write-Host "    [PASS] $tName : Disabled" -ForegroundColor Green }
            else { Write-Host "    [FAIL] $tName : $($t.State)" -ForegroundColor Red }
        } else {
            Write-Host "    [SKIP] $tName : not found" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 40
    }

    # --- Layer 4 ---
    Write-Host ""
    Write-Host "  [Layer 4] Privacy Registry Values" -ForegroundColor Yellow
    $checks = @(
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection"; E=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection"; E=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs"; E=0 },
        @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled"; E=0 },
        @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions"; E=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation"; E=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis"; E=1 }
    )
    foreach ($c in $checks) {
        $total++
        try {
            $v = (Get-ItemProperty $c.P -Name $c.N -ErrorAction Stop).$($c.N)
            if ($v -eq $c.E) { $passed++; Write-Host "    [PASS] $($c.N) = $v" -ForegroundColor Green }
            else { Write-Host "    [FAIL] $($c.N) = $v (expected $($c.E))" -ForegroundColor Red }
        } catch { Write-Host "    [FAIL] $($c.N) : NOT SET" -ForegroundColor Red }
        Start-Sleep -Milliseconds 25
    }

    # Location consent store (string)
    $total++
    try {
        $loc = (Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location" -Name "Value" -ErrorAction Stop).Value
        if ($loc -eq "Deny") { $passed++; Write-Host "    [PASS] Location consent = Deny" -ForegroundColor Green }
        else { Write-Host "    [FAIL] Location consent = $loc (expected Deny)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] Location consent : NOT SET" -ForegroundColor Red }

    # --- Layer 5 ---
    Write-Host ""
    Write-Host "  [Layer 5] Network Blocks" -ForegroundColor Yellow
    $hosts = Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" -ErrorAction SilentlyContinue
    $domains = @("vortex.data.microsoft.com","settings-win.data.microsoft.com","watson.telemetry.microsoft.com","telemetry.microsoft.com","df.telemetry.microsoft.com","diagnostics.support.microsoft.com","feedback.windows.com")
    foreach ($d in $domains) {
        $total++
        if ($hosts -match "0\.0\.0\.0\s+$([regex]::Escape($d))") {
            $passed++; Write-Host "    [PASS] hosts block: $d" -ForegroundColor Green
        } else {
            Write-Host "    [FAIL] hosts block missing: $d" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 30
    }

    foreach ($r in @("Block-DiagTrack-Outbound","Block-CompatTelRunner-Outbound","Block-WerFault-Outbound")) {
        $total++
        if (Get-NetFirewallRule -DisplayName $r -ErrorAction SilentlyContinue) {
            $passed++; Write-Host "    [PASS] firewall rule: $r" -ForegroundColor Green
        } else {
            Write-Host "    [FAIL] firewall rule missing: $r" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 30
    }

    # --- Summary ---
    $pct = if ($total -gt 0) { [math]::Round(($passed / $total) * 100, 1) } else { 0 }
    Write-Host ""
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
    Write-Host "  ║              VERIFICATION RESULT               ║" -ForegroundColor DarkCyan
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
    Write-Host ""

    $sumColor = if ($pct -eq 100) { "Green" } elseif ($pct -ge 80) { "Yellow" } else { "Red" }
    Write-Host "    Passed : $passed / $total" -ForegroundColor $sumColor
    Write-Host "    Score  : $pct%" -ForegroundColor $sumColor
    Write-Host ""

    if ($pct -eq 100) {
        Write-Host "    [SUCCESS] All data-collection controls are active." -ForegroundColor Green
    } elseif ($pct -ge 80) {
        Write-Host "    [PARTIAL] Most controls active — review failures above." -ForegroundColor Yellow
    } else {
        Write-Host "    [INCOMPLETE] Many controls missing — re-run the full script." -ForegroundColor Red
    }

    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# RUN ALL
# ============================================================

function Invoke-All {
    Show-Spinner "Deploying full defense-in-depth..." 2
    Invoke-Layer1
    Invoke-Layer2
    Invoke-Layer3
    Invoke-Layer4
    Invoke-Layer5

    Write-Host ""
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor Green
    Write-Host "  ║   [OK]  ALL LAYERS APPLIED SUCCESSFULLY        ║" -ForegroundColor Green
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor Green
    Write-Host ""
    Write-Host "  Notes:" -ForegroundColor Yellow
    Write-Host "    - 'Required' diagnostic data still flows on Home/Pro." -ForegroundColor Gray
    Write-Host "    - Restart recommended for service changes." -ForegroundColor Gray
    Write-Host "    - Re-run after major Windows updates." -ForegroundColor Gray
    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# MENU
# ============================================================

function Show-Menu {
    Show-Banner
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
    Write-Host "  ║                  MAIN MENU                     ║" -ForegroundColor DarkCyan
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
    Write-Host ""
    Write-Host "    [1] " -NoNewline -ForegroundColor Green;  Write-Host "Run ALL layers (full defense-in-depth)" -ForegroundColor White
    Write-Host "    [2] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 1: Disable telemetry services" -ForegroundColor White
    Write-Host "    [3] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 2: Set diagnostic policy" -ForegroundColor White
    Write-Host "    [4] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 3: Disable scheduled tasks" -ForegroundColor White
    Write-Host "    [5] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 4: Privacy registry policies" -ForegroundColor White
    Write-Host "    [6] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 5: Network blocks (hosts + firewall)" -ForegroundColor White
    Write-Host "    [7] " -NoNewline -ForegroundColor Yellow; Write-Host "Quick status summary" -ForegroundColor White
    Write-Host "    [8] " -NoNewline -ForegroundColor Magenta; Write-Host "Full compliance verification (pass/fail)" -ForegroundColor White
    Write-Host "    [9] " -NoNewline -ForegroundColor Red;    Write-Host "Exit" -ForegroundColor White
    Write-Host ""
}

# ============================================================
# MAIN LOOP
# ============================================================

$running = $true
Show-Banner -Force

while ($running) {
    Show-Menu
    $choice = Read-Host "  Select an option [1-9]"

    switch ($choice) {
        "1" { Invoke-All }
        "2" { Invoke-Layer1; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "3" { Invoke-Layer2; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "4" { Invoke-Layer3; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "5" { Invoke-Layer4; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "6" { Invoke-Layer5; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "7" { Show-Status }
        "8" { Test-Compliance }
        "9" {
            Write-Typewriter "`n  Shutting down telemetry reduction tool..." 18 "Magenta"
            Start-Sleep -Milliseconds 400
            Write-Typewriter "  Goodbye." 30 "DarkGray"
            $running = $false
        }
        default {
            Write-Host "`n  [!!] Invalid option. Choose 1-9." -ForegroundColor Red
            Start-Sleep -Milliseconds 800
        }
    }
}]
```
<!-- ============================================================ -->
<!-- STOP PASTING HERE.                                           -->
<!-- ============================================================ -->

</details>

# Uninstall

<details>
<summary>Uninstall</summary>

Copy the script → Run WindowsPowershell as a administrator → paste the script

<!-- ============================================================ -->
<!-- PASTE YOUR UNINSTALL POWERSHELL SCRIPT BELOW.                -->
<!-- KEEP THE ```powershell AND CLOSING ``` LINES INTACT.         -->
<!-- ============================================================ -->
```powershell
[# Revert Script: Undo Windows 11 Data Collection Disabler
# Run as Administrator

Write-Host "Starting the revert process..." -ForegroundColor Green

# ============================================================
# LAYER 1: RESTORE TELEMETRY SERVICES
# ============================================================
Write-Host "`n[1/5] Restoring telemetry-related services..." -ForegroundColor Cyan

# DiagTrack's default startup type is Manual (or Automatic on some systems)[reference:0][reference:1]. 
# Setting it to Manual is the standard way to restore it.
try {
    Set-Service -Name "DiagTrack" -StartupType Manual -ErrorAction Stop
    Start-Service -Name "DiagTrack" -ErrorAction SilentlyContinue
    Write-Host "  - Restored service: DiagTrack (Manual)" -ForegroundColor Gray
} catch {
    Write-Host "  - Could not restore DiagTrack: $($_.Exception.Message)" -ForegroundColor Yellow
}

# Other services are typically restored to their default states (Manual or Automatic).
$servicesToRestore = @("dmwappushservice", "WerSvc", "diagnosticshub.standardcollector.service", "Wecsvc", "wercplsupport", "uhssvc", "diagsvc")
foreach ($svc in $servicesToRestore) {
    if (Get-Service -Name $svc -ErrorAction SilentlyContinue) {
        try {
            Set-Service -Name $svc -StartupType Manual -ErrorAction Stop
            Start-Service -Name $svc -ErrorAction SilentlyContinue
            Write-Host "  - Restored service: $svc (Manual)" -ForegroundColor Gray
        } catch {
            Write-Host "  - Could not restore $svc : $($_.Exception.Message)" -ForegroundColor Yellow
        }
    }
}

# ============================================================
# LAYER 2: REMOVE DIAGNOSTIC DATA POLICY
# ============================================================
Write-Host "`n[2/5] Removing diagnostic data policy..." -ForegroundColor Cyan

$dcPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection"
if (Test-Path $dcPath) {
    # Deleting the value is the correct way to revert a policy setting[reference:2][reference:3].
    Remove-ItemProperty -Path $dcPath -Name "AllowTelemetry" -ErrorAction SilentlyContinue
    Remove-ItemProperty -Path $dcPath -Name "DoNotShowFeedbackNotifications" -ErrorAction SilentlyContinue
    Write-Host "  - Removed AllowTelemetry and feedback policy values" -ForegroundColor Gray
}

# ============================================================
# LAYER 3: RE-ENABLE SCHEDULED TASKS
# ============================================================
Write-Host "`n[3/5] Re-enabling telemetry scheduled tasks..." -ForegroundColor Cyan

$tasksToEnable = @(
    "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
    "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
    "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
    "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
    "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
    "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
)

foreach ($task in $tasksToEnable) {
    $parts = $task -split '(?<=\\)(?=[^\\]+$)'
    $tPath = $parts[0]; $tName = $parts[1]
    try {
        $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction Stop
        $t | Enable-ScheduledTask -ErrorAction Stop | Out-Null
        Write-Host "  - Enabled task: $tName" -ForegroundColor Gray
    } catch {
        Write-Host "  - Task not found or could not enable: $task" -ForegroundColor Yellow
    }
}

# ============================================================
# LAYER 4: REMOVE PRIVACY REGISTRY POLICIES
# ============================================================
Write-Host "`n[4/5] Removing privacy registry policies..." -ForegroundColor Cyan

function Remove-RegValue {
    param($Path, $Name)
    if (Test-Path $Path) {
        Remove-ItemProperty -Path $Path -Name $Name -ErrorAction SilentlyContinue
    }
}

# List of registry values to remove (they will fall back to Windows defaults)[reference:4].
$regsToRemove = @(
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled" },
    @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted" },
    @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts" },
    @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs" },
    @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled" },
    @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location"; N="Value" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis" }
)

foreach ($r in $regsToRemove) {
    Remove-RegValue -Path $r.P -Name $r.N
    Write-Host "  - Removed value: $($r.N)" -ForegroundColor Gray
}

# ============================================================
# LAYER 5: REMOVE NETWORK BLOCKS
# ============================================================
Write-Host "`n[5/5] Removing network-level telemetry blocks..." -ForegroundColor Cyan

# Remove firewall rules using Remove-NetFirewallRule[reference:5].
$firewallRules = @("Block-DiagTrack-Outbound", "Block-CompatTelRunner-Outbound", "Block-WerFault-Outbound")
foreach ($ruleName in $firewallRules) {
    if (Get-NetFirewallRule -DisplayName $ruleName -ErrorAction SilentlyContinue) {
        Remove-NetFirewallRule -DisplayName $ruleName -ErrorAction Stop
        Write-Host "  - Removed firewall rule: $ruleName" -ForegroundColor Gray
    }
}

# Clean the hosts file by removing the telemetry block entries[reference:6].
$hostsFile = "$env:SystemRoot\System32\drivers\etc\hosts"
$telemetryDomains = @(
    "vortex.data.microsoft.com", "settings-win.data.microsoft.com", "watson.telemetry.microsoft.com",
    "telemetry.microsoft.com", "df.telemetry.microsoft.com", "diagnostics.support.microsoft.com", "feedback.windows.com"
)

if (Test-Path $hostsFile) {
    # Create a backup before modifying
    Copy-Item $hostsFile "$hostsFile.bak" -Force
    $hostsContent = Get-Content $hostsFile
    $newHostsContent = @()
    $skipNext = $false

    foreach ($line in $hostsContent) {
        if ($line -match "^#\s*Telemetry block:") {
            $skipNext = $true
            continue
        }
        if ($skipNext) {
            $skipNext = $false
            continue
        }
        # Also remove any orphaned 0.0.0.0 entries for our domains
        $isTelemetryEntry = $false
        foreach ($domain in $telemetryDomains) {
            if ($line -match "0\.0\.0\.0\s+$([regex]::Escape($domain))") {
                $isTelemetryEntry = $true
                break
            }
        }
        if (-not $isTelemetryEntry) {
            $newHostsContent += $line
        }
    }
    $newHostsContent | Set-Content $hostsFile
    Write-Host "  - Cleaned hosts file (backup saved as hosts.bak)" -ForegroundColor Gray
}

# ============================================================
# SUMMARY
# ============================================================
Write-Host "`n==========================================" -ForegroundColor Green
Write-Host "Revert process complete." -ForegroundColor Green
Write-Host "==========================================" -ForegroundColor Green
Write-Host "`nA system restart is highly recommended to ensure all changes are finalized." -ForegroundColor Yellow]
```
<!-- ============================================================ -->
<!-- STOP PASTING HERE.                                           -->
<!-- ============================================================ -->

</details>![W11dcd](https://shieldcn.dev/header/surface.svg?title=W11dcd&subtitle=Windows+11+data-collection+disabler&mode=dark)

<p align="center">
  • <a href="#requirements">Requirements</a> • <a href="#features">Features</a> • <a href="#installation--update">Installation</a> • <a href="#uninstall">Uninstall</a>
</p>

# Requirements

* Windows 11
* PowerShell 5.1 or later

# Features

* - **Telemetry service disabling** — stops DiagTrack and related services
- **Diagnostic level enforcement** — forces minimum telemetry policy
- **Scheduled task disabling** — blocks Compatibility Appraiser and CEIP triggers
- **Advertising ID removal** — disables per-user ad identifier
- **Activity history blocking** — stops timeline upload and storage
- **Location lockout** — policy-level and consent-store denial
- **Search telemetry blocking** — disables Bing and Cortana data flows
- **Edge telemetry reduction** — lowers browser diagnostic reporting
- **Input personalization blocking** — stops ink/text/contact harvesting
- **Recall/AI analysis blocking** — disables Windows AI data analysis
- **Hosts DNS blocking** — null-routes telemetry domains
- **Firewall egress blocking** — drops telemetry executables outbound
- **Compliance verification** — pass/fail audit of every control

# Installation / Update

<details open>
<summary>PowerShell Installation</summary>

Copy the script → Run WindowsPowershell as a administrator → paste the script

<!-- ============================================================ -->
<!-- PASTE YOUR INSTALL POWERSHELL SCRIPT BELOW.                  -->
<!-- KEEP THE ```powershell AND CLOSING ``` LINES INTACT.         -->
<!-- DO NOT DELETE THEM OR THE SPOILER WILL BREAK.                -->
<!-- ============================================================ -->
```powershell
[# ============================================================
# Windows 11 Data Collection Disabler — Interactive Menu Edition
# Defense-in-Depth Telemetry Reduction Tool
# ============================================================

[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

if (-NOT ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) {
    Clear-Host
    Write-Host "╔════════════════════════════════════════════════╗" -ForegroundColor Red
    Write-Host "║  ERROR: Run this script as Administrator!      ║" -ForegroundColor Red
    Write-Host "╚════════════════════════════════════════════════╝" -ForegroundColor Red
    Read-Host "Press Enter to exit"
    exit 1
}

# ============================================================
# ANIMATION HELPERS
# ============================================================

function Write-Typewriter {
    param([string]$Text, [int]$Delay = 12, [string]$Color = "White")
    foreach ($char in $Text.ToCharArray()) {
        Write-Host -NoNewline $char -ForegroundColor $Color
        Start-Sleep -Milliseconds $Delay
    }
    Write-Host ""
}

function Show-Spinner {
    param([string]$Message, [int]$Seconds = 1, [string]$Color = "Cyan")
    $spin = @('|','/','-','\')
    $end = (Get-Date).AddSeconds($Seconds)
    $i = 0
    while ((Get-Date) -lt $end) {
        Write-Host -NoNewline "`r  $($spin[$i % 4]) $Message  " -ForegroundColor $Color
        Start-Sleep -Milliseconds 100
        $i++
    }
    Write-Host -NoNewline "`r$(' ' * ($Message.Length + 12))`r"
}

function Show-ProgressBar {
    param([string]$Activity, [string]$Status, [int]$DelayMs = 12)
    for ($i = 0; $i -le 100; $i += 5) {
        Write-Progress -Activity $Activity -Status "$Status $i%" -PercentComplete $i
        Start-Sleep -Milliseconds $DelayMs
    }
    Write-Progress -Activity $Activity -Completed
}

$script:FirstBannerShown = $false

function Show-Banner {
    param([switch]$Force)
    Clear-Host

    if ($script:FirstBannerShown -and -not $Force) {
        Write-Host "  ╔══════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
        Write-Host "  ║   W11DCD — Data Collection Disabler              ║" -ForegroundColor DarkCyan
        Write-Host "  ╚══════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
        Write-Host ""
        return
    }

    $colors = @('Magenta','Blue','Cyan','Green','Yellow','Red')

    $art = @(
        "██╗    ██╗  ██╗  ██╗ ██████╗   ██████╗ ██████╗ ",
        "██║    ██║ ███║ ███║ ██╔══██╗ ██╔════╝ ██╔══██╗",
        "██║ █╗ ██║ ╚██║ ╚██║ ██║  ██║ ██║      ██║  ██║",
        "██║███╗██║  ██║  ██║ ██║  ██║ ██║      ██║  ██║",
        "╚███╔███╔╝  ██║  ██║ ██████╔╝ ╚██████╗ ██████╔╝",
        " ╚══╝╚══╝   ╚═╝  ╚═╝ ╚═════╝   ╚═════╝ ╚═════╝ "
    )

    $innerWidth = 50
    $banner = @("")
    $banner += "  ╔" + ("═" * $innerWidth) + "╗"
    $banner += "  ║" + (" " * $innerWidth) + "║"
    foreach ($row in $art) {
        $banner += "  ║ " + $row.PadRight($innerWidth - 2) + " ║"
    }
    $banner += "  ║" + (" " * $innerWidth) + "║"
    $banner += "  ╚" + ("═" * $innerWidth) + "╝"
    $banner += ""

    $i = 0
    foreach ($line in $banner) {
        Write-Host $line -ForegroundColor $colors[$i % $colors.Length]
        $i++
        Start-Sleep -Milliseconds 35
    }

    Write-Typewriter "  Initializing systems..." 22 "DarkGray"
    Start-Sleep -Milliseconds 200
    Write-Host ""
    $script:FirstBannerShown = $true
}

# ============================================================
# LAYER FUNCTIONS
# ============================================================

function Invoke-Layer1 {
    Show-Banner
    Show-Spinner "Scanning telemetry services..." 1
    Write-Host "[Layer 1] Disabling telemetry-related services..." -ForegroundColor Cyan
    Write-Host ""

    $services = @(
        "DiagTrack","dmwappushservice","WerSvc",
        "diagnosticshub.standardcollector.service",
        "Wecsvc","wercplsupport","uhssvc","diagsvc"
    )
    foreach ($svc in $services) {
        if (Get-Service -Name $svc -ErrorAction SilentlyContinue) {
            try {
                Stop-Service -Name $svc -Force -ErrorAction SilentlyContinue
                Set-Service -Name $svc -StartupType Disabled -ErrorAction Stop
                Write-Host "  [OK] Disabled service: $svc" -ForegroundColor Green
            } catch {
                Write-Host "  [!!] Could not disable $svc : $($_.Exception.Message)" -ForegroundColor Yellow
            }
        } else {
            Write-Host "  [--] Not present: $svc" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 80
    }
    Show-ProgressBar "Layer 1" "Services disabled"
}

function Invoke-Layer2 {
    Show-Banner
    Show-Spinner "Applying diagnostic policy..." 1
    Write-Host "[Layer 2] Setting diagnostic data policy..." -ForegroundColor Cyan
    Write-Host ""

    $dcPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection"
    if (-not (Test-Path $dcPath)) { New-Item -Path $dcPath -Force | Out-Null }
    Set-ItemProperty -Path $dcPath -Name "AllowTelemetry" -Value 0 -Type DWord -Force
    Set-ItemProperty -Path $dcPath -Name "DoNotShowFeedbackNotifications" -Value 1 -Type DWord -Force

    Write-Host "  [OK] AllowTelemetry = 0" -ForegroundColor Green
    Write-Host "  [OK] Feedback notifications disabled" -ForegroundColor Green
    Show-ProgressBar "Layer 2" "Diagnostic policy applied"
}

function Invoke-Layer3 {
    Show-Banner
    Show-Spinner "Enumerating scheduled tasks..." 1
    Write-Host "[Layer 3] Disabling telemetry scheduled tasks..." -ForegroundColor Cyan
    Write-Host ""

    $tasksToDisable = @(
        "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
        "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
        "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
        "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
        "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
        "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
    )

    $ceipPath = '\Microsoft\Windows\Customer Experience Improvement Program\'
    $ceipTasks = Get-ScheduledTask -TaskPath $ceipPath -ErrorAction SilentlyContinue
    if ($ceipTasks) {
        $ceipTasks | ForEach-Object {
            $tasksToDisable += (Join-Path $_.TaskPath $_.TaskName)
        }
    }
    $tasksToDisable = $tasksToDisable | Select-Object -Unique

    foreach ($task in $tasksToDisable) {
        $parts = $task -split '(?<=\\)(?=[^\\]+$)'
        if ($parts.Count -eq 2) {
            $tPath = $parts[0]; $tName = $parts[1]
            try {
                $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction Stop
                $t | Disable-ScheduledTask -ErrorAction Stop | Out-Null
                Write-Host "  [OK] Disabled task: $tName" -ForegroundColor Green
            } catch {
                Write-Host "  [--] Not found or inaccessible: $task" -ForegroundColor DarkGray
            }
        }
        Start-Sleep -Milliseconds 60
    }
    Show-ProgressBar "Layer 3" "Scheduled tasks disabled"
}

function Invoke-Layer4 {
    Show-Banner
    Show-Spinner "Writing privacy registry values..." 1
    Write-Host "[Layer 4] Applying privacy registry policies..." -ForegroundColor Cyan
    Write-Host ""

    function Set-RegValue {
        param($Path, $Name, $Value, $Type = "DWord")
        if (-not (Test-Path $Path)) { New-Item -Path $Path -Force | Out-Null }
        Set-ItemProperty -Path $Path -Name $Name -Value $Value -Type $Type -Force
    }

    $regs = @(
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection"; V=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection"; V=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs"; V=0 },
        @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled"; V=0 },
        @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions"; V=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent"; V=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled"; V=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation"; V=1 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location"; N="Value"; V="Deny"; T="String" },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis"; V=1 }
    )

    $count = 0
    foreach ($r in $regs) {
        $t = if ($r.T) { $r.T } else { "DWord" }
        try {
            Set-RegValue -Path $r.P -Name $r.N -Value $r.V -Type $t
            Write-Host "  [OK] $($r.N) = $($r.V)" -ForegroundColor Green
            $count++
        } catch {
            Write-Host "  [!!] Failed: $($r.N)" -ForegroundColor Yellow
        }
        Start-Sleep -Milliseconds 50
    }
    Write-Host ""
    Write-Host "  Applied $count of $($regs.Count) registry values." -ForegroundColor Gray
    Show-ProgressBar "Layer 4" "Registry policies applied"
}

function Invoke-Layer5 {
    Show-Banner
    Show-Spinner "Configuring network blocks..." 1
    Write-Host "[Layer 5] Adding network-level telemetry blocks..." -ForegroundColor Cyan
    Write-Host ""

    $hostsFile = "$env:SystemRoot\System32\drivers\etc\hosts"
    $telemetryDomains = @(
        "vortex.data.microsoft.com",
        "settings-win.data.microsoft.com",
        "watson.telemetry.microsoft.com",
        "telemetry.microsoft.com",
        "df.telemetry.microsoft.com",
        "diagnostics.support.microsoft.com",
        "feedback.windows.com"
    )
    $hostsContent = Get-Content $hostsFile -ErrorAction SilentlyContinue
    foreach ($domain in $telemetryDomains) {
        $entry = "0.0.0.0 $domain"
        if ($hostsContent -notcontains $entry) {
            Add-Content -Path $hostsFile -Value "`n# Telemetry block: $domain`n$entry" -ErrorAction SilentlyContinue
            Write-Host "  [OK] Hosts block: $domain" -ForegroundColor Green
        } else {
            Write-Host "  [--] Already blocked: $domain" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 70
    }

    $firewallRules = @(
        @{ Name = "Block-DiagTrack-Outbound"; Program = "$env:SystemRoot\System32\diagtrack.dll" },
        @{ Name = "Block-CompatTelRunner-Outbound"; Program = "$env:SystemRoot\System32\CompatTelRunner.exe" },
        @{ Name = "Block-WerFault-Outbound"; Program = "$env:SystemRoot\System32\WerFault.exe" }
    )
    foreach ($rule in $firewallRules) {
        if (Get-NetFirewallRule -DisplayName $rule.Name -ErrorAction SilentlyContinue) {
            Write-Host "  [--] Rule exists: $($rule.Name)" -ForegroundColor DarkGray
        } else {
            try {
                New-NetFirewallRule -DisplayName $rule.Name -Direction Outbound -Program $rule.Program -Action Block -Profile Any -ErrorAction Stop | Out-Null
                Write-Host "  [OK] Firewall block: $($rule.Name)" -ForegroundColor Green
            } catch {
                Write-Host "  [!!] Could not create rule $($rule.Name): $($_.Exception.Message)" -ForegroundColor Yellow
            }
        }
        Start-Sleep -Milliseconds 80
    }
    Show-ProgressBar "Layer 5" "Network blocks applied"
}

# ============================================================
# QUICK STATUS VIEWER (summary)
# ============================================================

function Show-Status {
    Show-Banner
    Write-Typewriter "  === Current Status ===" 10 "Cyan"
    Write-Host ""

    Write-Host "  [Services]" -ForegroundColor Yellow
    $svcList = @("DiagTrack","dmwappushservice","WerSvc","diagnosticshub.standardcollector.service","Wecsvc","wercplsupport","uhssvc","diagsvc")
    foreach ($s in $svcList) {
        $svc = Get-Service -Name $s -ErrorAction SilentlyContinue
        if ($svc) {
            $state = $svc.StartType
            $color = if ($state -eq "Disabled") { "Green" } else { "Red" }
            Write-Host "    $s : $state" -ForegroundColor $color
        }
        Start-Sleep -Milliseconds 40
    }

    Write-Host ""
    Write-Host "  [Diagnostic Policy]" -ForegroundColor Yellow
    try {
        $val = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -ErrorAction Stop).AllowTelemetry
        $color = if ($val -eq 0) { "Green" } else { "Red" }
        Write-Host "    AllowTelemetry = $val" -ForegroundColor $color
    } catch {
        Write-Host "    AllowTelemetry : NOT SET" -ForegroundColor Red
    }

    Write-Host ""
    Write-Host "  [Hosts File Blocks]" -ForegroundColor Yellow
    $hosts = Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" -ErrorAction SilentlyContinue
    $blocked = ($hosts | Select-String "telemetry.microsoft.com|vortex.data|watson.telemetry|settings-win").Count
    $color = if ($blocked -gt 0) { "Green" } else { "Red" }
    Write-Host "    Telemetry domain entries: $blocked" -ForegroundColor $color

    Write-Host ""
    Write-Host "  [Firewall Rules]" -ForegroundColor Yellow
    foreach ($r in @("Block-DiagTrack-Outbound","Block-CompatTelRunner-Outbound","Block-WerFault-Outbound")) {
        if (Get-NetFirewallRule -DisplayName $r -ErrorAction SilentlyContinue) {
            Write-Host "    [OK] $r" -ForegroundColor Green
        } else {
            Write-Host "    [--] $r (missing)" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 50
    }

    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# FULL COMPLIANCE VERIFICATION
# ============================================================

function Test-Compliance {
    Show-Banner
    Write-Host ""
    Write-Typewriter "  === COMPLIANCE VERIFICATION ===" 15 "Cyan"
    Write-Host ""

    $total = 0
    $passed = 0

    # --- Layer 1 ---
    Write-Host "  [Layer 1] Telemetry Services" -ForegroundColor Yellow
    $svcList = @("DiagTrack","dmwappushservice","WerSvc","diagnosticshub.standardcollector.service","Wecsvc","wercplsupport","uhssvc","diagsvc")
    foreach ($s in $svcList) {
        $svc = Get-Service -Name $s -ErrorAction SilentlyContinue
        if ($svc) {
            $total++
            if ($svc.StartType -eq "Disabled") {
                $passed++
                Write-Host "    [PASS] $s : Disabled" -ForegroundColor Green
            } else {
                Write-Host "    [FAIL] $s : $($svc.StartType) (expected Disabled)" -ForegroundColor Red
            }
        } else {
            Write-Host "    [SKIP] $s : not installed" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 40
    }

    # --- Layer 2 ---
    Write-Host ""
    Write-Host "  [Layer 2] Diagnostic Policy" -ForegroundColor Yellow
    $total++
    try {
        $val = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -ErrorAction Stop).AllowTelemetry
        if ($val -eq 0) { $passed++; Write-Host "    [PASS] AllowTelemetry = 0" -ForegroundColor Green }
        else { Write-Host "    [FAIL] AllowTelemetry = $val (expected 0)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] AllowTelemetry : NOT SET" -ForegroundColor Red }

    $total++
    try {
        $fb = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "DoNotShowFeedbackNotifications" -ErrorAction Stop).DoNotShowFeedbackNotifications
        if ($fb -eq 1) { $passed++; Write-Host "    [PASS] DoNotShowFeedbackNotifications = 1" -ForegroundColor Green }
        else { Write-Host "    [FAIL] DoNotShowFeedbackNotifications = $fb (expected 1)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] DoNotShowFeedbackNotifications : NOT SET" -ForegroundColor Red }

    # --- Layer 3 ---
    Write-Host ""
    Write-Host "  [Layer 3] Scheduled Tasks" -ForegroundColor Yellow
    $tasks = @(
        "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
        "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
        "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
        "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
        "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
        "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
    )
    foreach ($task in $tasks) {
        $parts = $task -split '(?<=\\)(?=[^\\]+$)'
        $tPath = $parts[0]; $tName = $parts[1]
        $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction SilentlyContinue
        if ($t) {
            $total++
            if ($t.State -eq "Disabled") { $passed++; Write-Host "    [PASS] $tName : Disabled" -ForegroundColor Green }
            else { Write-Host "    [FAIL] $tName : $($t.State)" -ForegroundColor Red }
        } else {
            Write-Host "    [SKIP] $tName : not found" -ForegroundColor DarkGray
        }
        Start-Sleep -Milliseconds 40
    }

    # --- Layer 4 ---
    Write-Host ""
    Write-Host "  [Layer 4] Privacy Registry Values" -ForegroundColor Yellow
    $checks = @(
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection"; E=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection"; E=1 },
        @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs"; E=0 },
        @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled"; E=0 },
        @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions"; E=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent"; E=0 },
        @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled"; E=0 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation"; E=1 },
        @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis"; E=1 }
    )
    foreach ($c in $checks) {
        $total++
        try {
            $v = (Get-ItemProperty $c.P -Name $c.N -ErrorAction Stop).$($c.N)
            if ($v -eq $c.E) { $passed++; Write-Host "    [PASS] $($c.N) = $v" -ForegroundColor Green }
            else { Write-Host "    [FAIL] $($c.N) = $v (expected $($c.E))" -ForegroundColor Red }
        } catch { Write-Host "    [FAIL] $($c.N) : NOT SET" -ForegroundColor Red }
        Start-Sleep -Milliseconds 25
    }

    # Location consent store (string)
    $total++
    try {
        $loc = (Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location" -Name "Value" -ErrorAction Stop).Value
        if ($loc -eq "Deny") { $passed++; Write-Host "    [PASS] Location consent = Deny" -ForegroundColor Green }
        else { Write-Host "    [FAIL] Location consent = $loc (expected Deny)" -ForegroundColor Red }
    } catch { Write-Host "    [FAIL] Location consent : NOT SET" -ForegroundColor Red }

    # --- Layer 5 ---
    Write-Host ""
    Write-Host "  [Layer 5] Network Blocks" -ForegroundColor Yellow
    $hosts = Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" -ErrorAction SilentlyContinue
    $domains = @("vortex.data.microsoft.com","settings-win.data.microsoft.com","watson.telemetry.microsoft.com","telemetry.microsoft.com","df.telemetry.microsoft.com","diagnostics.support.microsoft.com","feedback.windows.com")
    foreach ($d in $domains) {
        $total++
        if ($hosts -match "0\.0\.0\.0\s+$([regex]::Escape($d))") {
            $passed++; Write-Host "    [PASS] hosts block: $d" -ForegroundColor Green
        } else {
            Write-Host "    [FAIL] hosts block missing: $d" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 30
    }

    foreach ($r in @("Block-DiagTrack-Outbound","Block-CompatTelRunner-Outbound","Block-WerFault-Outbound")) {
        $total++
        if (Get-NetFirewallRule -DisplayName $r -ErrorAction SilentlyContinue) {
            $passed++; Write-Host "    [PASS] firewall rule: $r" -ForegroundColor Green
        } else {
            Write-Host "    [FAIL] firewall rule missing: $r" -ForegroundColor Red
        }
        Start-Sleep -Milliseconds 30
    }

    # --- Summary ---
    $pct = if ($total -gt 0) { [math]::Round(($passed / $total) * 100, 1) } else { 0 }
    Write-Host ""
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
    Write-Host "  ║              VERIFICATION RESULT               ║" -ForegroundColor DarkCyan
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
    Write-Host ""

    $sumColor = if ($pct -eq 100) { "Green" } elseif ($pct -ge 80) { "Yellow" } else { "Red" }
    Write-Host "    Passed : $passed / $total" -ForegroundColor $sumColor
    Write-Host "    Score  : $pct%" -ForegroundColor $sumColor
    Write-Host ""

    if ($pct -eq 100) {
        Write-Host "    [SUCCESS] All data-collection controls are active." -ForegroundColor Green
    } elseif ($pct -ge 80) {
        Write-Host "    [PARTIAL] Most controls active — review failures above." -ForegroundColor Yellow
    } else {
        Write-Host "    [INCOMPLETE] Many controls missing — re-run the full script." -ForegroundColor Red
    }

    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# RUN ALL
# ============================================================

function Invoke-All {
    Show-Spinner "Deploying full defense-in-depth..." 2
    Invoke-Layer1
    Invoke-Layer2
    Invoke-Layer3
    Invoke-Layer4
    Invoke-Layer5

    Write-Host ""
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor Green
    Write-Host "  ║   [OK]  ALL LAYERS APPLIED SUCCESSFULLY        ║" -ForegroundColor Green
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor Green
    Write-Host ""
    Write-Host "  Notes:" -ForegroundColor Yellow
    Write-Host "    - 'Required' diagnostic data still flows on Home/Pro." -ForegroundColor Gray
    Write-Host "    - Restart recommended for service changes." -ForegroundColor Gray
    Write-Host "    - Re-run after major Windows updates." -ForegroundColor Gray
    Write-Host ""
    Read-Host "  Press Enter to return to menu" | Out-Null
}

# ============================================================
# MENU
# ============================================================

function Show-Menu {
    Show-Banner
    Write-Host "  ╔════════════════════════════════════════════════╗" -ForegroundColor DarkCyan
    Write-Host "  ║                  MAIN MENU                     ║" -ForegroundColor DarkCyan
    Write-Host "  ╚════════════════════════════════════════════════╝" -ForegroundColor DarkCyan
    Write-Host ""
    Write-Host "    [1] " -NoNewline -ForegroundColor Green;  Write-Host "Run ALL layers (full defense-in-depth)" -ForegroundColor White
    Write-Host "    [2] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 1: Disable telemetry services" -ForegroundColor White
    Write-Host "    [3] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 2: Set diagnostic policy" -ForegroundColor White
    Write-Host "    [4] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 3: Disable scheduled tasks" -ForegroundColor White
    Write-Host "    [5] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 4: Privacy registry policies" -ForegroundColor White
    Write-Host "    [6] " -NoNewline -ForegroundColor Cyan;   Write-Host "Layer 5: Network blocks (hosts + firewall)" -ForegroundColor White
    Write-Host "    [7] " -NoNewline -ForegroundColor Yellow; Write-Host "Quick status summary" -ForegroundColor White
    Write-Host "    [8] " -NoNewline -ForegroundColor Magenta; Write-Host "Full compliance verification (pass/fail)" -ForegroundColor White
    Write-Host "    [9] " -NoNewline -ForegroundColor Red;    Write-Host "Exit" -ForegroundColor White
    Write-Host ""
}

# ============================================================
# MAIN LOOP
# ============================================================

$running = $true
Show-Banner -Force

while ($running) {
    Show-Menu
    $choice = Read-Host "  Select an option [1-9]"

    switch ($choice) {
        "1" { Invoke-All }
        "2" { Invoke-Layer1; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "3" { Invoke-Layer2; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "4" { Invoke-Layer3; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "5" { Invoke-Layer4; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "6" { Invoke-Layer5; Read-Host "`n  Press Enter to return to menu" | Out-Null }
        "7" { Show-Status }
        "8" { Test-Compliance }
        "9" {
            Write-Typewriter "`n  Shutting down telemetry reduction tool..." 18 "Magenta"
            Start-Sleep -Milliseconds 400
            Write-Typewriter "  Goodbye." 30 "DarkGray"
            $running = $false
        }
        default {
            Write-Host "`n  [!!] Invalid option. Choose 1-9." -ForegroundColor Red
            Start-Sleep -Milliseconds 800
        }
    }
}]
```
<!-- ============================================================ -->
<!-- STOP PASTING HERE.                                           -->
<!-- ============================================================ -->

</details>

# Uninstall

<details>
<summary>Uninstall</summary>

Copy the script → Run WindowsPowershell as a administrator → paste the script

<!-- ============================================================ -->
<!-- PASTE YOUR UNINSTALL POWERSHELL SCRIPT BELOW.                -->
<!-- KEEP THE ```powershell AND CLOSING ``` LINES INTACT.         -->
<!-- ============================================================ -->
```powershell
[# Revert Script: Undo Windows 11 Data Collection Disabler
# Run as Administrator

Write-Host "Starting the revert process..." -ForegroundColor Green

# ============================================================
# LAYER 1: RESTORE TELEMETRY SERVICES
# ============================================================
Write-Host "`n[1/5] Restoring telemetry-related services..." -ForegroundColor Cyan

# DiagTrack's default startup type is Manual (or Automatic on some systems)[reference:0][reference:1]. 
# Setting it to Manual is the standard way to restore it.
try {
    Set-Service -Name "DiagTrack" -StartupType Manual -ErrorAction Stop
    Start-Service -Name "DiagTrack" -ErrorAction SilentlyContinue
    Write-Host "  - Restored service: DiagTrack (Manual)" -ForegroundColor Gray
} catch {
    Write-Host "  - Could not restore DiagTrack: $($_.Exception.Message)" -ForegroundColor Yellow
}

# Other services are typically restored to their default states (Manual or Automatic).
$servicesToRestore = @("dmwappushservice", "WerSvc", "diagnosticshub.standardcollector.service", "Wecsvc", "wercplsupport", "uhssvc", "diagsvc")
foreach ($svc in $servicesToRestore) {
    if (Get-Service -Name $svc -ErrorAction SilentlyContinue) {
        try {
            Set-Service -Name $svc -StartupType Manual -ErrorAction Stop
            Start-Service -Name $svc -ErrorAction SilentlyContinue
            Write-Host "  - Restored service: $svc (Manual)" -ForegroundColor Gray
        } catch {
            Write-Host "  - Could not restore $svc : $($_.Exception.Message)" -ForegroundColor Yellow
        }
    }
}

# ============================================================
# LAYER 2: REMOVE DIAGNOSTIC DATA POLICY
# ============================================================
Write-Host "`n[2/5] Removing diagnostic data policy..." -ForegroundColor Cyan

$dcPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection"
if (Test-Path $dcPath) {
    # Deleting the value is the correct way to revert a policy setting[reference:2][reference:3].
    Remove-ItemProperty -Path $dcPath -Name "AllowTelemetry" -ErrorAction SilentlyContinue
    Remove-ItemProperty -Path $dcPath -Name "DoNotShowFeedbackNotifications" -ErrorAction SilentlyContinue
    Write-Host "  - Removed AllowTelemetry and feedback policy values" -ForegroundColor Gray
}

# ============================================================
# LAYER 3: RE-ENABLE SCHEDULED TASKS
# ============================================================
Write-Host "`n[3/5] Re-enabling telemetry scheduled tasks..." -ForegroundColor Cyan

$tasksToEnable = @(
    "\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser",
    "\Microsoft\Windows\Application Experience\ProgramDataUpdater",
    "\Microsoft\Windows\Application Experience\PcsPatchDbTask",
    "\Microsoft\Windows\DiskDiagnostic\Microsoft-Windows-DiskDiagnosticDataCollector",
    "\Microsoft\Windows\Customer Experience Improvement Program\Consolidator",
    "\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip"
)

foreach ($task in $tasksToEnable) {
    $parts = $task -split '(?<=\\)(?=[^\\]+$)'
    $tPath = $parts[0]; $tName = $parts[1]
    try {
        $t = Get-ScheduledTask -TaskPath $tPath -TaskName $tName -ErrorAction Stop
        $t | Enable-ScheduledTask -ErrorAction Stop | Out-Null
        Write-Host "  - Enabled task: $tName" -ForegroundColor Gray
    } catch {
        Write-Host "  - Task not found or could not enable: $task" -ForegroundColor Yellow
    }
}

# ============================================================
# LAYER 4: REMOVE PRIVACY REGISTRY POLICIES
# ============================================================
Write-Host "`n[4/5] Removing privacy registry policies..." -ForegroundColor Cyan

function Remove-RegValue {
    param($Path, $Name)
    if (Test-Path $Path) {
        Remove-ItemProperty -Path $Path -Name $Name -ErrorAction SilentlyContinue
    }
}

# List of registry values to remove (they will fall back to Windows defaults)[reference:4].
$regsToRemove = @(
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo"; N="Enabled" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy"; N="TailoredExperiencesWithDiagnosticDataEnabled" },
    @{ P="HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy"; N="HasAccepted" },
    @{ P="HKCU:\Software\Microsoft\Input\TIPC"; N="Enabled" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitInkCollection" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization"; N="RestrictImplicitTextCollection" },
    @{ P="HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore"; N="HarvestContacts" },
    @{ P="HKCU:\Software\Microsoft\Personalization\Settings"; N="AcceptedPrivacyPolicy" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="PublishUserActivities" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="UploadUserActivities" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"; N="EnableActivityFeed" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"; N="Start_TrackProgs" },
    @{ P="HKCU:\SOFTWARE\Microsoft\Siuf\Rules"; N="NumberOfSIUFInPeriod" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="DiagnosticData" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Edge"; N="PersonalizationReportingEnabled" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\Search"; N="BingSearchEnabled" },
    @{ P="HKCU:\Software\Policies\Microsoft\Windows\Explorer"; N="DisableSearchBoxSuggestions" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="AllowCortana" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\Windows Search"; N="CortanaConsent" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\SearchSettings"; N="IsDeviceSearchHistoryEnabled" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors"; N="DisableLocation" },
    @{ P="HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location"; N="Value" },
    @{ P="HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsAI"; N="DisableAIDataAnalysis" }
)

foreach ($r in $regsToRemove) {
    Remove-RegValue -Path $r.P -Name $r.N
    Write-Host "  - Removed value: $($r.N)" -ForegroundColor Gray
}

# ============================================================
# LAYER 5: REMOVE NETWORK BLOCKS
# ============================================================
Write-Host "`n[5/5] Removing network-level telemetry blocks..." -ForegroundColor Cyan

# Remove firewall rules using Remove-NetFirewallRule[reference:5].
$firewallRules = @("Block-DiagTrack-Outbound", "Block-CompatTelRunner-Outbound", "Block-WerFault-Outbound")
foreach ($ruleName in $firewallRules) {
    if (Get-NetFirewallRule -DisplayName $ruleName -ErrorAction SilentlyContinue) {
        Remove-NetFirewallRule -DisplayName $ruleName -ErrorAction Stop
        Write-Host "  - Removed firewall rule: $ruleName" -ForegroundColor Gray
    }
}

# Clean the hosts file by removing the telemetry block entries[reference:6].
$hostsFile = "$env:SystemRoot\System32\drivers\etc\hosts"
$telemetryDomains = @(
    "vortex.data.microsoft.com", "settings-win.data.microsoft.com", "watson.telemetry.microsoft.com",
    "telemetry.microsoft.com", "df.telemetry.microsoft.com", "diagnostics.support.microsoft.com", "feedback.windows.com"
)

if (Test-Path $hostsFile) {
    # Create a backup before modifying
    Copy-Item $hostsFile "$hostsFile.bak" -Force
    $hostsContent = Get-Content $hostsFile
    $newHostsContent = @()
    $skipNext = $false

    foreach ($line in $hostsContent) {
        if ($line -match "^#\s*Telemetry block:") {
            $skipNext = $true
            continue
        }
        if ($skipNext) {
            $skipNext = $false
            continue
        }
        # Also remove any orphaned 0.0.0.0 entries for our domains
        $isTelemetryEntry = $false
        foreach ($domain in $telemetryDomains) {
            if ($line -match "0\.0\.0\.0\s+$([regex]::Escape($domain))") {
                $isTelemetryEntry = $true
                break
            }
        }
        if (-not $isTelemetryEntry) {
            $newHostsContent += $line
        }
    }
    $newHostsContent | Set-Content $hostsFile
    Write-Host "  - Cleaned hosts file (backup saved as hosts.bak)" -ForegroundColor Gray
}

# ============================================================
# SUMMARY
# ============================================================
Write-Host "`n==========================================" -ForegroundColor Green
Write-Host "Revert process complete." -ForegroundColor Green
Write-Host "==========================================" -ForegroundColor Green
Write-Host "`nA system restart is highly recommended to ensure all changes are finalized." -ForegroundColor Yellow]
```
<!-- ============================================================ -->
<!-- STOP PASTING HERE.                                           -->
<!-- ============================================================ -->

</details>
