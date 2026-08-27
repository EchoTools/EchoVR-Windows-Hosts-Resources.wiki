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

## Settings Guide

Here's a breakdown of all settings available in the Config GUI.

### Server Settings

**Any changes made to this tab will automatically queue a soft restart for all active instances.**
<br>If you have API access disabled, you will need to restart your instances manually.

- `Number of Instances`: The number of game servers you want to run.
- `Threads per Instance`: Controls the maximum number of CPU threads each instance is allowed to run.
  - Controls the `-numtaskthreads` launch flag. It's usually best to leave this alone.
- `Server Timestep`: Sets the server's tick rate, or the frequency at which it handles game events. 
  - 180Hz is required for hosting competitive matches and will use more resources.
  - `Dynamic` just removes the timestep flags from the launch arguments. This lets each instance pick its timestep automatically.
- `Additional Args`: You can add additional launch arguments here, and the monitor will use them when spawning new instances.
- `Enable EchoVR API`: Enables the Echo API in the game's settings files.
- Instance Kill Conditions
   - `Wait for Crash`: Adds `-exitonerror` to the launch arguments, which will kill processes that error/get stuck. 
      - **This should be used unless you know what you're doing.**
   - `Check logs for errors`: Manually parses the log files of each active instance for errors. Does not append `-exitonerror` to the launch arguments.
- `Port Mapping`: When set to `Automatic`, the monitor will increment Session/API ports starting from the value entered in the field (formerly `Base Port`).
   - When set to `Manual`, you must open the `Configure Ports` menu to set your ports manually.
- `Guild Restriction`: Optional, auto-populates if entered in the setup program. Controls which VRCE guilds are allowed to use your server.
   - Enter discord server IDs for the guild(s) you want to host for. For all guilds, leave this field blank. Separate multiple IDs with commas.

### Monitor Settings

These settings only affect the server monitor itself and do not require instances to restart.

- `Monitor Update Frequency`: How often (every X seconds) the monitor will update. This is used for things like API polling and spawning new instances.
- `Start with Windows`: When checked, creates a shortcut to launch the monitor in the startup folder. When unchecked, it deletes the shortcut.
- `Auto-Archive Logs`: When checked, automatically moves and compresses inactive server logs to `\_local\r14logs\old\` and groups them by week.
  - Click `Archive Now` to run the archiving operation manually.
- `Purge Old Logs`: When checked, follows the cadence selected in the dropdown to determine when to delete old logs. Use when disk space is a concern.
  - Click `Purge Now` to run the purging operation manually.
- `Check Updates`: When checked, follows the cadence selected in the dropdown to automatically check for updates from GitHub.
  - Check for updates manually with the button in the `About` tab.
- `Allow Monitor to use EchoVR API`: When checked, allows the monitor to access the EchoVR API on your active instances.
  - Uncheck if you need to ensure nothing is polling the API for your own purposes.
  - When unchecked, the `Lobby Info` and `Player Count` telemetry options (as well as Soft Shutdowns) will be disabled.
- `Idle Time until Auto-Restart`: When checked, the time entered (in minutes) will act as a threshold for idle time of an instance before it gets queued for a restart.
   - A session transitioning back to Idle will reset that instance's timer.
   - This is disabled by default to reduce excess load, but you can enable it if you're noticing your servers aren't really getting used during peak times.
- `Monitor Event Logging`: When checked, creates monitor-level event logs in `\dashboard\logs\`.
- `Telemetry Visibility`: You can use the checkboxes in each column to customize the information shown in instance window titles and the system tray.
- `Enable Touch-Friendly Interface`: Increases the size of buttons to make things easier to press.