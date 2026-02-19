# Server Monitor Usage

This script will automatically handle crashes/errors and auto-restart your server instances, even after recovering from a power loss.

After you complete the initial setup, no action is needed on your part.

## Binary (.exe) Version Usage
For the time being, there will be no .exe release. Sit tight!

## Script (.ps1) Version Usage

> [!TIP]
> Before starting, allow script execution by running `Set-ExecutionPolicy Bypass` in an admin powershell terminal.
>
> If you configured your server using the setup program and selected the .ps1 to download, it will have done this for you already.

If you aren't sure whether you have PowerShell 7 installed, the script will grab it for you.
<br>Simply `right click > Run with Powershell` to get started.

Once you have PS7 installed, launch the monitor by creating a batch file with the following line:
<br>_(If you configured your server with the setup program, it will have done this for you already)_
```
start /min pwsh -windowstyle hidden -file C:\path\to\script\ready-at-dawn-echo-arena\EchoVR-Server-Monitor.ps1
```

Right-click the system tray icon to open the menu. Click on `Edit Monitor Configuration` to set your number of server instances, startup arguments, timestep, and more.

Close any old instances (make sure nobody's using them!) and allow the monitor to relaunch them to use your new settings.

> [!NOTE]
> By default, the monitor will check for updates on startup.
><br>If you run this script as a powershell (.ps1) file, it will look for a newer .ps1 file in the releases tab.
><br>If you run this script as a binary (.exe), it will look for a newer .exe file instead.

<img width="269" height="272" alt="{C1ABC0C0-9E05-45DB-BAFF-098301D13004}" src="https://github.com/user-attachments/assets/7fda6404-37e0-4b17-a1da-20990e5eda0c" />