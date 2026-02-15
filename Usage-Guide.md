# Server Monitor Usage Guide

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

<img width="254" height="260" alt="{0BC0D2C3-249D-4C6B-9908-9C5EC5C2C93D}" src="https://github.com/user-attachments/assets/64d60f16-9a87-4d3d-9c24-8c70a3e09406" />

# Server Stat Tracker Usage Guide

The Stat Tracker will integrate automatically with the server monitor, if installed. Just click on its option in the system tray to install or run it.

> [!NOTE]
> If you're running the .ps1 version of the monitor, it will only look for a .py version of the stat tracker.
><br>The .py version requires you to have python installed (duh) in addition to the customtkinter, requests, and matplotlib libraries installed.

If it's your first time using the stat tracker, click the "Import Log Data" button to parse your server's logs.

Everything in `\_local\r14logs` and `\_local\r14logs\old` will be imported.