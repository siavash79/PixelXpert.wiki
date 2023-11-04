Here we will try to explain every bit of the settings in the PixelXpert xposed module. In case of interest, do not hesitate to use search bar to navigate through the PixelXpert module.

# HOMEPAGE MENUS

## 1. STATUSBAR
### Double-tap to sleep
`After enabling, double tap on statusbar will turn off display`
### Status bar clock customization
#### Clock position
`Left - default clock position. Center - moves clock to center of statusbar. Right - moves clock to the right of the statusbar`
#### AM/PM Style
`Options to hide the AM/PM, make it visible as big as the clock font, or make it visible only 70% as big as the clock font.`
#### Show seconds
`Hide or show seconds in statusbar clock`
#### Show day of the week with clock
`Shows date after/before clock at 100%/70% of the font of the clock`
#### Advanced
`Overrides changes in Show day of the week option`
#### Custom text before clock
`using the description viewed in device, arrange the date option to be shown before clock`
#### Smaller Size (70%)
`Decrease the size of custom text before clock`
#### Custom text after clock
`Using the description viewed in device, arrange the date option to be shown after clock`
#### Smaller Size (70%)
`Decrease the size of custom text after clock`
#### Make it colorful
`Enables different colors for text before/after clock and also of the clock itself.`
### Battery bar settings
#### Enable Battery Bar
`Enables viewing battery level shown as a bar at the top part of the statusbar`
#### Only during charging
`Shows battery bar only while charging device`
#### At bottom of statusbar
`Shows battery bar at the bottom of statusbar, instead of its default position - on top of statusbar`
#### Make it colorful
`Shows colorful battery bar`
#### Bar opacity
`Changes battery bar opacity`
#### Bar thickness
`Adjusts thickness of battery bar`
#### Center Aligned
`Advances battery bar from center instead of its default configuration - from left of statusbar`
#### Indicate charging
`Changes battery bar color to green when charging`
#### Indicate fast charging
`Changes battery bar color to purple when fast charging`
#### Warning level range
`Adjusts warning level range of battery bar color to view warning and critical charge percentages`
#### Shade colors between this range
`Shows shade of colors on battery bar`
#### Critical/Warning level color
`Color Picker to choose colors for critical and warning battery levels on battery bar`
### Battery Icon Settings
#### Choose a battery style
`Choose between hiding or viewing the battery icon in statusbar as default, circle, dashed circle and filled circle types.`
#### Battery icon size
`Changes the size of the battery icon in statusbar.`
#### Show battery percentage (only for Circle and Dashed circle options)
`Shows battery percentage inside of the circle`
#### Indicate charging (only for Filled battery option)
`Shows different color when charging`
#### Indicate fast charging (only for Filled, Circle and Dashed circle options)
`Shows different color for fast charging (vs normal or usb/slow charging)`
#### Fast charging color (if Indicate fast charging option is enabled)
`Changes the color of the battery circle and lightning icon inside`
#### Make it colorful
`Changes the color of the battery circle according to the Warning level range indicated at the bottom of the page`
#### Opacity
`Changes opacity of the battery circle`
#### Warning level range
`Slider to adjust the start of critical and warning levels for battery circle to change colors if such options are enabled`
#### Shade colors between this range
`Doesn't change color of the circle battery drastically, but gradually, depending on the level of battery`
#### Critical/Warning level color
`Color Picker to choose colors for critical and warning battery levels on battery icon`
### Statusbar height
`A slider to adjust statusbar height. Usable if you need multi-row statusbar with a device that doesn't come with large statusbar by default`
### Maximum number of notification icons (Leave blank for Default)
`Changes the amount of notification icons visible at left side of the statusbar.`
### Statusbar Padding
`Changes the padding at the left and right side of the statusbar`
### Combined Signal icons
`Combines WIFI and data icons to one icon that is currently active, i.e. shows WIFI when connected to both WIFI & Data, shows data when connected to only data`
### Hide mobile roaming indicators
`Hides roaming icon (R) from mobile data icon on statusbar when you are Roaming.`
### Show VoLTE icon when available
`Shows VoLTE icon if your operator allows it`
### Show VoWiFi icon when available
`Shows VoWiFi icon if your operator allows it`
### Hide privacy indicators
`Hides indicators for mic/camera usage at the right-most region of the statusbar`
### LTE/4G Icon
`Changes the default behavior of showing LTE/4G icon on mobile signal part in statusbar (reboot UI required for applying)`
### Multi-row system icons
`Enables showing double lined statusbar (a.k.a. dual statusbar mod (DSB)) on right side of statusbar for system icons. For phones that dont have onscreen front camera, the height of the statusbar must be increased to accommodate the two lines of icons. For phones that have onscreen front camera (e.g. pixel 5/6/7), it is not required.`
### Icon placement method (requires Multi-row system icons)
`The way the icons are placed in the dual statusbar. Sort in a grid - will arrange spaces per icon that will be placed both on top and bottom of DSB. Fit maximum items - will arrange them as snuggly as possible to make space for more icons.`
### Multi-row notification icons
`Enables showing double lined statusbar (a.k.a. dual statusbar mod (DSB)) on left side of statusbar for notification icons and clock. For phones that dont have onscreen front camera, the height of the statusbar must be increased to accommodate the two lines of icons. For phones that have onscreen front camera (e.g. pixel 5/6/7), it is not required. When enabled, clock text will move to top line and notification icons will move to bottom line.`
### Enable Network monitor
`Shows internet speed (download/upload) on the statusbar`
### Monitor Position (if Network Monitor is Enabled)
`Where the internet speed will be shown. Far left - at the left-most region (even before default clock position). Far left-Above notifications - If clock position is selected as "Left-Above notifications", then internet speed meter will also be shown at the top part of the notification icons in DSB mod. Mid-left - at the mid-left region (position can be adjustable with "Fine-tune center area" slider). Mid-right - at the mid-right region (position can be adjustable with "Fine-tune center area" slider).`
### Network monitor settings (if Network Monitor is Enabled)
#### Monitor style
`Choose to have download & upload speeds together separated, download & upload speed together, download speed only, upload speed only.`
#### Download speed on top 
`Select to have download speed on top (disable - bottom)`
#### Show traffic direction icons
`Shows up/down icons depending on download/upload`
#### Refresh interval
`Interval of internet speed meter refresh`
#### Auto-hide threshold
`Hide the internet speed meter icon if internet traffic is less than given kBs (select 0 to never hide it)`
#### Make it colorful
`Select different colors for download and upload speed numbers`

