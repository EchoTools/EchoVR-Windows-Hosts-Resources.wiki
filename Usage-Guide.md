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


# Server Stat Tracker Usage

The Stat Tracker will integrate automatically with the server monitor, if installed. Just click on its option in the system tray to install or run it.

> [!NOTE]
> If you're running the .ps1 version of the monitor, it will look for a .py version of the stat tracker. Vice versa for binaries.
><br>The .ps1 monitor will automatically install python 3.13 and the required libraries after downloading the stat tracker.

If it's your first time using the stat tracker, click the "Import Log Data" button to parse your server's logs.

Everything in `\_local\r14logs` and `\_local\r14logs\old` will be imported.

As of version 2.1.1, the 'Players Served' metric is counting unique players within the selected timeframe.

<img width="1226" height="754" alt="{DCFA73E8-DAD0-4620-AADC-3A7AC6F8823B}" src="https://github.com/user-attachments/assets/26d222b5-02f1-45d2-8fcd-772d1e5cc024" />

