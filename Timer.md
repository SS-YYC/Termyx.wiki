<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Timer</h1>
<p>The Timer tool offers two modes: a standard <strong>countdown</strong> timer and an <strong>interval</strong> timer that steps down from a starting number to an end number at a custom pace.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; timer
</code></pre>
<p>or</p>
<pre><code>&gt; tmr
</code></pre>
<p>You will then be prompted to select a mode.</p>
<hr>
<h2>Modes</h2>
<h3>Countdown (<code>cd</code>)</h3>
<p>Counts down from a specified number of seconds to zero. When the timer reaches zero, the app prints <code>Completed!</code> and sounds a beep five times to alert you.</p>
<p><strong>Usage:</strong></p>
<pre><code>Timer modes: countdown (cd) | interval (int)
&gt; cd
Please enter the duration of your timer in seconds:
&gt; 30
</code></pre>
<p>The timer will then count down live in the terminal, updating each second:</p>
<pre><code>30  29  28 ...
</code></pre>
<p><strong>Inputs:</strong></p>

Input | Type | Notes
-- | -- | --
Duration | Whole number | Must be greater than 0


<blockquote>
<p><strong>Note:</strong> The interval timer only counts <strong>downward</strong>. It will reject your input if the end number is greater than or equal to the starting number.</p>
</blockquote>
<blockquote>
<p><strong>Note:</strong> If the interval does not divide evenly into the range, the end number will still be printed as the final step to ensure the sequence always completes correctly.</p>
</blockquote>
<hr>
<h2>After the Timer</h2>
<p>Once a timer completes, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt; 
</code></pre>
<ul>
<li>Type <code>y</code> to run the timer again from the mode selection screen.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul>
<hr>
<h2>Related Tools</h2>
<ul>
<li><a href="https://claude.ai/chat/Stopwatch">Stopwatch</a> — if you need to measure elapsed time rather than count down</li>
<li><a href="https://claude.ai/chat/Tally-Counter">Tally Counter</a> — if you need to manually track a count</li>
</ul></body></html><!--EndFragment-->
</body>
</html>