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

<img width="320" height="330" alt="{05773750-28FD-4D72-AFCE-70CF1924AA60}" src="https://github.com/user-attachments/assets/117fb980-f557-4970-a0d3-ea49f92f3aac" />

# Server Stat Tracker Usage

The Stat Tracker will integrate automatically with the server monitor, if installed. Just click on its option in the system tray to install or run it.

> [!NOTE]
> If you're running the .ps1 version of the monitor, it will only look for a .py version of the stat tracker. Vice versa for binaries.
><br>The .py version requires you to have python installed, in addition to the customtkinter, requests, and matplotlib libraries.

If it's your first time using the stat tracker, click the "Import Log Data" button to parse your server's logs.

Everything in `\_local\r14logs` and `\_local\r14logs\old` will be imported.

The 'Players Served' count is not unique players (yet); it's counting the number of times any player joined any session on your server.

<img width="1200" height="550" alt="{AD2DDFD6-7785-4714-AC6B-B0AEACFBE762}" src="https://github.com/user-attachments/assets/05c234f6-2062-415e-ba3b-3e45c332987a" />
