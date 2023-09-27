
# Cumination: Debug Logging and Uploading

Debug logs are an essential tool for diagnosing issues with Kodi and its add-ons. This guide will walk you through two methods of enabling and sharing these logs for Cumination.

Kodi Logfile Uploader simplifies the process of sharing debug logs. When run, it uploads the current Kodi log to a public server, generating a URL for users to share. While this tool is invaluable for troubleshooting, please ensure to review your logs for sensitive information before sharing.

## Method 1: Using Cumination Add-on (Recommended)

### 1. Enabling Debug Logging

1. Open the context menu for the Cumination add-on.
2. Navigate to "Settings".
3. Under the "Advanced" tab, find and select "Toggle Kodi Debug Log on or Off". This will enable or disable the debug log as needed.
4. Restart Kodi (Important)
5. Go into Cumination and open the site (wait for the error message) to re-create the error
6. Come out of cumination
7. Disable Debug logging
8. launch Kodi Logfile uploader and upload your log providing a URL that you can add to the bug report.

### 2. Using Kodi Logfile Uploader from Cumination

1. Still in the Cumination settings, under the "Advanced" tab, find and select "Start Kodi Logfile Uploader".
2. If the Kodi Logfile Uploader isn't installed, Cumination will handle the installation for you.
3. The add-on will then run, uploading your log and providing a URL that you can add to the bug report.



## Method 2: Using Kodi Settings and Kodi Logfile Uploader Add-on

### 1. Enabling Debug Logging

1. Start Kodi and navigate to the home screen.
2. Click on the "Settings" (gear) icon.
3. Head over to "System settings".
4. Adjust the setting level at the bottom left to "Advanced" or "Expert".
5. Access "Logging" and then enable "Enable debug logging".

### 2. Installing and Using Kodi Logfile Uploader

1. From the Kodi home screen, select "Add-ons".
2. Click on the package icon (open box) at the top left.
3. Choose "Install from repository".
4. Navigate to the Kodi Add-on Repository > Program add-ons.
5. Find "Kodi Logfile Uploader" and install it.
6. Once installed, run the "Kodi Logfile Uploader" add-on.
7. The add-on will upload your log and provide a URL. Share this URL when seeking help or reporting issues.


## Advanced Users: Log File Locations

Based on your operating system, the Kodi debug logs can be found at:

- **Windows**: `C:\Users\<username>\AppData\Roaming\Kodi\kodi.log`
- **Linux**: `~/.kodi/kodi.log`
- **Mac**: `/Users/<username>/Library/Application Support/Kodi/kodi.log`
- **Android**: `Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log`

## More information

- [Kodi Wiki on Debug Log Files](https://kodi.wiki/view/Log_file)
- [Kodi Logfile Uploader Page](https://kodi.wiki/view/Add-on:Kodi_Logfile_Uploader)
