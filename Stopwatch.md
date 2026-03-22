<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Stopwatch</h1>
<p>The Stopwatch tool lets you track elapsed time directly in the terminal. It runs in the background while you type commands to control it.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; stopwatch
</code></pre>
<p>or</p>
<pre><code>&gt; sw
</code></pre>
<p>Once launched, the available commands will be displayed and the stopwatch will be ready to use.</p>
<hr>
<h2>Commands</h2>

Command | Description
-- | --
start | Starts the stopwatch
stop | Stops the stopwatch and displays the elapsed time
reset | Resets the elapsed time back to 0
quit | Exits the stopwatch and returns to the directory


<hr>
<h2>Usage</h2>
<pre><code>Commands: start | stop | reset | quit
&gt; start
Started.
Elapsed: 5 seconds
&gt; stop
Stopped at 5 seconds.
&gt; reset
Reset.
&gt; quit
</code></pre>
<hr>
<h2>Colours</h2>
<ul>
<li>The elapsed time readout displays in <strong>cyan</strong> while the stopwatch is running</li>
<li><code>Started.</code>, <code>Stopped at X seconds.</code> and <code>Reset.</code> display in <strong>green</strong></li>
<li>Error messages such as <code>Already running.</code> and <code>Stop before resetting.</code> display in <strong>red</strong></li>
</ul>
<hr>
<h2>Notes</h2>
<blockquote>
<p><strong>Note:</strong> You must stop the stopwatch before resetting it. Typing <code>reset</code> while the stopwatch is running will prompt you to stop it first.</p>
</blockquote>
<blockquote>
<p><strong>Note:</strong> The elapsed time updates every second in the terminal while the stopwatch is running.</p>
</blockquote>
<blockquote>
<p><strong>Note:</strong> Typing <code>quit</code> will exit the stopwatch entirely and return you to the main directory prompt. The elapsed time is not saved between sessions.</p>
</blockquote>
<hr>
<h2>After the Stopwatch</h2>
<p>Unlike other tools, the stopwatch does not ask "Do this again?" — typing <code>quit</code> returns you directly to the directory prompt. To use the stopwatch again, simply relaunch it from the directory.</p></body></html><!--EndFragment-->
</body>
</html>