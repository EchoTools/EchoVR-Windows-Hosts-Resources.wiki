# Server Monitor Usage Guide

This script will automatically handle crashes/errors and auto-restart your server instances when necessary.

> [!TIP]
> Before starting, allow script execution by running `Set-ExecutionPolicy Bypass` in an admin terminal.

To get started, open a terminal and type `pwsh C:\path\to\script\ready-at-dawn-echo-arena\EchoVR-Server-Monitor.ps1`.

Right-click the system tray icon to open the menu. Click on `Edit Monitor Configuration` to set your number of server instances, startup arguments, timestep, and more.

> [!NOTE]
> By default, the monitor will check for updates on startup.
><br>If you run this script as a powershell (.ps1) file, it will look for a newer .ps1 file in the releases tab.
><br>If you run this script as a binary (.exe), it will look for a newer .exe file instead.

Once you've run the script once, you can get rid of the empty terminal window by simply restarting your PC. It will create a startup shortcut for you by default.

For the time being, there will be no .exe release. Sit tight!

<img width="249" height="162" alt="{576323F5-C611-4566-9BE7-061C4F415E58}" src="https://github.com/user-attachments/assets/dd4a59ad-9085-41ca-9453-114e31744c32" />