<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dice Roller</h1>
<p>The Dice Roller tool lets you roll virtual dice with a choice of standard die types and quantities. Rolling a d6 plays an animated dice face — all other die types use a spinner animation.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; dice roller
</code></pre>
<p>or</p>
<pre><code>&gt; dice
</code></pre>
<hr>
<h2>Usage</h2>
<pre><code>How many dice would you like to roll?
&gt; 2
What type of die? (4, 6, 8, 10, 12, 20, 100)
&gt; 6
Rolling 2d6...
Die 1:
┌─────────┐
│  ●   ●  │
│    ●    │
│  ●   ●  │
└─────────┘
  Rolled: 5
Die 2:
┌─────────┐
│  ●      │
│         │
│      ●  │
└─────────┘
  Rolled: 2
  Individual rolls: [5, 2]
  Total: 7
</code></pre>
<hr>
<h2>Supported Dice</h2>

Die | Sides
-- | --
d4 | 4
d6 | 6
d8 | 8
d10 | 10
d12 | 12
d20 | 20
d100 | 100


<p>You can enter the die type as just the number (e.g. <code>6</code>) or with the d prefix (e.g. <code>d6</code>) — both are accepted.</p>
<hr>
<h2>Animations</h2>
<ul>
<li><strong>d6</strong> — displays an animated ASCII die face that spins and lands on the result</li>
<li><strong>All other dice</strong> — displays a spinner animation while the result is calculated</li>
</ul>
<hr>
<h2>Multiple Dice</h2>
<p>When rolling more than one die, each die is rolled and animated individually. After all dice have been rolled, the individual results and the total are displayed.</p>
<hr>
<h2>Colours</h2>
<ul>
<li>The spinning d6 animation displays in <strong>cyan</strong>, landing on the final result in <strong>green</strong></li>
<li>The spinner animation for non-d6 dice displays in <strong>cyan</strong></li>
<li><code>Rolling Xd...</code> displays in <strong>cyan</strong></li>
<li><code>Die X:</code> labels display in <strong>yellow</strong></li>
<li>Individual roll results display in <strong>green</strong></li>
<li>Individual rolls list and total display in <strong>cyan</strong> and <strong>green</strong> respectively</li>
<li>Error messages display in <strong>red</strong></li>
</ul>
<hr>
<h2>Notes</h2>
<blockquote>
<p><strong>Note:</strong> The d6 animation uses the die face visually — the face shown always corresponds to a value between 1 and 6 regardless of the die type. For all non-d6 dice the spinner is used instead.</p>
</blockquote>
<hr>
<h2>After the Roll</h2>
<p>Once all dice have been rolled, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to roll again from the beginning.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>