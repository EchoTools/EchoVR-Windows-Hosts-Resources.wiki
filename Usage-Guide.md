# Server Monitor Usage

This script will automatically handle crashes/errors and auto-restart your server instances, even after recovering from a power loss.

After you complete the initial setup, no action is needed on your part. If you used the python script to set up your server, there's no need to configure anything.

## Binary (.exe) Info
For the time being, there will be no .exe release.

If you'd like to compile it yourself, see the wiki page on [compiling scripts](https://github.com/EchoTools/EchoVR-Windows-Hosts-Resources/wiki/Setup-Guide#compiling-scripts).

## Script (.ps1) Info

> [!TIP]
> Before starting, allow script execution by running `Set-ExecutionPolicy Bypass` in an admin powershell terminal.
>
> If you used the setup program and selected the .ps1 to download, it will have done this for you already.

If you aren't sure whether you have PowerShell 7 installed, the script will grab it for you.
<br>Simply `right click > Run with Powershell` to get started.

Once you have PS7 installed, launch the monitor by creating a batch file with the following line:
<br>_(If you used the setup program, it will have done this for you already)_
```
start /min pwsh -windowstyle hidden -file C:\path\to\script\ready-at-dawn-echo-arena\EchoVR-Server-Monitor.ps1
```

## General Usage

Right-click the system tray icon to open the menu. Click on `Edit Monitor Configuration` to set your number of server instances, startup arguments, timestep, and more.

Close any old instances (make sure nobody's using them!) and allow the monitor to relaunch them to use your new settings.

> [!NOTE]
> By default, the monitor will check for updates on startup, and daily at midnight (local time).
><br>If you run this script as a script (.ps1), it will look for a newer .ps1 in releases.
><br>If you run this script as a binary (.exe), it will look for a newer .exe instead.

<img width="451" height="274" alt="image" src="https://github.com/user-attachments/assets/f3145d3c-0358-47a6-84d0-52e91a32d79c" />

If you can't see the gameserver and API ports on the instance line, simply close the affected instances and allow the monitor to restart them.