## 2. QUICK SETTINGS PANEL
### Vibrate on QS tile tap
`Enables vibrator when you tap QS toggle. It requires having "Touch Feedback" option enabled in "Vibration & Haptics" menu.`
### Volume tile unmute value
`The selected volume value will be applied automatically when you tap on Volume tile in QS settings to unmute after being mute.`
### Brightness-leveled Flashlight tile
`Changes flashlight tile in QS settings to an adjustable toggle that you can swipe through (horizontally) to adjust the level of flashlight (both in turned on and turned off stages of tile)`
### Apply flashlight level globally (requires Brightness-leveled Flashlight tile)
`Applies flashlight level not only for QS toggle but also for other apps`
### Invert QR-Scan Tile color
`Changes QR-Scan tile from enabled tile to disabled tile (is not required after February sec patch update firmware, as Google fixed the QS tile icon)`
### Move tile icons to the top
`Moves icons of QS to top part of QS icon by making possible to squeeze in more text of quick settings.`
### Quick settings tile count settings (separate for portrait and landscape orientation)
#### Number of QS rows
`Changes rows of QS in expanded quick settings`
#### Number of QS columns
`Changes  columns of QS in both expanded quick settings and quick quick settings.`
#### Maximum tiles in Quick QS (max 2 rows)
`Changes  maximum amount of tiles in quick quick settings.`
### QS Tile label size
`Changes the text size of QS Tile label`
### QS Tile label summary size
`Changes the text size of QS Tile summary (below QS Tile label)`
### Modify build text number in QS panel
`Enable modification of build text number that is visible in the bottom right part of the QS Panel`
### Enter custom text (requires Modify build text number in QS panel)
`Input a custom text to be displayed instead. See provided instructions to get an idea of what you can have in there.`
### Hide brightness slider from Quick Settings
`Hides the brightness slider from QS screen (and QQS) altogether`
### Show brightness slider on QQS panel
`Copies the brightness slider of QS panel to QQS as well`
### Move brightness slider to the bottom
`Moves brightness slider to below QS icons AND above notifications`
### Quick QS pull-down from statusbar
`Enables direct QS pulldown from statusbar (normally it shows QQS + notifications, and in second swipe it shows QS panel)`
### Quick pull-down width (requires "Quick QS pull-down from statusbar")
`Select the radius which will enable quick QS pull-down in statusbar (choose 100% to enable quick QS pull-down always)`
### Quick pull-down side  (requires "Quick QS pull-down from statusbar")
`From which side the radius is calculated`
### Enable network monitor
`Enables internet speed on QS panel (not compatible with phones that have front camera in the middle, like pixel 6/7)`
### Network Monitor settings  (requires "Enable network monitor")
#### Monitor style
`Choose to have download & upload speeds together separated, download & upload speed together, download speed only, upload speed only.`
#### Download speed on top 
`Select to have download speed on top (disable - bottom)`
#### Refresh interval
`Interval of internet speed meter refresh`
#### Auto-hide threshold
`Hide the internet speed meter icon if internet traffic is less than given kBs (select 0 to never hide it)`
#### Make it colorful
`Select different colors for download and upload speed numbers`

