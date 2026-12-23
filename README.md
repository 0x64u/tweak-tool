
Add-Type -AssemblyName PresentationFramework
Add-Type -Namespace Native -Name U -MemberDefinition @'
[DllImport("user32.dll")] public static extern bool SystemParametersInfo(uint a, uint b, int[] c, uint d);
'@

$dir = "$env:LOCALAPPDATA\0xPanel"
$bak = "$dir\backup.json"
New-Item $dir -ItemType Directory -Force | Out-Null
$old = "$env:LOCALAPPDATA\AtomPanel\backup.json"
if ((Test-Path $old) -and -not (Test-Path $bak)) { Move-Item $old $bak }
$B = @{}
if (Test-Path $bak) { (Get-Content $bak -Raw | ConvertFrom-Json).PSObject.Properties | ForEach-Object { $B[$_.Name] = $_.Value } }
function Save { $B | ConvertTo-Json | Set-Content $bak }

function Set-Reg($path, $name, $value, $type = 'String') {
  $id = "$path|$name"
  if (-not $B.ContainsKey($id)) {
    $old = (Get-ItemProperty $path -Name $name -ErrorAction SilentlyContinue).$name
    $B[$id] = @{ v = $old; t = $type }; Save
  }
  if (-not (Test-Path $path)) { New-Item $path -Force -ErrorAction Stop | Out-Null }
  New-ItemProperty $path -Name $name -Value $value -PropertyType $type -Force -ErrorAction Stop | Out-Null
}

function Update-Input {
  $m = Get-ItemProperty 'HKCU:\Control Panel\Mouse'
  $k = Get-ItemProperty 'HKCU:\Control Panel\Keyboard'
  [Native.U]::SystemParametersInfo(4, 0, [int[]]($m.MouseThreshold1, $m.MouseThreshold2, $m.MouseSpeed), 3) | Out-Null
  [Native.U]::SystemParametersInfo(0x0B, [int]$k.KeyboardSpeed, $null, 3) | Out-Null
  [Native.U]::SystemParametersInfo(0x17, [int]$k.KeyboardDelay, $null, 3) | Out-Null
}

function RegTweak($c,$n,$d,$regs,[switch]$off) { @{c=$c; n=$n; d=$d; off=[bool]$off; r=$regs} }
function ActTweak($c,$n,$d,$a,[switch]$off) { @{c=$c; n=$n; d=$d; off=[bool]$off; a=$a} }
function Use-Plan {
  if ($B['plan']) { powercfg /setactive $B['plan']; return }
  if (-not $B['power']) { $B['power'] = [regex]::Match((powercfg /getactivescheme), '[0-9a-f-]{36}').Value }
  $new = [regex]::Match((powercfg /duplicatescheme SCHEME_CURRENT), '[0-9a-f-]{36}').Value
  if (-not $new) { throw 'Could not create power plan' }
  powercfg /changename $new '0x Panel'; powercfg /setactive $new
  $B['plan'] = $new; Save
}
function Set-Power($sub, $setting, $v) {
  Use-Plan
  powercfg /setacvalueindex SCHEME_CURRENT $sub $setting $v
  if ($LASTEXITCODE) { throw 'Setting not supported' }
  powercfg /setactive SCHEME_CURRENT
}
$cp='HKCU:\Control Panel'; $mm='HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile'
$cv='HKCU:\Software\Microsoft\Windows\CurrentVersion'; $sys='HKLM:\SYSTEM\CurrentControlSet'

