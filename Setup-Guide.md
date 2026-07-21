# Windows Server Host Setup

The server setup python program will offer a much more streamlined setup experience. 
<br>If you don't want to (or can't) use it, you can follow this guide to achieve the same result.

> [!TIP]
> This guide assumes you've played Echo before, and installed on your new machine via [Mia's Installer](https://github.com/marshmallow-mia/Echo-VR-Installer/releases).

1. On your usual client machine (different from your intended server machine), navigate to:
<br>`C:\Program Files\Oculus\Software\Software\ready-at-dawn-echo-arena\_local\config.json` (for PC), OR
<br>`/sdcard/Android/data/com.readyatdawn.r15/files/_local/config.json` (for Quest, create it if it doesn't exist already).
<br>Replace the contents of the config file with the following, and update it with your own information:
```
{
    "apiservice_host":  "http://g.echovrce.com:80/api",
    "configservice_host":  "ws://g.echovrce.com:80/config",
    "loginservice_host":  "ws://g.echovrce.com:80/login?discordid=YOURDISCORDID&password=YOURPASSWORD",
    "matchingservice_host":  "ws://g.echovrce.com:80/matching",
    "serverdb_host":  "ws://g.echovrce.com:80/serverdb?discordid=YOURDISCORDID&password=YOURPASSWORD",
    "transactionservice_host":  "ws://g.echovrce.com:80/transaction",
    "publisher_lock":  "echovrce"
}
```

> [!WARNING]
> The password used in your config file should not be any password you typically use.

2. Set your server machine's connection to a private network in Settings > Network & Internet > Properties > Private Network
3. Give your server machine a static IP on your local network. (e.g., 192.168.1.100, 10.0.0.100, etc.)

> [!TIP]
> Check if your IP address is behind a CGNAT. (See google/chatgpt for details)
> <br>If you are behind a CGNAT, skip the port forwarding step, but have a domain/tunnel service ready to connect. (playit.gg, cloudflare, tailscale, etc.)

4. Forward ports 6792-6793 TCP/UDP to your server machine. For each additional gameserver you want to run, increase the max value by 2.
<br>(e.g., for 3 servers, forward 6792-6797)
5. Download the updated server files from the code tab (misc/gunpatch.zip, dll/pnsradgameserver.dll, dll/dbgcore.dll) onto your server machine.
6. Copy the new `config.json` file you used to log in on your regular client machine to the PC config location on your server machine.

> [!NOTE]
> If you were given a specific region ID to use, add `&regions=REGION` to the end of the `serverdb_host` line of the config file. Otherwise, you can leave it out.
> <br>If you are hosting behind a domain or tunnel service (cloudflare, noip, playit, etc.), add `&serveraddr=IP:PORT` to the end of the `serverdb_host` line. Replace the `IP` and `PORT` values with the external IP and port of your domain/tunnel.

7. Extract the contents of `gunpatch.zip` to `\...\ready_at_dawn_echo_arena\` and run `patch.bat`.
8. Put `dbgcore.dll` and `pnsradgameserver.dll` in the `\...\ready_at_dawn_echo_arena\bin\win10\` directory. Replace duplicate files.
9. Download the [server monitor](https://github.com/EchoTools/EchoVR-Windows-Hosts-Resources/releases/latest) to handle auto-start, updates, and more.

> [!NOTE]
> Ensure your router is not blocking P2P traffic to the server. This is especially necessary for hosts with UniFi hardware.

# Compiling Scripts

If you don't want to wait for the binary releases of any of the tools here, you can easily compile them yourself.

## Compiling The Setup Program

1. Install the latest version of Python from either the Windows Store or the [Python Website](https://www.python.org/downloads/).
2. Open a new terminal and install the required packages with the following command:
```
python -m pip install pyinstaller customtkinter requests packaging
```
3. Then, compile the script to a .exe with PyInstaller like so:
```
python -m PyInstaller --noconsole --onefile --name "EchoVR-Server-Setup" "C:\path\to\EchoVR-Server-Setup.py"
```
4. The PyInstaller log will tell you where to find your .exe. Place it in the echo folder and run it to begin setup.

## Compiling The Monitor

> [!IMPORTANT]
> If you use the binary version of the monitor, it will ONLY look for new binary versions when checking for updates.

1. In an admin PowerShell terminal, first ensure that you've enabled script execution:
```
Set-ExecutionPolicy Bypass
```
2. Install PS2EXE:
```
Install-Module -name ps2exe
```
3. Compile the .ps1 with the following command:
```
Invoke-ps2exe "C:\path\to\EchoVR-Server-Monitor.ps1" "C:\path\to\desired\output\EchoVR-Server-Monitor.exe" -noconsole -nooutput
```
4. Place the binary in your echo folder and run.

# Information for TinyW10/W11

Information courtesy of @pinched_nerve!

- If installing python to compile the setup program, first download the .msix from the [python website](https://www.python.org/downloads/release/python-31312/).
  - Then, install it using an admin powershell with the following command: ```Add-AppxPackage -Path "C:\path\to\yourfile.msix"```
  - Then use the GUI to finish the install and add it to the system PATH. From there, you can follow the remaining instructions in the guide for compiling the script.