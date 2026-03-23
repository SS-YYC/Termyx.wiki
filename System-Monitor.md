<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Monitor</h1>
<p>The System Monitor tool monitors your system in real time, updating every 0.5 seconds directly in the terminal.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; system monitor
</code></pre>
<p>or</p>
<pre><code>&gt; sys
</code></pre>
<hr>
<h2>Usage</h2>
<p>Once launched the monitor will start automatically and display a live readout:</p>
<pre><code>Welcome to the System Monitor!
Type 'stop' to exit the system monitor.
15/03/2026 02:45:01 PM
CPU: 12.0% | RAM: 47.0% | Disk: 63.0% | Battery: 85% +

&gt;
</code></pre>
<p>The readout updates in place every 0.5 seconds. To stop the monitor, type <code>stop</code> and press Enter:</p>
<pre><code>&gt; stop
System monitor stopped.
</code></pre>
<hr>
<h2>Readout</h2>

Stat | Description
-- | --
Date & Time | Current date and time in DD/MM/YYYY 12-hour format
CPU | Current CPU usage as a percentage
RAM | Current RAM usage as a percentage
Disk | Current system drive usage as a percentage (C:/ on Windows, / on macOS and Linux)
Battery | Battery charge percentage and plugged in status (+ plugged in, - not plugged in)


<blockquote>
<p><strong>Note:</strong> Battery is only shown on devices that have one. On desktops or devices without a battery the stat is hidden automatically.</p>
</blockquote>
<hr>
<h2>Colours</h2>
<ul>
<li>The date and time display in <strong>cyan</strong></li>
<li>The stats readout (CPU, RAM, Disk, Battery) displays in <strong>green</strong></li>
<li>Unknown command errors display in <strong>red</strong></li>
<li><code>System monitor stopped.</code> displays in <strong>green</strong></li>
</ul>
<hr>
<h2>Prerequisites</h2>
<p>System Monitor requires the <code>psutil</code> library. If you haven't installed it yet, run:</p>
<pre><code>pip install psutil
</code></pre>
<hr>
<h2>After the Monitor</h2>
<p>Once stopped, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to restart the monitor.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>