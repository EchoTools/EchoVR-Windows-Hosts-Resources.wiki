# Server Monitor Usage

This script will automatically handle crashes/errors and auto-restart your server instances when necessary.

> [!TIP]
> Before starting, allow script execution by running `Set-ExecutionPolicy Bypass` in an admin powershell terminal.

If you aren't sure you have PowerShell 7 installed, simply `right click > Run with Powershell` to get started.

If you have PS7 installed, launch the monitor by creating a batch file with the following line:
<br>`start /min pwsh -windowstyle hidden -file C:\path\to\script\ready-at-dawn-echo-arena\EchoVR-Server-Monitor.ps1`

Right-click the system tray icon to open the menu. Click on `Edit Monitor Configuration` to set your number of server instances, startup arguments, timestep, and more.

Close any old instances (make sure nobody's using them!) and allow the monitor to relaunch them to use your new settings.

> [!NOTE]
> By default, the monitor will check for updates on startup.
><br>If you run this script as a powershell (.ps1) file, it will look for a newer .ps1 file in the releases tab.
><br>If you run this script as a binary (.exe), it will look for a newer .exe file instead.

For the time being, there will be no .exe release. Sit tight!

<img width="269" height="259" alt="{1F8ADAD3-C230-4D9F-8FF3-C0903FBE1F5D}" src="https://github.com/user-attachments/assets/92cdb91a-568b-4cb0-80cd-4932219f8879" />