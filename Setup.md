**RFLauncher_Server setup:**

Set your server IP in /config.json

Set your server IP in /Config702/LPServerInfo.dat

Copy your RF.exe launcher to /Launcher702/ (then run the .bat to generate newRF.cab)


**RFLauncher_Server firewall whitelist setup:**

By default Windows will create an 'allow all' or 'deny all' rule; we need to disable this for the whitelist functionality.

Run this command in PowerShell as admin:

>Set-NetFirewallProfile -Profile Domain,Private,Public -NotifyOnListen False

Go to Windows Defender firewall and delete the default rules for "ZoneServerUD_x64.exe" and "LoginServerSD.exe" - RFLauncher_Server will now manage this.

Whitelist access to the gameserver and login server is only temporarily granted after a user connects to our RFLauncher_Server.


**RFLauncher_Server client patch setup:**

Place any files you want the launcher to hash protect or update/replace in the /Download/ folder

Run the RFLauncher_Server once to automatically pack the files to .tmp and generate the PatchInfo.txt

Run "PatchInfo to PatchInfo_Z.bat" to generate the PatchInfo.z file (requires WinRAR installed)

Create a new incremental folder example, "Update703", and place your PatchInfo.z in that folder

Update the /config.json "PatchInfo" "Version": 703,

Then restart the RFLauncher_Server


**RFLauncher_Server client patch launcher setup:**

Create a new incremental folder example, "Launcher703", and place your updated RF.exe launcher in that folder (then run the .bat to generate newRF.cab)

Update the /config.json "MainLauncher" "Version": 703,

Then restart the RFLauncher_Server


**Additional Info:**

The RF client launcher sends specific requests in a specific order/timing.

RFLauncher_Server validates these requests before granting temporary client patching access and whitelisting the client IP for access to the loginserver and zoneserver.

A maximum of 2000 IPs can be whitelisted at any given time. When a user reconnects through the launcher, the existing whitelist duration is refreshed.

During a rule refresh, the original rule is deleted. This is intentional to disconnect multiboxers.

**Optional:**

You can change the default patch urls to act as a simple version check and take action if the wrong urls are requested, in the wrong order or wrong timing.

example;

update.dll > asd111.111

LPServerInfo.Dat > xQ7mP2vL.aaa