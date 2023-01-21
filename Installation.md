<p align="center">
  <img src="https://github.com/dqx-translation-project/dqxclarity/blob/main/app/imgs/dqx_banner.png">
</p>

## Requirements

- Place `dqxclarity` somewhere **not** in `C:\Program Files*`
- When you download and extract `dqxclarity`, your antivirus may trigger and flag the program as a virus. This is a false positive and can be ignored, but you may need to make an exception in your antivirus to mark the executable as OK. I recommend making an exception to the entire Clarity folder.
- If you are running DQX as an Administrator, you need to run `dqxclarity.exe` as an Administrator as well. Running DQX as Administrator isn't necessary anyway, so I don't recommend doing it.
- Windows 10/11. This does not work on Windows 7. If you're still using Windows 7, [GO UPGRADE!](https://support.microsoft.com/en-us/windows/windows-7-support-ended-on-january-14-2020-b75d4580-2cc7-895a-2c9c-1466d9a53962#:~:text=Microsoft%20made%20a%20commitment%20to,released%20on%20October%2022%2C%202009.)
- A semi-decent PC. If you try running this on your grandma's Dell from 2004 you won't be able to use all of Clarity's features without problems.

## Downloading

1. Get the latest version from the [releases](https://github.com/dqx-translation-project/dqxclarity/releases/latest) section. Make sure to only download `dqxclarity.zip`. The "Source Code" folders are not necessary and will not work.
1. Extract the zip to anywhere that's not in the Program Files folder.

## Easy Installation

1. Open DQX and make sure your game is on the Announcements screen (the first notice you see when you launch the game)
1. Run `dqxclarity.exe`
1. The DQXClarity GUI will open. Refer to the [Options](https://github.com/dqx-translation-project/dqxclarity/wiki/Options) section for a description of each feature. If there is an update available, clarity will automatically update. Once you're satisfied, click "Launch Clarity"
1. If you haven't installed Python yet via the GUI, it will do so now. Follow the prompts to install Python and make sure to check "Add to PATH" and "Install for All Users" under Custom Install Options.
1. If DQX is open, the game will begin translating. Please wait for the "DONE! Minimize this window and enjoy your adventure!" message in Clarity's Powershell window before doing anything else
1. Minimize (do not close) the Powershell window and play
1. Any new sessions will require you to simply run `dqxclarity.exe` again

## Advanced Installation

This is strictly running `dqxclarity` from the command line. No setup support will be provided. Don't use this unless you're interested in development or just prefer a command line solution.

1. Install [Python 3.9.7 32-bit](https://www.python.org/ftp/python/3.9.7/python-3.9.7.exe)
1. Inside of the `dqxclarity` folder, create a virtual environment: `python -m venv venv`
1. Activate your virtual environment: `& .\venv\Scripts\activate`
1. Install all dependencies: `pip install -r requirements.txt`
1. (Optional) View available arguments: `python main.py --help`
1. Run `dqxclarity`: `python main.py <args>`

## Troubleshooting

> I'm running `dqxclarity` and it's instantly closing

- Make sure you followed EVERYTHING in the "Requirements" section at the top of this page. Even if Clarity isn't being flagged as a false positive, it may still need to have an exception made in your antivirus to be able to work properly.
- Check the `console.log` file for errors. This can be found in the `dqxclarity` folder. Any errors will generally be at the bottom of the file with the most recent logging.
- If the message in the `console.log` file is not obvious, stop by the [Discord](https://discord.gg/dragonquestx) and ask for help in the #clarity-questions channel. Be sure to attach the `console.log` file with your request for quicker assistance.

> I'm getting the error INVALID_CALL_1

- In the Powershell console, make sure you haven't clicked inside of the window. If you see "Select:" in the title bar of the window, the script is paused and is unable to do what it needs. This may also be a result of your computer being too slow, since Clarity does its hooking during loading screens, and if the load screens are too slow, it will hook too fast for the game. If this is a constant occurrence, you might have to turn off API Dialogue Insertion to use Clarity.

> I'm using the API Dialogue Insertion feature and `dqxclarity` pauses every time I talk to someone

- When you talk to an NPC that needs to be translated, the game pauses for a brief period of time as it must reach out to perform the translation, get the translation back, write it to the game and finally release it back to you. Once the text has been translated once, it reads the text from a local database and the pausing should stop. This is a necessary evil.

> I'm getting the error EXCEPTION_ACCESS_VIOLATION

- It happens (though it should be extremely infrequent). This is generally seen when you first trigger a dialog window after launching `dqxclarity` with the API Dialogue Insertion feature enabled. DQX must initialize Python inside of the game and sometimes the initialization fails and causes this error. Restart the game and you should be OK.

> My login screen isn't translated

- The version 6 patch changed the way this screen functions. It's now cached upon loading, so if you're on this screen when you run `dqxclarity`, you will need to navigate away from the screen and come back to it. Or, just run `dqxclarity` on the announcement screen when you first launch the game.

> I extracted the zip and the dqxclarity.exe disappeared (or isn't there)

- Your antivirus is removing `dqxclarity` from your computer. I'd suggest [adding an exclusion](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26) to your entire `dqxclarity` folder in this case. If you use something other than Windows Security, you will need to Google how to add an exclusion/exception using that software.