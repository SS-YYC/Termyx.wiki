<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Developer Guide</h1>
<p>This page is for developers who want to contribute to or modify Termyx. It covers the project structure, conventions, and things to keep in mind when adding or changing code.</p>
<hr>
<h2>Project Structure</h2>
<pre><code>Version_x.x.x-stable/
├── termyx.bat
├── termyx.sh
└── Termyx/
    ├── main.py
    ├── changelog.md
    └── Tools/
        ├── __init__.py
        ├── colours.py
        ├── timer.py
        ├── stopwatch.py
        ├── calculator.py
        ├── tally.py
        ├── system_stats.py
        ├── rng.py
        ├── dice.py
        ├── unit_conv.py
        ├── pom_tmr.py
        └── coin_flip.py
</code></pre>
<p><code>main.py</code> is the entry point. Each tool lives in its own file inside <code>Tools/</code>. <code>colours.py</code> defines the ANSI colour variables used across all tools.</p>
<hr>
<h2>Adding a New Tool</h2>
<p>Every new tool follows the same pattern:</p>
<p><strong>1. Create a new file</strong> in <code>Tools/</code> — e.g. <code>Tools/my_tool.py</code></p>
<p><strong>2. Wrap all logic in a <code>run()</code> function.</strong> The function must be named <code>run()</code> — this is what <code>main.py</code> calls.</p>
<p><strong>3. Import colours</strong> at the top of the file:</p>
<pre><code class="language-python">from Tools.colours import RED, GREEN, YELLOW, CYAN, RESET
</code></pre>
<p><strong>4. Follow the standard structure:</strong></p>
<pre><code class="language-python">def run():
    try:
        while True:
            print(f"{YELLOW}Welcome to the [Tool Name]!{RESET}")
            # tool logic here
            again = input("\nDo this again? (y/n):\n&gt; ").strip().lower()
            if again not in ("y", "yes"):
                break
    except KeyboardInterrupt:
        print(f"\n{YELLOW}[Tool Name] interrupted.{RESET}")
</code></pre>
<p><strong>5. Register the tool in <code>main.py</code>:</strong></p>
<ul>
<li>Add the import: <code>from Tools import ..., my_tool</code></li>
<li>Add to <code>valid_commands</code>: <code>"my tool", "mt"</code></li>
<li>Add to the directory print block: <code>{CYAN}- My Tool (mt){RESET}</code></li>
<li>Add to the helplinks string: <code>- My Tool (mt) - Description here.</code></li>
<li>Add to the routing block: <code>elif choice in ("my tool", "mt"): my_tool.run()</code></li>
</ul>
<hr>
<h2>Colour Conventions</h2>
<p>All tools must use the colour system from <code>Tools/colours.py</code>. Follow these rules consistently:</p>

Colour | Use for
-- | --
YELLOW | Welcome messages, headers, mode/category prompts, interruption messages
RED | Errors and invalid input
GREEN | Successful results and positive outcomes
CYAN | Live values, active displays, tool names in directory
RESET | Always append after every coloured string


<p>Never hardcode ANSI codes directly — always import from <code>colours.py</code>.</p>
<hr>
<h2>Keyboard Interrupt Handling</h2>
<p>Every tool must handle <code>KeyboardInterrupt</code> gracefully. Wrap the main <code>while True</code> loop in a <code>try/except</code>:</p>
<pre><code class="language-python">try:
    while True:
        # tool logic
except KeyboardInterrupt:
    print(f"\n{YELLOW}[Tool Name] interrupted.{RESET}")
</code></pre>
<p>This allows CTRL+C to exit the tool cleanly and return to the directory rather than crashing the app.</p>
<hr>
<h2>"Do this again?" Logic</h2>
<p>Every tool must end with the standard again prompt:</p>
<pre><code class="language-python">again = input("\nDo this again? (y/n):\n&gt; ").strip().lower()
if again not in ("y", "yes"):
    break
</code></pre>
<p>Accept both <code>y</code> and <code>yes</code>. The <code>break</code> exits the <code>while True</code> loop and returns control to <code>main.py</code>, which automatically redisplays the directory.</p>
<hr>
<h2>Threading</h2>
<p>Tools that run background processes (stopwatch, system stats) use Python's <code>threading</code> module. Key things to keep in mind:</p>
<ul>
<li>Always use <code>daemon=True</code> when creating threads so they don't block the app from exiting</li>
<li>Use a global <code>running</code> or <code>monitor_running</code> flag to control the thread loop</li>
<li>Always call <code>thread.join()</code> before breaking out of the command loop to ensure the thread stops cleanly</li>
</ul>
<hr>
<h2>Platform Considerations</h2>
<p>Termyx targets <strong>Windows 10+</strong> primarily but should work on macOS and Linux. Keep these in mind:</p>
<ul>
<li>ANSI colour codes are enabled on Windows via <code>os.system("")</code> in <code>main.py</code> — do not remove this</li>
<li>Avoid hardcoding Windows-specific paths. Use <code>os.name != 'nt'</code> checks where needed (see <code>system_stats.py</code> for an example)</li>
<li>The <code>\a</code> beep character may be silent on some macOS/Linux terminals — this is expected behaviour</li>
</ul>
<hr>
<h2>Versioning</h2>
<p>Termyx uses semantic versioning — <code>MAJOR.MINOR.PATCH</code>:</p>
<ul>
<li><strong>MAJOR</strong> — large new features or breaking changes</li>
<li><strong>MINOR</strong> — new tools or significant feature additions</li>
<li><strong>PATCH</strong> — bug fixes and minor improvements</li>
</ul>
<p>Update the version number in the splash screen in <code>main.py</code> with every release.</p>
<hr>
<h2>Questions or Contributions</h2>
<ul>
<li>💬 <a href="https://discord.gg/GxPxfjGAef">Join the Discord Server</a></li>
<li>🐛 <a href="https://github.com/SS-YYC/Termyx">Open an Issue on GitHub</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Developer Guide

