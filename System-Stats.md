<html>
<body>
<!--StartFragment--><html><head></head><body><h1>System Stats</h1>
<p>The System Stats tool monitors your CPU and RAM usage in real time, updating every 0.5 seconds directly in the terminal.</p>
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
<p>Once launched, the monitor will start automatically and display a live readout in the terminal:</p>
<pre><code>Type 'stop' to exit the system monitor.

CPU: 12.3% | RAM: 47.1%
</code></pre>
<p>The readout updates in place every 0.5 seconds. To stop the monitor, type <code>stop</code> and press Enter:</p>
<pre><code>&gt; stop
System monitor stopped.
</code></pre>
<hr>
<h2>Commands</h2>

Command | Description
-- | --
stop | Stops the monitor and returns to the "Do this again?" prompt


<hr>
<h2>Prerequisites</h2>
<p>System Stats requires the <code>psutil</code> library, which is not included in Python's standard library. If you haven't installed it yet, run:</p>
<pre><code>pip install psutil
</code></pre>
<blockquote>
<p><strong>Note:</strong> Termyx has been developed and tested on <strong>Windows 10+</strong>. If you are running macOS or Linux and experience issues with this tool specifically, please open an Issue on GitHub or post in the Discord server.</p>
</blockquote>
<hr>
<h2>After the Monitor</h2>
<p>Once stopped, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to restart the monitor from the beginning.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>