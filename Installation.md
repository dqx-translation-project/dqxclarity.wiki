<p align="center">
  <img src="./imgs/dqx_banner.png">
</p>

## :open_file_folder: Requirements

- **If you would like to see server-side text translated, you must register for either a DeepL or Google Translate account. Both of these services require signing up for a valid credit card in order to interact with their services. Both services are free (up to 500,000 translated characters) and your character quota resets each month.**
- A modern version of Windows. `dqxclarity` does not work on Windows 7. If you're still using Windows 7, [GO UPGRADE!](https://support.microsoft.com/en-us/windows/windows-7-support-ended-on-january-14-2020-b75d4580-2cc7-895a-2c9c-1466d9a53962#:~:text=Microsoft%20made%20a%20commitment%20to,released%20on%20October%2022%2C%202009.)

## :cd: Easy Installation

**This installation is in two parts! For the full translation experience, ensure you follow both parts!**

### :page_with_curl: Modded DAT and IDX file

- Download the `data00000000.win32.dat1` and `data00000000.win32.idx` file from the [releases](https://github.com/dqx-translation-project/dqxclarity/releases/latest) section
- Navigate to the directory where you installed DQX
  - By default, this is in `C:\Program Files (x86)\SquareEnix\DRAGON QUEST X`
- Inside of this folder, browse to `Game\Content\Data`
- Back up your existing `data00000000.win32.idx` file (rename it with a .bak extension or something)
- Move the downloaded `data00000000.win32.dat1` and `data00000000.win32.idx` files into this directory

### :eyeglasses: `dqxclarity`

- Navigate to the `dqxclarity` [releases](https://github.com/dqx-translation-project/dqxclarity/releases/latest) and expand "Assets"
- Download `dqxclarity.zip`
- Unzip `dqxclarity.zip` somewhere **not** in `C:\Program Files`
  - i.e: Do not put `dqxclarity` in the same place as the game itself
- Inside of the `dqxclarity` folder, double-click `dqxclarity.exe`
- Select the options you would like to enable
- If you set up an API service (DeepL / Google Translate), click "API Service Settings", enable the appropriate service and enter the key you were given
- Save settings
- If you have "Update Translated Game Files" checked in the GUI, launch Clarity now.
- Launch DQX and get to the main "Announcements" screen
- Click "Launch DQXclarity" (if you are not using "Update Translated Game Files")
  - If you do not have `Python 3.11.3 32-bit` installed, `dqxclarity` will ask you if you want to install it. Click "yes" and it will install and set itself up
- Leave the Powershell window that launches open (minimize it) and play!

## :heavy_exclamation_mark: Advanced Installation

This is strictly running `dqxclarity` from the command line. No setup support will be provided. Don't use this unless you're interested in development or just prefer a command line solution.

- Install [Python 3.11.3 32-bit](https://www.python.org/ftp/python/3.11.3/python-3.11.3.exe)
- Inside of the `dqxclarity` folder, create a virtual environment: `python -m venv venv`
- Activate your virtual environment: `& .\venv\Scripts\activate`
- Install all dependencies: `pip install -r requirements.txt`
- (Optional) View available arguments: `python main.py --help`
- Run `dqxclarity`: `python main.py <args>`

## :x: Uninstallation

- Simply delete the `dqxclarity` folder from your computer. All installed components are contained in this folder
- Uninstall `Python 3.11.3 32-bit` from your Control Panel

## :pencil2: Installation troubleshooting

> _ISSUE: My antivirus says dqxclarity is a virus_

When you download and extract `dqxclarity`, your antivirus may trigger and flag the program as a virus. This is a false positive and can be ignored, but you may need to make an exception in your antivirus to mark the executable as OK. I recommend making an exception to the entire Clarity folder.

> _ISSUE: I extracted the zip and the dqxclarity.exe program disappeared (or isn't there)_

Your antivirus is removing `dqxclarity` from your computer. I'd suggest [adding an exclusion](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26) to your entire `dqxclarity` folder in this case. If you use something other than Windows Security, you will need to Google how to add an exclusion/exception using that software.

> _ISSUE: When I launch `dqxclarity`, a window opens and immediately closes_

There are so many reasons why this could occur, but first, take a look inside of your `dqxclarity` folder and look for a folder called "logs". Inside of that is a file called `startup.log`. The error message should be listed in here.

A few common issues:

- There's a bug within `dqxclarity` where users that have their computer locale/region set to something non-English experience a crash when launching. This is due to Python being unable to evaluate the running processes on your computer to see if DQX is running. You can bypass this by disabling "Update Translated Game Files" and additionally starting `dqxclarity` *after* DQX has been open. You'll want to wait until you're on the "Important Notice" screen to launch `dqxclarity`.

- A dependency couldn't be found. You can try deleting the `venv` folder in your `dqxclarity` folder and relaunching to see if it fixes your issue.

If you aren't sure what to do, please stop by the [Discord](https://discord.gg/dragonquestx), post your issue in the #clarity-questions channel (with the accompanying `console.log` file attached) and we'll be happy to take a look. 

> _ISSUE: When I launch `dqxclarity`, the game dialog is translated, but all of the menus are still in Japanese_

Make sure you follow the installation in its entirety. The install requires both the installation of `dqxclarity` (the utility) as well as downloading the accompanying DAT/IDX file attached to the `dqxclarity` releases and placing them in your game folder.

If you've already placed the game files in your game folder and you're still seeing the menus in Japanese:

- Triple check you placed them in the correct location and did not alter their names
- Every time the game patches, it overwrites the modded DAT/IDX file. You will need to copy them back over again
