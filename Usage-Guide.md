# Server Monitor Usage

This script will automatically handle crashes/errors and auto-restart your server instances, even after recovering from a power loss.

After you complete the initial setup, no action is needed on your part.

## Binary (.exe) Info
For the time being, there will be no .exe release.

If you'd like, you can compile it yourself (the code is meant to be script- and binary-friendly) using a tool like PS2EXE.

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

<img width="436" height="605" alt="{B4702993-4341-4B16-8B83-BC1ABAE7A1CB}" src="https://github.com/user-attachments/assets/1ef6826e-cc3c-406d-92e6-0ad0b15d3e5b" />

Close any old instances (make sure nobody's using them!) and allow the monitor to relaunch them to use your new settings.

> [!NOTE]
> By default, the monitor will check for updates on startup.
><br>If you run this script as a script (.ps1), it will look for a newer .ps1 in releases.
><br>If you run this script as a binary (.exe), it will look for a newer .exe instead.

<img width="317" height="267" alt="{29B4ACCE-F211-48D0-A0F6-23854EA6B584}" src="https://github.com/user-attachments/assets/0f91a8af-ba24-4fa1-80aa-386936884bf1" />

If you can't see the gameserver and API ports on the instance line, (see above) simply close the affected instances and allow the monitor to restart them.