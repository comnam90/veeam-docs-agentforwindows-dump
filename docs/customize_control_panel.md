---
title: "Customizing Veeam Agent Control Panel"
product: "agentforwindows"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/agentforwindows/userguide/customize_control_panel.html"
last_updated: "2026"
product_version: "13.1.0.544"
---

# Customizing Veeam Agent Control Panel


You can customize the appearance and behavior of the Veeam Agent for Microsoft Windows control panel that runs on your computer. For example, you can match the Veeam Agent for Microsoft Windows branding to your company brand, or hide specific interface elements.

You apply customization settings by placing branding files and a configuration file in a dedicated folder on your computer and restarting the Veeam Agent for Microsoft Windows tray application to apply the settings.

To apply customization settings:

1. On your computer, navigate to the C:\ProgramData\Veeam\EndpointBranding\ folder.
2. To replace the tray icon, place a 16×16 ICO file named TrayLogo.ico in the folder. The tray icon is static — the backup activity animation is not applied to custom icons.
3. To replace the control panel logo icon, place a 20×20 PNG file named MainWindowLogo.png in the folder.
4. To customize the accent color and control panel settings, copy the Config.template.xml file to Config.xml in the same folder and set the following attributes on the BrandingConfiguration element:

* [Optional] Specify the accent color for the Veeam Agent for Microsoft Windows control panel. To do this, set the AccentColorCode value to the color code in hexadecimal format, for example "#1F6AFF". If you leave the value empty, Veeam Agent for Microsoft Windows uses the default product color.
* [Optional] Specify custom text to display in the header of the Veeam Agent for Microsoft Windows control panel. To do this, set the MainWindowHeaderText value to the necessary text. The text can contain up to 16 characters. If you leave the value empty, Veeam Agent for Microsoft Windows uses the default text.
* [Optional] Specify a custom URL for the Online Help link on the Support tab of the Veeam Agent for Microsoft Windows control panel. To do this, set the CustomHelpCenterLink value to the necessary URL. If you leave the value empty, Veeam Agent for Microsoft Windows uses the default URL.
* Set the HideManualBackupRuns value to "True" if you want to hide the Backup Now button and other manual backup controls in the Veeam Agent for Microsoft Windows control panel. The default value is "False".
* Set the HideAboutTab value to "True" if you want to hide the About tab in the Veeam Agent for Microsoft Windows control panel. The default value is "False".
* Set the HideSupportTab value to "True" if you want to hide the Support tab in the Veeam Agent for Microsoft Windows control panel. The default value is "False".
* Set the HideTrayApp value to "True" if you want to hide the Veeam Agent for Microsoft Windows tray icon in the notification area. The default value is "False".

Do not modify the Version attribute.

1. Restart the Veeam Agent for Microsoft Windows tray application. To do this, exit the tray application, and then run Veeam Agent for Microsoft Windows from the Windows Start menu.

|  |
| --- |
| <!--   Veeam Agent for Windows branding configuration template.   Copy this file to 'C:\ProgramData\Veeam\EndpointBranding\Config.xml' to apply custom branding.     Logo files (optional):     C:\ProgramData\Veeam\EndpointBranding\MainWindowLogo.png - Main window logo (PNG, 20x20 px).     C:\ProgramData\Veeam\EndpointBranding\TrayLogo.ico - System tray icon (ICO, 16x16 px)     Version                                Configuration format version. Do not modify this setting.   AccentColorCode                      Accent color in hexadecimal format, for example "#1F6AFF". Leave empty to use the default product color.   HideManualBackupRuns           Backup controls. Set to "True" to hide manual backup actions, such as "Backup Now". Default: "False".   HideAboutTab                       About page in the control panel. Set to "True" to hide the About tab. Default: "False".   HideSupportTab                     Support page in the control panel. Set to "True" to hide the Support tab. Default: "False".   HideTrayApp                        Tray application in the notification area. Set to "True" to hide the system tray application. Default: "False".   CustomHelpCenterLink           Custom URL for the Help Center link. Leave empty to use the default URL.   MainWindowHeaderText           Custom text displayed in the main window header (up to 16 characters). Leave empty to use the default text. --> <BrandingConfiguration Version="1" AccentColorCode="#1F6AFF" HideManualBackupRuns="True" HideAboutTab="False" HideSupportTab="False" HideTrayApp="False" CustomHelpCenterLink="https://helpcenter.example.com" MainWindowHeaderText="Company Backup" /> |

To reset customization settings:

1. On your computer, navigate to the C:\ProgramData\Veeam\EndpointBranding\ folder.
2. Rename or remove the Config.xml file and remove all custom ICO and PNG files.
3. Restart the Veeam Agent for Microsoft Windows tray application.

Page updated 2026-07-28

