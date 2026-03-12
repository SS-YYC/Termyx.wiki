# Welcome to the Termyx Wiki

**Termyx** is a lightweight, all-in-one command-line interface (CLI) application built in Python, designed for quick, practical tasks directly from your terminal.

Current stable version: **1.4.0**

---

## Getting Started

If you haven't already, head over to the [[Termyx GitHub](https://github.com/SS-YYC/Termyx)](https://github.com/SS-YYC/Termyx) to download the latest release. Once downloaded and extracted, install the one dependency and run the app:

```
pip install psutil
python main.py
```

At the startup screen, you can:
- Hit **Enter** to go straight to the tool directory
- Type `changelog` or `cl` to view the latest changelog
- Type `help` or `h` to view available tools and support links

---

## Tools

| Tool | Short Command | Description |
|------|--------------|-------------|
| [[Timer](https://claude.ai/chat/Timer)](Timer) | `tmr` | Countdown and interval timer |
| [[Stopwatch](https://claude.ai/chat/Stopwatch)](Stopwatch) | `sw` | Track elapsed time |
| [[Calculator](https://claude.ai/chat/Calculator)](Calculator) | `calc` | Basic arithmetic including exponents |
| [[Tally Counter](https://claude.ai/chat/Tally-Counter)](Tally-Counter) | `tly` | Increment a count by pressing Enter |
| [[System Stats](https://claude.ai/chat/System-Stats)](System-Stats) | `sys` | Live CPU and RAM usage monitor |
| [[Random Number Generator](https://claude.ai/chat/Random-Number-Generator)](Random-Number-Generator) | `rng` | Generate a random number between two limits |

---

## Navigation

When you launch Termyx you'll be presented with the tool directory. Type either the full tool name or its short command to launch it. For example:

```
> timer
```
or
```
> tmr
```

After finishing with a tool, Termyx will ask if you want to run it again, and then whether you want to return to the directory or exit the app.

To quit at any time from anywhere in the app, press **CTRL + C**.

---

## Support

Run into a bug or have a suggestion?

- 💬 [[Join the Discord Server](https://discord.gg/eJqdyjRv)](https://discord.gg/eJqdyjRv) — post in the support or feedback channels
- 🐛 [[Open an Issue on GitHub](https://github.com/SS-YYC/Termyx)](https://github.com/SS-YYC/Termyx) — for bug reports and feature requests

---

## In the Works

Features currently planned for future releases:

- **Unit Converter** — convert between units of length, mass, and temperature
- **Dice Roller** — roll standard tabletop dice (d4, d6, d8, d10, d12, d20, d100)
- **Pomodoro Timer** — alternating work and break intervals to help with productivity
- **Extended Calculator** — percentages, square roots, and more
- **GUI** — a graphical interface for Termyx

---

*Termyx is licensed under the [[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html)](https://www.gnu.org/licenses/gpl-3.0.en.html).*