# Setup

## Prerequisites

Before using the UCS Renaming Tool, you will need the following to be installed:

1. [REAPER](https://www.reaper.fm/) - Admittedly, if this is news to you, I'm not entirely sure how you made it to this page.
2. [SWS Extension](https://www.sws-extension.org/) - A widely used collection of tools and scripts for REAPER, this is a _must have_.
3. [ReaPack](https://reapack.com/user-guide) - A "package manager", used to install and keep third party scripts (like the UCS Renaming Tool) up to date.
4. A modern web browser: Chrome, FireFox, Brave, Arc, etc. I hesitate to say Edge or Safari, but they're probably _okay_.

## ReaPack

1. After installing ReaPack, import my scripts by going to **Extensions > ReaPack > Import Repositories...** and pasting the following URL in its entirety in the dialog box that pops up. Then click OK.

`https://acendan.github.io/reascripts/index.xml` 

2. Double-check that this installed the UCS Renaming Tool by going to **Extensions > ReaPack > Browse Packages...** and searching the dialog box for "UCS Renaming Tool". You should see a handful of rows with a lower-case "i" in the column furthest to the left. 

<img height="150" alt="image" src="https://github.com/user-attachments/assets/56383bc0-0bd8-467b-ae2e-7a46bbfa6b0b" />

If you do **not** see the little "i" in the column, please select all of the rows, right click, and select "Install/update selection". Then click the "Apply" button in the bottom right of the dialog.

3. In the future, when you want to get the latest version of The UCS Renaming Tool, simply click **Extensions > ReaPack > Synchronize Packages...**

## REAPER Web Interface Settings

The UCS Renaming Tool is a **web interface**, which means it runs inside of your web browser unlike most other scripts you're likely familiar with using. 

1. Open the REAPER preferences/settings panel, available in the Options section of the main toolbar. Scroll to the bottom of the list on the left and select Control/OSC/Web. Then add a new Web Browser Interface to the list with the following settings.

* Run web server on port: `8080`. This is the default, but you may have something else being hosted there. If that's the case, use 8081, 8082, etc until you find a number that's available and makes you happy.
* Default interface: `acendan_UCS Renaming Tool.html`
* Use rc.reaper.fm ID: `ucs`. After clicking the **Apply Settings** button at the bottom, this will give you a handy Access URL that you can use to open the tool in your web browser. Copy this URL to your clipboard.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/86682d61-5a11-4981-a837-79714ccda670" />

2. Click "OK" to close the interface settings and REAPER preferences panel. Paste the Access URL you copied in Step 1 above (you did copy that URL, right?) into your web browser of choice. If all worked out, feel free to bookmark this page for easy access going forwards!

<img height="100" alt="image" src="https://github.com/user-attachments/assets/1897be00-a757-41d8-a18e-2f45dda7771f" />

3. Once you click the link on the page above, you should be ready to start using the UCS Renaming Tool.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/f4662e53-4988-46c0-9504-92d096d42734" />

## Toolbar Icon

If you would like to set up the UCS logo as a toolbar icon: 

1. Options > Show REAPER resource path in explorer/finder
2. Navigate to: `reaper_www_root\ucs_libraries\` and copy the file `ucs_toolbar_icon_black.png`
3. Then go back to the root of your resources folder and navigate to `Data\toolbar_icons`
4. Paste the copied icon file. 

It should now appear in the Set Icon menu when customizing toolbars in Reaper.

<img height="360" alt="image" src="https://github.com/user-attachments/assets/584e32d1-0122-46df-95b7-18a376dbabac" />

## Troubleshooting

1. Are you getting an error message requiring that you install the **JS_ReaScript API** but are unable to find it in ReaPack? Try going to Extensions > ReaPack > Import Repositories… and pasting this link directly into the dialog box that appears! 

`https://raw.githubusercontent.com/ReaTeam/Extensions/master/index.xml` 

2. If you can access the tool in your web browser, but nothing changes when you press Submit, then go to Extensions > ReaPack > Browse Packages and type in “UCS Renaming Tool”. Make sure the row with the type **Script** is installed, not just the Web Interface. If you do not have it installed, then right click, select Install, and click OK. 

3. If you run into any other notable issues, the first thing I recommend trying is syncing latest in ReaPack. To do so, go to **Extensions > ReaPack > Synchronize Packages**. If that doesn’t fix it, then please reach out to me!
