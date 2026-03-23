<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Download</h1>
<p>This page walks you through everything you need to get Termyx running on your machine.</p>
<hr>
<h2>Requirements</h2>
<p>Before downloading, make sure you have the following:</p>
<p><strong>Python 3.8 or higher</strong></p>
<p>Termyx is built in Python. If you don't have it installed, download it from <a href="https://www.python.org/downloads/">python.org</a>.</p>
<blockquote>
<p><strong>Important:</strong> During installation, make sure to check <strong>"Add Python to PATH"</strong>. Without this, you won't be able to run Python from the command line.</p>
</blockquote>
<p>To verify Python is installed correctly, open a terminal and run:</p>
<pre><code>python --version
</code></pre>
<p>You should see something like <code>Python 3.11.0</code>. If you get an error, Python is either not installed or not on your PATH.</p>
<p><strong>psutil</strong></p>
<p>Required for the System Stats tool. Once Python is installed, run:</p>
<pre><code>pip install psutil
</code></pre>
<hr>
<h2>Downloading Termyx</h2>
<ol>
<li>Go to the <a href="https://github.com/SS-YYC/Termyx/releases">Termyx GitHub releases page</a></li>
<li>Find the latest release at the top of the page</li>
<li>Under <strong>Assets</strong>, click the <code>.zip</code> file to download it (e.g. <code>Version_1.8.1-stable.zip</code>)</li>
<li>Once downloaded, right-click the <code>.zip</code> file and select <strong>Extract All</strong> to a location of your choice</li>
</ol>
<hr>
<h2>File Structure</h2>
<p>After extracting you should see a folder like this:</p>
<pre><code>Version_1.8.1-stable/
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
        ├── system_monitor.py
        ├── rng.py
        ├── dice.py
        ├── unit_conv.py
        ├── pom_tmr.py
        └── coin_flip.py
</code></pre>
<p><code>main.py</code> is the entry point — this is the file you run. The <code>Tools/</code> folder contains each tool as its own Python file. <code>termyx.bat</code> and <code>termyx.sh</code> are launch scripts for Windows and macOS/Linux respectively.</p>
<blockquote>
<p><strong>Important:</strong> Do not move, rename, or delete any of these files. The app will not work if the folder structure is changed.</p>
</blockquote>
<hr>
<h2>Running Termyx</h2>
<p>The easiest way to launch Termyx is to use the included launch scripts:</p>
<ul>
<li><strong>Windows</strong> — double-click <code>termyx.bat</code></li>
<li><strong>macOS / Linux</strong> — run <code>./termyx.sh</code> in your terminal (you may need to run <code>chmod +x termyx.sh</code> first)</li>
</ul>
<p>Alternatively, you can launch it manually:</p>
<ol>
<li>Open your terminal (Command Prompt or PowerShell on Windows)</li>
<li>Navigate to the <code>Termyx/</code> folder inside the extracted zip:</li>
</ol>
<pre><code>cd C:\Users\YourName\Downloads\Version_1.8.1-stable\Termyx
</code></pre>
<ol start="3">
<li>Run the app:</li>
</ol>
<pre><code>python main.py
</code></pre>
<p>If everything is set up correctly you should see the Termyx splash screen.</p>
<hr>
<h2>Troubleshooting</h2>

Problem | Fix
-- | --
python is not recognized | Python is not on your PATH. Reinstall from python.org and check "Add Python to PATH" during setup. Alternatively try python3 instead of python.
ModuleNotFoundError: No module named 'psutil' | Run pip install psutil in your terminal and try again.
ModuleNotFoundError: No module named 'Tools' | You are running main.py from the wrong directory. Navigate inside the Termyx/ folder first: cd C:\path\to\Version_1.8.1-stable\Termyx then run python main.py.
The app opens and closes immediately | You may have double-clicked main.py. Always run it from the terminal with python main.py.


<hr>
<h2>Staying Up to Date</h2>
<p>There is no auto-updater — you will need to download and extract new versions manually. Always download the latest release from the <a href="https://github.com/SS-YYC/Termyx/releases">releases page</a> to get the newest features and bug fixes.</p>
<hr>
<h2>Still need help?</h2>
<ul>
<li><a href="https://discord.gg/GxPxfjGAef">Join the Discord Server</a></li>
<li><a href="https://github.com/SS-YYC/Termyx">Open an Issue on GitHub</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>