<img src="icon.png" alt="DryEyes icon: a very muscular dog" width="96">

# DryEyes

A small Windows tray app that makes you take a break from the screen every 20 minutes.

When it's time, a popup appears on top of your other windows and asks you to leave the mouse alone for 10 seconds. If you move it, the countdown starts again.

<img src="docs/popup.png" alt="The DryEyes popup: Time to take a break! Don't move your mouse for 10s! A progress bar is about half full." width="500">

## Install

Download [`dryEyes.exe`](https://github.com/TomasReverendo/DryEyes-Project/raw/main/dist/dryEyes.exe) (about 66 MB) and open it. You don't need Python.

The file isn't signed, so Windows may warn you before running it. If you'd rather not run it, use the source instead.

## Run from source

You need Python 3.

```bash
git clone https://github.com/TomasReverendo/DryEyes-Project.git
cd DryEyes-Project
pip install customtkinter pyautogui pystray pillow
python dryEyes.py
```

## Use

No window opens when it starts. Look for the icon in the system tray, and right-click it and choose **Exit** to quit.

## Change the timing

Both times are at the top of `dryEyes.py`, in milliseconds:

```python
TIME_WITHOUT_WARNING = 1000 * 60 * 20   # time between breaks: 20 minutes
TIME_WITH_WARNING = 1000 * 10           # length of a break: 10 seconds
```

The popup text says "10s" whatever the break length is, so change that too if you edit the second value.

## Built with

- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) for the popup
- [pystray](https://github.com/moses-palmer/pystray) for the tray icon
- [PyAutoGUI](https://github.com/asweigart/pyautogui) to check whether the mouse moved
- [PyInstaller](https://pyinstaller.org) to package the `.exe`
