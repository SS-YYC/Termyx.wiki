<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pomodoro Timer</h1>
<p>The Pomodoro Timer is a productivity tool based on the Pomodoro Technique — a method of working in focused intervals separated by short breaks. It helps you stay on task by breaking work into manageable chunks with built-in rest periods.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; pomodoro timer
</code></pre>
<p>or</p>
<pre><code>&gt; pom
</code></pre>
<hr>
<h2>Usage</h2>
<pre><code>Welcome to the Pomodoro Timer!
Hit Enter to use the default value for any setting.

Work period duration in minutes (default: 25):
&gt; 
Short break duration in minutes (default: 5):
&gt; 
Long break duration in minutes (default: 15):
&gt; 
Number of Pomodoros to complete (default: 4):
&gt; 

Set: 25.0 min work | 5.0 min short break | 15.0 min long break | 4 Pomodoros
Starting in 3 seconds...

Pomodoro 1 of 4 — Work session starting!
24:59 remaining.
</code></pre>
<hr>
<h2>Inputs</h2>

Input | Default | Notes
-- | -- | --
Work period duration | 25 minutes | How long each work session lasts
Short break duration | 5 minutes | Break length after each work session
Long break duration | 15 minutes | Break length after every 4th Pomodoro
Number of Pomodoros | 4 | Total number of work sessions to complete


<blockquote>
<p><strong>Note:</strong> Hit Enter at any input to use the default value. All values must be greater than 0.</p>
</blockquote>
<blockquote>
<p><strong>Note:</strong> Decimal values are supported — e.g. <code>0.5</code> for a 30 second session.</p>
</blockquote>
<hr>
<h2>How it Works</h2>
<p>The timer follows this pattern:</p>
<pre><code>Work → Short break → Work → Short break → Work → Short break → Work → Long break
</code></pre>
<p>After every 4th Pomodoro a long break is triggered instead of a short one. Once all Pomodoros are complete the timer ends without a final break.</p>
<p>A live MM:SS countdown is displayed during each work and break session, and five audio beeps sound at the end of each session to alert you.</p>
<hr>
<h2>Notes</h2>
<blockquote>
<p><strong>Note:</strong> You can exit the Pomodoro Timer at any time by pressing <strong>CTRL + C</strong>. This will end the current session and return you to the terminal.</p>
</blockquote>
<hr>
<h2>After the Timer</h2>
<p>Once all Pomodoros are complete, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to restart from the beginning with new settings.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>