This page is for developers who want to contribute to or modify Termyx. It covers the project structure, conventions, and things to keep in mind when adding or changing code.

---

## Project Structure

```
Version_x.x.x-stable/
├── termyx.bat
├── termyx.sh
└── Termyx/
    ├── main.py
    ├── changelog.md
    └── Tools/
        ├── __init__.py
        ├── colours.py
        ├── timer.py
        ├── stopwatch.py
        ├── calculator.py
        ├── tally.py
        ├── system_stats.py
        ├── rng.py
        ├── dice.py
        ├── unit_conv.py
        ├── pom_tmr.py
        └── coin_flip.py
```

`main.py` is the entry point. Each tool lives in its own file inside `Tools/`. `colours.py` defines the ANSI colour variables used across all tools.

---

## Adding a New Tool

Every new tool follows the same pattern:

**1. Create a new file** in `Tools/` — e.g. `Tools/my_tool.py`

**2. Wrap all logic in a `run()` function.** The function must be named `run()` — this is what `main.py` calls.

**3. Import colours** at the top of the file:
```python
from Tools.colours import RED, GREEN, YELLOW, CYAN, RESET
```

**4. Follow the standard structure:**
```python
def run():
    try:
        while True:
            print(f"{YELLOW}Welcome to the [Tool Name]!{RESET}")
            # tool logic here
            again = input("\nDo this again? (y/n):\n> ").strip().lower()
            if again not in ("y", "yes"):
                break
    except KeyboardInterrupt:
        print(f"\n{YELLOW}[Tool Name] interrupted.{RESET}")
```

**5. Register the tool in `main.py`:**
- Add the import: `from Tools import ..., my_tool`
- Add to `valid_commands`: `"my tool", "mt"`
- Add to the directory print block: `{CYAN}- My Tool (mt){RESET}`
- Add to the helplinks string: `- My Tool (mt) - Description here.`
- Add to the routing block: `elif choice in ("my tool", "mt"): my_tool.run()`

---

## Colour Conventions

All tools must use the colour system from `Tools/colours.py`. Follow these rules consistently:

| Colour | Use for |
|--------|---------|
| `YELLOW` | Welcome messages, headers, mode/category prompts, interruption messages |
| `RED` | Errors and invalid input |
| `GREEN` | Successful results and positive outcomes |
| `CYAN` | Live values, active displays, tool names in directory |
| `RESET` | Always append after every coloured string |

Never hardcode ANSI codes directly — always import from `colours.py`.

---

## Keyboard Interrupt Handling

Every tool must handle `KeyboardInterrupt` gracefully. Wrap the main `while True` loop in a `try/except`:

```python
try:
    while True:
        # tool logic
except KeyboardInterrupt:
    print(f"\n{YELLOW}[Tool Name] interrupted.{RESET}")
```

This allows CTRL+C to exit the tool cleanly and return to the directory rather than crashing the app.

---

## "Do this again?" Logic

Every tool must end with the standard again prompt:

```python
again = input("\nDo this again? (y/n):\n> ").strip().lower()
if again not in ("y", "yes"):
    break
```

Accept both `y` and `yes`. The `break` exits the `while True` loop and returns control to `main.py`, which automatically redisplays the directory.

---

## Threading

Tools that run background processes (stopwatch, system stats) use Python's `threading` module. Key things to keep in mind:

- Always use `daemon=True` when creating threads so they don't block the app from exiting
- Use a global `running` or `monitor_running` flag to control the thread loop
- Always call `thread.join()` before breaking out of the command loop to ensure the thread stops cleanly

---

## Platform Considerations

Termyx targets **Windows 10+** primarily but should work on macOS and Linux. Keep these in mind:

- ANSI colour codes are enabled on Windows via `os.system("")` in `main.py` — do not remove this
- Avoid hardcoding Windows-specific paths. Use `os.name != 'nt'` checks where needed (see `system_stats.py` for an example)
- The `\a` beep character may be silent on some macOS/Linux terminals — this is expected behaviour

---

## Versioning

Termyx uses semantic versioning — `MAJOR.MINOR.PATCH`:

- **MAJOR** — large new features or breaking changes
- **MINOR** — new tools or significant feature additions
- **PATCH** — bug fixes and minor improvements

Update the version number in the splash screen in `main.py` with every release.

---

## Questions or Contributions

- 💬 [[Join the Discord Server](https://discord.gg/GxPxfjGAef)](https://discord.gg/GxPxfjGAef)
- 🐛 [[Open an Issue on GitHub](https://github.com/SS-YYC/Termyx)](https://github.com/SS-YYC/Termyx)