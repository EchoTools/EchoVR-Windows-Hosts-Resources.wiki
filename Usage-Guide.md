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

To get started, Right Click on EchoVR-Server-Monitor.ps1 and click `Run with Powershell`. You will only need to do this once.

## General Usage

Right-click the system tray icon to open the menu. Click on `Configure Settings` to set your number of server instances, startup arguments, ports, and more.

If you have API access enabled (on by default), it will automatically queue a restart when necessary for any active instances to use your new settings. Instances will only restart after all players have left.

> [!NOTE]
> By default, the monitor will check for updates on startup, and daily at midnight (local time).
><br>If you run this script as a script (.ps1), it will look for a newer .ps1 in releases.
><br>If you run this script as a binary (.exe), it will look for a newer .exe instead.

As long as the `Pause Server Spawning` option is unchecked, instances that are queued for a soft shutdown will be automatically restarted.

<img width="625" height="290" alt="{D25CE603-5D28-4817-BCE9-DDCF010A95AA}" src="https://github.com/user-attachments/assets/2daf58c2-ece7-459f-9fd1-67653aa3532e" />