## 3. THEMING
### Apply Light QS Panel when using light theme
`Changes quick settings background to same color that you have in light theme with monet, instead of dark gray background on stock pixel firmware.`
### Enable Light/Dark theme on Power Menu
`Colors power menu according to theme.`

## 4. LOCKSCREEN
### Double-tap to sleep
`Enables DT2S option on lockscreen`
### Enable double-tap for lockscreen torch
`Double tap (tap once then long press) on lockscreen to enable flashlight`
### Remove background circle from under-display fingerprint
`Removes background from UDFPS`
### Disable the unlock hint animation
`Removes the animation of unlock hint from lockscreen`
### Remove user avatar (multi-user mode)
`Removes the user avatar from lockscreen when multi-user mode is enabled`
### Keyguard wallpaper dim
`Dims the wallpaper brightness to a selected value on lockscreen`
### Show security input on device wake
`Instead of showing standard lockscreen with notifications and clock, directly goes to pin/password/pattern screen`
### Shuffle pin
`Shuffles pin numbers so that intruders cannot see your pin`
### Easy Unlock (Pin/Password)
`Unlocks device once correct pin/password is entered without requiring pressing the "->" button (first attempt will fail because it is reading the pin/password length to know when to unlock device)`
### Charging information on lockscreen
`Shows percentage, rapid/standard charging, when device will be fully charged, wattage/voltage/ampere of charging and battery temperature (°C).`
### Don't show "Customize Lock Screen" Pill
`Hides the pill that happens to come up when user long presses on lock screen`
### Remove circle around icons
`Remove circle around icons at bottom part of lockscreen`
### Configure carrier text
#### Custom carrier text (Requires "Configure carrier text")
`Change the carrier text at the top of the screen to custom with explanation text.`
### Clock area custom text
`Change the text at clock area to a custom one with explanation text.`

## 5. NAVIGATION BAR
### Gesture Navigation
#### Configure Back Gesture
`Adjust height of area that is responsive to slide to back gesture (for left and right separately)`
#### Swipe to top of screen to kill foreground app
`When you swipe from bottom center (navbar region) to top center region of the screen, this is triggered`
#### Swipe up action from left/right of Navbar
`Choose an action for swipe gesture and adjust area width that can trigger this gesture. To do it, swipe from bottom left/right navbar (from adjusted area width) to center region at selected height (adjusted in "Swipe up actions minimum trigger height") in straight vertical direction`
#### Two finger swipe up action
`Choose an action for swipe gesture. To register, move two fingers from center bottom region (navbar) to center region at selected height (adjusted in "Swipe up actions minimum trigger height") in straight vertical direction`
#### Swipe up actions minimum trigger height
`Adjust the minimum height to register the action with "Swipe up action from left/right of Navbar"`
#### Navigation Bar Pill:
#### Accent colored gesture pill
`Change the gesture pill color according to the accent theme`
#### Width/Height compared to standard size
`Adjust width of gesture pill (0 to hide)`
### 3-button navigation (deprecated, will not be updated)
#### Modify the buttons order
`Change the order of back/home/menu according to your wish`
### Android Taskbar
`* Default - not visible on phones (<600dpi), but visible on tablets (>600dpi)`
`* Force Enabled - enable it if you are using phone`
`* Force Disabled - disable it if you are using tablet`
#### Auto hide (Requires "Force Enabled" taskbar)
`Auto hides Taskbar when not in use`
#### Convert Taskbar to Recents bar (Required "Force Enabled" taskbar)
`Instead of viewing standard icons, view recent apps icon on taskbar`
#### Taskbar Height (Required "Force Enabled" taskbar)
`Adjust taskbar height according to default height`
#### Taskbar corner curve (Required "Force Enabled" taskbar)
`Adjust upper corner curve of taskbar (over the taskbar)`

## 6. PHONE & DIALER
### Vibrate on outgoing call answered
### Vibrate when call disconnects
### Remove call recording announcement
`Disables call recording announcement when call recording is enabled on Google Dialer`

## 7. PORTABLE HOTSPOT
### Hide SSID
`Hides SSID of created hotspot so that it is not publicly available when enabled`
### Inactivity timeout
`Period of time after hotspot is disabled when not used`
### Maximum Clients
`Limits clients on connected on hotspot`

