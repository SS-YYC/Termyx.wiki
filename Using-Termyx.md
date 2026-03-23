<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Using Termyx</h1>
<p>This page covers how to navigate and use Termyx from launch to exit.</p>
<hr>
<h2>Starting the App</h2>
<p>Launch Termyx using one of the included scripts or by running <code>python main.py</code> from inside the <code>Termyx/</code> folder. You'll be greeted with the splash screen:</p>
<pre><code>Welcome to
 _____                              
|_   _|__ _ __ _ __ ___  _   ___  __
  | |/ _ \ '__| '_ ` _ \| | | \ \/ /
  | |  __/ |  | | | | | | |_| |&gt;  &lt; 
  |_|\___|_|  |_| |_| |_|\__, /_/\_\  v.1.8.1
                         |___/ 
a CLI toolkit by SS-YYC.
Welcome to Termyx! Press CTRL + C at any time to quit.
Press Enter to continue. Commands: changelog (cl) | help (h)
&gt;
</code></pre>
<p>At the startup prompt you can:</p>
<ul>
<li>Hit <strong>Enter</strong> to go straight to the directory</li>
<li>Type <code>changelog</code> or <code>cl</code> to view the latest changelog</li>
<li>Type <code>help</code> or <code>h</code> to view available tools, helplinks, and the colour guide</li>
</ul>
<hr>
<h2>The Directory</h2>
<p>After the startup prompt, the directory is displayed:</p>
<pre><code>Directory:

- Stopwatch (sw)
- Timer (tmr)
- Calculator (calc)
- Tally Counter (tly)
- System Monitor (sys)
- Random Number Generator (rng)
- Dice Roller (dice)
- Unit Converter (uc)
- Pomodoro Timer (pom)
- Coin Flip (coin)

To quit, type 'quit (q)' or press CTRL + C.
&gt;
</code></pre>
<p>Type either the full tool name or its short command to launch it. For example:</p>
<pre><code>&gt; timer
</code></pre>
<p>or</p>
<pre><code>&gt; tmr
</code></pre>
<hr>
<h2>Using a Tool</h2>
<p>Each tool runs independently. Follow the on-screen prompts to use it. When a tool finishes, the directory is displayed again automatically — no need to confirm returning to the menu.</p>
<hr>
<h2>Quitting</h2>
<p>You have two ways to quit:</p>
<ul>
<li>Type <code>quit</code> or <code>q</code> at the directory prompt for a clean exit</li>
<li>Press <strong>CTRL + C</strong> at any time from anywhere in the app</li>
</ul>
<p>Pressing CTRL + C inside a tool will interrupt it and return you to the directory. Pressing it again at the directory will exit the app entirely.</p>
<hr>
<h2>Colour Guide</h2>
<p>Termyx uses colour-coded text throughout the app to make it easier to read at a glance:</p>

Colour | Meaning
-- | --
Yellow | Headers, welcome messages, navigation hints and interruption messages
Red | Errors and invalid input
Green | Successful results and positive outcomes
Cyan | Live values and active displays
No colour | Conversational prompts and neutral messages


<hr>
<h2>Getting Help</h2>
<p>At any time from the startup prompt, type <code>help</code> or <code>h</code> to see the full list of available tools, support links, and the colour guide.</p></body></html><!--EndFragment-->
</body>
</html>