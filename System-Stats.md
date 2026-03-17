<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Stats</h1>
<p>The System Stats tool monitors your system in real time, updating every 0.5 seconds directly in the terminal.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; system stats
</code></pre>
<p>or</p>
<pre><code>&gt; sys
</code></pre>
<hr>
<h2>Usage</h2>
<p>Once launched the monitor will start automatically and display a live readout:</p>
<pre><code>Starting system monitor...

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
Disk | Current C:/ drive usage as a percentage
Battery | Battery charge percentage and plugged in status (+ plugged in, - not plugged in)


<hr>
<h2>Prerequisites</h2>
<p>System Stats requires the <code>psutil</code> library. If you haven't installed it yet, run:</p>
<pre><code>pip install psutil
</code></pre>
<blockquote>
<p><strong>Note:</strong> Termyx has been developed and tested on <strong>Windows 10+</strong>. The disk usage stat reads from <code>C:/</code> specifically — if you are on macOS or Linux or have your system on a different drive this may not reflect your actual disk usage.</p>
</blockquote>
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