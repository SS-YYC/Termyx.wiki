# Download

This page walks you through everything you need to get Termyx running on your machine.

---

## Requirements

**Python 3.8 or higher**

Termyx is built in Python. If you don't have it installed, download it from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/).

> **Important:** During installation, make sure to check **"Add Python to PATH"**. Without this, you won't be able to run Python from the command line.

To verify Python is installed correctly, open a terminal and run:
```
python --version
```
You should see something like `Python 3.11.0`. If you get an error, Python is either not installed or not on your PATH.

---

**psutil**

Required for the System Stats tool. Once Python is installed, run:
```
pip install psutil
```

---

## Downloading Termyx

1. Go to the [[Termyx GitHub releases page](https://github.com/SS-YYC/Termyx/releases)](https://github.com/SS-YYC/Termyx/releases)
2. Find the latest release at the top of the page
3. Under **Assets**, click the `.zip` file to download it (e.g. `Version_1.6.0-stable.zip`)
4. Once downloaded, right-click the `.zip` file and select **Extract All** to a location of your choice

---

## File Structure

After extracting you should see a folder like this:

```
Version_1.6.0-stable/
├── main.py
├── changelog.md
└── Tools/
    ├── __init__.py
    ├── timer.py
    ├── stopwatch.py
    ├── calculator.py
    ├── tally.py
    ├── system_stats.py
    ├── rng.py
    ├── dice.py
    └── unit_conv.py
```

`main.py` is the entry point — this is the file you run. The `Tools/` folder contains each tool as its own Python file.

> **Important:** Do not move, rename, or delete any of these files. The app will not work if the folder structure is changed.

---

## Running Termyx

1. Open your terminal (Command Prompt or PowerShell on Windows)
2. Navigate to the extracted folder using the `cd` command. For example:
```
cd C:\Users\YourName\Downloads\Version_1.6.0-stable
```
3. Run the app:
```
python main.py
```

If everything is set up correctly you should see the Termyx splash screen.

---

## Troubleshooting

**`python` is not recognized**

Python is not on your PATH. Reinstall Python from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/) and make sure to check **"Add Python to PATH"** during setup. Alternatively, try running `python3` instead of `python`.

---

**`ModuleNotFoundError: No module named 'psutil'`**

Run the following and try again:
```
pip install psutil
```

---

**`ModuleNotFoundError: No module named 'Tools'`**

You are running `main.py` from the wrong directory. Make sure your terminal is navigated inside the `Version_x.x.x-stable` folder, not a parent folder. Double check with:
```
cd C:\path\to\Version_1.6.0-stable
python main.py
```

---

**The app opens and closes immediately**

You may have double-clicked `main.py` instead of running it from a terminal. Always run it via the terminal with `python main.py`.

---

## Staying Up to Date

There is no auto-updater — you will need to download and extract new versions manually. Always download the latest release from the [[releases page](https://github.com/SS-YYC/Termyx/releases)](https://github.com/SS-YYC/Termyx/releases) to get the newest features and bug fixes.

---

## Still need help?

- 💬 [[Join the Discord Server](https://discord.gg/eJqdyjRv)](https://discord.gg/eJqdyjRv)
- 🐛 [[Open an Issue on GitHub](https://github.com/SS-YYC/Termyx)](https://github.com/SS-YYC/Termyx)