$Tweaks = @(
 RegTweak Mouse 'Disable acceleration' 'Raw 1:1 pointer movement' @(@("$cp\Mouse",'MouseSpeed','0'),@("$cp\Mouse",'MouseThreshold1','0'),@("$cp\Mouse",'MouseThreshold2','0'))
 RegTweak Mouse 'Default pointer speed (6/11)' 'No pixel skipping (after sign-out)' @(,@("$cp\Mouse",'MouseSensitivity','10'))
 RegTweak Mouse 'Fast hover response' 'Tooltips and hover react in 10 ms' @(,@("$cp\Mouse",'MouseHoverTime','10'))
 RegTweak Keyboard 'Fastest repeat rate' 'Shortest delay, maximum repeat speed' @(@("$cp\Keyboard",'KeyboardDelay','0'),@("$cp\Keyboard",'KeyboardSpeed','31'))
 RegTweak Keyboard 'Disable Sticky / Filter / Toggle keys' 'No popups or filtered key presses while gaming' @(@("$cp\Accessibility\StickyKeys",'Flags','506'),@("$cp\Accessibility\Keyboard Response",'Flags','122'),@("$cp\Accessibility\ToggleKeys",'Flags','58'))
 RegTweak Keyboard 'Disable language hotkeys' 'Alt+Shift will not switch layout mid-game' @(@('HKCU:\Keyboard Layout\Toggle','Hotkey','3'),@('HKCU:\Keyboard Layout\Toggle','Language Hotkey','3'))
 RegTweak Gaming 'Disable Game DVR' 'Stops background recording' @(@('HKCU:\System\GameConfigStore','GameDVR_Enabled',0),@("$cv\GameDVR",'AppCaptureEnabled',0))
 RegTweak Gaming 'Enable Game Mode' 'Prioritizes the running game' @(,@('HKCU:\Software\Microsoft\GameBar','AutoGameModeEnabled',1))
 RegTweak Gaming 'Games scheduler priority' 'Higher MMCSS priority for games' @(@("$mm\Tasks\Games",'GPU Priority',8),@("$mm\Tasks\Games",'Priority',6),@("$mm\Tasks\Games",'Scheduling Category','High'),@($mm,'SystemResponsiveness',10))
 ActTweak Gaming 'Boost running FiveM' 'High CPU priority (start FiveM first)' { $p = Get-Process '*GTAProcess*' -ErrorAction SilentlyContinue; if (-not $p) { throw 'FiveM not running' }; $p | ForEach-Object { $_.PriorityClass = 'High' } } -off
 ActTweak CPU 'Minimum CPU state 100%' 'No downclocking on AC power (more heat)' { Set-Power SUB_PROCESSOR PROCTHROTTLEMIN 100 }
 ActTweak CPU 'Disable core parking' 'Keeps all cores awake' { Set-Power SUB_PROCESSOR CPMINCORES 100 }
 RegTweak CPU 'Foreground app priority' 'Short, boosted CPU slices' @(,@("$sys\Control\PriorityControl",'Win32PrioritySeparation',38))
 RegTweak CPU 'Disable power throttling' 'Background CPU limits off' @(,@("$sys\Control\Power\PowerThrottling",'PowerThrottlingOff',1))
 RegTweak GPU 'Hardware GPU scheduling' 'HAGS, needs supported GPU and reboot' @(,@("$sys\Control\GraphicsDrivers",'HwSchMode',2))
 ActTweak GPU 'PCIe power saving off' 'Keeps the GPU link at full power' { Set-Power SUB_PCIEXPRESS ASPM 0 }
 ActTweak USB 'Disable selective suspend' 'Mouse and keyboard ports never sleep' { Set-Power 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0 }
 RegTweak Network 'Disable network throttling' 'Removes multimedia packet limit' @(,@($mm,'NetworkThrottlingIndex',-1))
 ActTweak Network 'Flush DNS cache' 'Clears stale DNS entries' { ipconfig /flushdns | Out-Null }
 RegTweak System 'Global timer resolution' 'Windows 11: timer applies system-wide (reboot)' @(,@("$sys\Control\Session Manager\kernel",'GlobalTimerResolutionRequests',1))
 RegTweak System 'Instant menus' 'No menu delay' @(,@("$cp\Desktop",'MenuShowDelay','0'))
 RegTweak System 'No startup app delay' 'Startup apps load immediately' @(,@("$cv\Explorer\Serialize",'StartupDelayInMSec',0))
 RegTweak System 'Disable window animations' 'Minimize and maximize instantly' @(,@("$cp\Desktop\WindowMetrics",'MinAnimate','0'))
 RegTweak System 'Disable transparency' 'Less GPU work on the desktop' @(,@("$cv\Themes\Personalize",'EnableTransparency',0))
 RegTweak Services 'Disable SysMain' 'Less disk activity (reboot)' @(,@("$sys\Services\SysMain",'Start',4)) -off
 RegTweak Services 'Disable Search indexing' 'Windows search gets slower (reboot)' @(,@("$sys\Services\WSearch",'Start',4)) -off
 RegTweak Services 'Disable telemetry service' 'DiagTrack off (reboot)' @(,@("$sys\Services\DiagTrack",'Start',4))
 RegTweak Privacy 'Disable advertising ID' 'No ad tracking ID' @(,@("$cv\AdvertisingInfo",'Enabled',0))
 RegTweak Privacy 'Minimum telemetry' 'Required diagnostic data only' @(,@('HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection','AllowTelemetry',1))
 ActTweak Cleanup 'Clean temp files' 'Permanent, cannot be reverted' { Get-ChildItem $env:TEMP -Force | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue } -off
 ActTweak System 'Create restore point' 'Windows snapshot, run this first (once a day)' { Enable-ComputerRestore -Drive "$env:SystemDrive\" -ErrorAction Stop; Checkpoint-Computer -Description '0x Panel' -ErrorAction Stop -WarningAction Stop }
 RegTweak Gaming 'Disable fullscreen optimizations' 'Classic fullscreen behavior, test per game' @(,@('HKCU:\System\GameConfigStore','GameDVR_FSEBehaviorMode',2))
 ActTweak GPU 'FiveM on high performance GPU' 'For laptops with two GPUs (start FiveM first)' { $p = @(Get-Process '*GTAProcess*' -ErrorAction SilentlyContinue); if (-not $p) { throw 'FiveM not running' }; Set-Reg 'HKCU:\Software\Microsoft\DirectX\UserGpuPreferences' $p[0].Path 'GpuPreference=2;' }
 RegTweak System 'Disable background apps' 'Store apps stop running in background (Windows 10)' @(,@("$cv\BackgroundAccessApplications",'GlobalUserDisabled',1))
 RegTweak System 'Disable tips and suggestions' 'No suggested content in Start' @(@("$cv\ContentDeliveryManager",'SystemPaneSuggestionsEnabled',0),@("$cv\ContentDeliveryManager",'SubscribedContent-338389Enabled',0))
 RegTweak System 'Disable web search in Start' 'Local results only (after sign-out)' @(,@('HKCU:\Software\Policies\Microsoft\Windows\Explorer','DisableSearchBoxSuggestions',1))
 RegTweak Network 'No update sharing' 'Windows will not upload updates to other PCs' @(,@('HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization','DODownloadMode',0))
 ActTweak Cleanup 'Clear FiveM server cache' 'Close FiveM first, files download again' { if (Get-Process 'FiveM*' -ErrorAction SilentlyContinue) { throw 'Close FiveM first' }; 'server-cache','server-cache-priv' | ForEach-Object { Remove-Item "$env:LOCALAPPDATA\FiveM\FiveM.app\data\$_" -Recurse -Force -ErrorAction SilentlyContinue } }
)
$Recommended = 'Disable acceleration','Fastest repeat rate','Disable Sticky / Filter / Toggle keys','Disable language hotkeys','Disable Game DVR','Enable Game Mode','Disable selective suspend','Global timer resolution'

[xml]$x = @'
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 Title="0x Panel" Width="960" Height="660" WindowStyle="None" ResizeMode="CanMinimize" Background="#101014" FontFamily="Segoe UI" WindowStartupLocation="CenterScreen">
 <Window.Resources>
  <Style TargetType="Button"><Setter Property="Foreground" Value="#D8D8E0"/><Setter Property="Background" Value="#22222A"/><Setter Property="Cursor" Value="Hand"/>
   <Setter Property="HorizontalContentAlignment" Value="Center"/>
   <Setter Property="Template"><Setter.Value><ControlTemplate TargetType="Button">
    <Border Name="b" Background="{TemplateBinding Background}" BorderBrush="#30303A" BorderThickness="1" CornerRadius="2" Padding="14,7">
     <ContentPresenter HorizontalAlignment="{TemplateBinding HorizontalContentAlignment}"/></Border>
    <ControlTemplate.Triggers><Trigger Property="IsMouseOver" Value="True"><Setter TargetName="b" Property="BorderBrush" Value="#8B5CF6"/></Trigger></ControlTemplate.Triggers>
   </ControlTemplate></Setter.Value></Setter></Style>
  <Style TargetType="CheckBox"><Setter Property="Cursor" Value="Hand"/>
   <Setter Property="Template"><Setter.Value><ControlTemplate TargetType="CheckBox">
    <DockPanel Background="Transparent">
     <Border Name="track" DockPanel.Dock="Right" Width="34" Height="16" CornerRadius="2" Background="#2A2A33" VerticalAlignment="Center">
      <Border Name="knob" Width="12" Height="12" Margin="2" CornerRadius="1" Background="#77778A" HorizontalAlignment="Left"/></Border>
     <ContentPresenter/></DockPanel>
    <ControlTemplate.Triggers><Trigger Property="IsChecked" Value="True">
     <Setter TargetName="track" Property="Background" Value="#8B5CF6"/><Setter TargetName="knob" Property="Background" Value="White"/><Setter TargetName="knob" Property="HorizontalAlignment" Value="Right"/></Trigger></ControlTemplate.Triggers>
   </ControlTemplate></Setter.Value></Setter></Style>
 </Window.Resources>
 <Border BorderBrush="#30303A" BorderThickness="1"><DockPanel>
  <Border DockPanel.Dock="Top" Height="2" Background="#8B5CF6"/>
  <DockPanel Name="Bar" DockPanel.Dock="Top" Height="34" Background="#18181E">
   <Button Name="Close" DockPanel.Dock="Right" Content="&#x2715;" Width="44"/><Button Name="Min" DockPanel.Dock="Right" Content="&#x2013;" Width="44"/>
   <TextBlock Text="0x Panel" Foreground="White" FontFamily="Consolas" FontSize="15" FontWeight="Bold" Margin="12,0" VerticalAlignment="Center"/></DockPanel>
  <Border DockPanel.Dock="Bottom" Background="#18181E" Padding="12"><StackPanel>
    <WrapPanel Margin="0,0,0,10"><TextBlock Text="Timer Resolution" Foreground="#D8D8E0" VerticalAlignment="Center"/>
     <ComboBox Name="Res" Width="120" Margin="10,0" SelectedIndex="0" VerticalContentAlignment="Center"><ComboBoxItem Content="Auto (best)"/><ComboBoxItem Content="0.500 ms"/><ComboBoxItem Content="1.000 ms"/></ComboBox>
     <Button Name="Timer" Content="Enable timer"/><TextBlock Name="Cur" Foreground="#A78BFA" FontFamily="Consolas" Margin="10,0" VerticalAlignment="Center"/>
     <TextBox Width="260" Padding="4" Background="#101014" Foreground="White" CaretBrush="White" BorderBrush="#30303A" ToolTip="Test keyboard repeat here"/></WrapPanel>
    <DockPanel><Button Name="Apply" Content="Apply selected" Background="#6D28D9"/><Button Name="Rec" Content="Select recommended" Margin="8,0,0,0"/><Button Name="None" Content="Clear" Margin="8,0,0,0"/><Button Name="Revert" Content="Revert all" Margin="8,0"/>
     <TextBlock Name="Status" Foreground="#8E8EA0" FontFamily="Consolas" VerticalAlignment="Center" Text="Ready" TextWrapping="Wrap"/></DockPanel>
  </StackPanel></Border>
  <Border DockPanel.Dock="Left" Width="160" Background="#15151A"><StackPanel Name="Nav" Margin="8"/></Border>
  <ScrollViewer VerticalScrollBarVisibility="Auto" Margin="12,12,0,0"><WrapPanel Name="List"/></ScrollViewer>
 </DockPanel></Border>
</Window>
'@
$w = [Windows.Markup.XamlReader]::Load((New-Object Xml.XmlNodeReader $x))
$nav,$list,$status = 'Nav','List','Status' | ForEach-Object { $w.FindName($_) }

foreach ($t in $Tweaks) {
  $sp = New-Object Windows.Controls.StackPanel
  foreach ($line in @(@($t.n,'#ECECF2',13), @($t.d,'#8E8EA0',11))) {
    $tb = New-Object Windows.Controls.TextBlock -Property @{Text=$line[0]; Foreground=$line[1]; FontSize=$line[2]; TextWrapping='Wrap'; Width=285}
    $sp.Children.Add($tb) | Out-Null
  }
  $t.box = New-Object Windows.Controls.CheckBox -Property @{Content=$sp; IsChecked=$false}
  $t.card = New-Object Windows.Controls.Border -Property @{Child=$t.box; Background='#18181E'; BorderBrush='#2A2A33'; BorderThickness=1; CornerRadius=2; Padding=12; Margin='0,0,8,8'; Width=370}
  $list.Children.Add($t.card) | Out-Null
}

foreach ($cat in 'All','Mouse','Keyboard','Gaming','CPU','GPU','USB','Network','System','Services','Privacy','Cleanup') {
  $btn = New-Object Windows.Controls.Button -Property @{Content=$cat; Tag=$cat; Margin='0,0,0,2'; HorizontalContentAlignment='Left'; Background=$(if ($cat -eq 'All') {'#6D28D9'} else {'#15151A'})}
  $btn.Add_Click({ param($s) foreach ($n in $s.Parent.Children) { $n.Background = '#15151A' }; $s.Background = '#6D28D9'; foreach ($t in $Tweaks) { $t.card.Visibility = if ($s.Tag -eq 'All' -or $t.c -eq $s.Tag) {'Visible'} else {'Collapsed'} } })
  $nav.Children.Add($btn) | Out-Null
}

$w.FindName('Bar').Add_MouseLeftButtonDown({ $w.DragMove() })
$w.FindName('Close').Add_Click({ $w.Close() })
$w.FindName('Min').Add_Click({ $w.WindowState = 'Minimized' })
$w.FindName('Rec').Add_Click({ foreach ($t in $Tweaks) { $t.box.IsChecked = $Recommended -contains $t.n }; $status.Text = 'Recommended selected. Press Apply.' })
$w.FindName('None').Add_Click({ foreach ($t in $Tweaks) { $t.box.IsChecked = $false }; $status.Text = 'Cleared' })
$w.FindName('Apply').Add_Click({
  $sel = @($Tweaks | Where-Object { $_.box.IsChecked })
  if (-not $sel) { $status.Text = 'Select at least one tweak'; return }
  if ([Windows.MessageBox]::Show("Apply these tweaks?`n`n$($sel.n -join "`n")", '0x Panel', 'YesNo') -ne 'Yes') { return }
  $fail = @()
  foreach ($t in $sel) { try {
    if ($t.a) { & $t.a }
    else { foreach ($r in $t.r) { Set-Reg $r[0] $r[1] $r[2] $(if ($r[2] -is [int]) {'DWord'} else {'String'}) } }
  } catch { $fail += "$($t.n) ($($_.Exception.Message))" } }
  Update-Input
  $status.Text = if ($fail) { "Failed: $($fail -join ', ')" } else { 'Done. Restart your PC.' }
})

$w.FindName('Revert').Add_Click({
  try {
    foreach ($id in @($B.Keys | Where-Object { $_ -like '*|*' })) {
      $path,$name = $id.Split('|'); $o = $B[$id]
      if ($null -eq $o.v) { Remove-ItemProperty $path -Name $name -ErrorAction SilentlyContinue }
      else { New-ItemProperty $path -Name $name -Value $o.v -PropertyType $o.t -Force -ErrorAction Stop | Out-Null }
    }
    if ($B['usb']) { powercfg /setacvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 1; powercfg /setactive SCHEME_CURRENT }
    if ($B['power']) { powercfg /setactive $B['power'] }
    if ($B['plan']) { powercfg /delete $B['plan'] }
    Update-Input
    $B.Clear(); Remove-Item $bak -ErrorAction SilentlyContinue
    $status.Text = 'Reverted. Restart your PC.'
  } catch { $status.Text = "Revert error: $_" }
})
Add-Type -Namespace Native -Name T -MemberDefinition @'
[DllImport("ntdll.dll")] public static extern int NtQueryTimerResolution(out uint coarsest, out uint finest, out uint current);
[DllImport("ntdll.dll")] public static extern int NtSetTimerResolution(uint desired, bool set, out uint current);
[DllImport("kernel32.dll")] public static extern IntPtr GetCurrentProcess();
[DllImport("kernel32.dll")] public static extern bool SetProcessInformation(IntPtr p, int cls, uint[] info, int size);
'@
# Windows 11: keep the request active while the panel is minimized
[Native.T]::SetProcessInformation([Native.T]::GetCurrentProcess(), 4, [uint32[]](1,4,0), 12) | Out-Null
$res,$timer,$cur = 'Res','Timer','Cur' | ForEach-Object { $w.FindName($_) }
$script:active = 0
$timer.Add_Click({
  [uint32]$min=0; [uint32]$best=0; [uint32]$now=0
  if ($script:active) {
    [Native.T]::NtSetTimerResolution($script:active, $false, [ref]$now) | Out-Null
    $script:active = 0; $timer.Content = 'Enable timer'; $res.IsEnabled = $true
  } else {
    [Native.T]::NtQueryTimerResolution([ref]$min, [ref]$best, [ref]$now) | Out-Null
    $want = @($best, 5000, 10000)[$res.SelectedIndex]
    $want = [uint32][Math]::Max($want, $best)
    if ([Native.T]::NtSetTimerResolution($want, $true, [ref]$now) -eq 0) {
      $script:active = $want; $timer.Content = 'Disable timer'; $res.IsEnabled = $false
    } else { $status.Text = 'Timer request failed' }
  }
})
$clock = New-Object Windows.Threading.DispatcherTimer
$clock.Interval = [TimeSpan]::FromSeconds(1)
$clock.Add_Tick({
  [uint32]$min=0; [uint32]$best=0; [uint32]$now=0
  [Native.T]::NtQueryTimerResolution([ref]$min, [ref]$best, [ref]$now) | Out-Null
  $cur.Text = 'Current: {0:N3} ms' -f ($now / 10000)
})
$clock.Start()
$w.ShowDialog() | Out-Null