## 8. PACKAGE MANAGER
### Bypass Package Signature Check
`Bypass Android security signature check for apps that do not pass android certification to be installed on device (e.g. some debug apps). This option is only available 5 minutes after it is enabled. After timeout is over, the option will reset itself.`
### Allow App Downgrade
`Allow downgrade of app version (installation of older app version over newer one). This option is only available 5 minutes after it is enabled. After timeout is over, the option will reset itself.`

## 9. MISCELLANEOUS
### Disable screenshot sound
`Disables sound when taking screenshots`
### Smart actions on clipboard overlay
`Adds extra actions on clipboard overlay`
### Allow screenshot from Restricted Content
`Allow screenshot of secure apps (e.g. incognito window, banking apps and etc). Does not work on apps that have DRM protection, like Netflix`
### Allow screen recording from Restricted Content
`Allow screen record of secure apps (e.g. incognito window, banking apps and etc). Does not work on apps that have DRM protection, like Netflix`
### Force-unlock all screen rotations
`Caution! This is only if you have to use a screen orientation that you normally cant`
### Ignore the camera cutout
`Push screen over on-screen camera cutout to remove the margin`
### Add an accessible clear-all button to recents page
`Adds an (X) button to the right side of recents page that clears all apps from recents`
### Display brightness limits
`Adjust limits of display brightness so that it never goes above a limit or never goes below a limit`
### Display resolution
`Adjusts display resolution. Works differently than adjusting DPI (or smallest width) from Developer Options`
### Individual Volume for Ringer and Notification
`Separates volume options for Ringer and Notification`
### Volume steps
`Increase steps of volume from 12 up to 50 for better adjustment`
### SystemUI Tuner
`Enables a SystemUI Tuner option in "Settings/System" menu in device settings for miscellaneous tweaks`
### Disable elastic overscroll effect
`Remove the elastic overscroll effect from apps. To enable it for an app, enable this option, then add the app in the LSPosed/Modules menu, under PixelXpert option (by default only system framework, phone services, pixel launcher and systemUI is enabled there).`
### Long Press Statusbar to Switch Profile
`Enables switching app from standard to work profile`
### Show an icon on statusbar when switching is available
`Shows an icon on statusbar when app is present in work and home profile`
### Maximum number of notification icons (while screen is off)
`Adjust number of notification icons visible on AOD`
### Allow fingerprint sensor when the screen is off
`ONLY usable in capacitive FPS (pixel 1/XL,2/XL,3/XL,3a/XL,4/XL,4a,4a5G,5,5a), but not in under display FPS (pixel 6/XL,6a,7/XL) devices`
### Long press Power button for torch
`Enable/Disable flashlight with long press power button`
### Long press volume button to skip music
`Long press volume buttons to skip media (only with display turned off)`
### Double tap to wake phone
`It doesn't add DT2W ability to devices that do not have it. This only changes Single T2W to Double T2W when "Tap to check phone" is enabled in settings/display/lockscreen`
### Tap to show ambient display
`Shows ambient display instead of full lockscreen when tap to wake phone is enabled`
### Pick to show ambient display
`Shows ambient display when a phone is picked from a surface (i.e. table)`
### Add expand/collapse all buttons
`Adds buttons on bottom of notification shade that expands or collapses all the notification items`
### Never dismiss ongoing notifications (A14+)
`Revert the behavior that is enabled on A14 for dismissing ongoing notifications`
### Heads-up notification duration
`Adjust duration of heads up notifications`
### Network Statistic Settings
#### Collect network statistics
`Enable this if you want to use $Nrx/$Ntx/$Nall in any custom texts on PixelXpert`

# NAVBAR MENUS

## 1. HOME
`Shows the options that are listed above`

## 2. Update Fragment
`Gives options about choosing the update channel, shows latest changelog and gives option to update the app if it is not latest OR user wants to switch channel`

## 3. Connected Packages
`Shows which packages are currently hooked. If an app is not connected (e.g. phone) it could just mean that app is not running in background`

## 4. PixelXpert SETTINGS
### Language
`Change language of PixelXpert`
### Alternative Themed Icon
`Theming option generated by @ElTifo that utilizes Google monet theming`
### Check for updates
`Opens Update fragment to update the module`
### Automatically Check fpr updates
`Enable to check updates once in a while using Internet`
### Check for updates over WiFi only
`Prohibit Mobile data usage to check for app updates`
### Use imperial units
`Change battery temperature from Celsius to Fahrenheit`
### GitHub Repository (link for GitHub repo)
### Telegram Group (link for Telegram Discussion Group)
### Usage (opens **THIS** page)

# 3-BUTTON MENU
## Import/Export
`Here you can export your current settings for future use in another ROM, or share to developers for troubleshooting. Importing settings can also be done in this same menu. In case you run to some issues, you can also reset the app to start from scratch.`
## Restart
`Choose either to Restart SystemUI, Soft Reboot or Restart system fully`