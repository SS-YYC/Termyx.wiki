<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Random Number Generator</h1>
<p>The Random Number Generator tool produces a random whole number between two limits that you specify.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; random number generator
</code></pre>
<p>or</p>
<pre><code>&gt; rng
</code></pre>
<hr>
<h2>Usage</h2>
<pre><code>Enter the lower limit number:
&gt; 1
Enter the upper limit number:
&gt; 100
Your random number is: 42
</code></pre>
<p>Both the lower and upper limits are <strong>inclusive</strong>, meaning they can appear as a result.</p>
<p>Negative numbers are supported — just make sure the upper limit is still greater than the lower limit.</p>
<hr>
<h2>Inputs</h2>

Input | Type | Notes
-- | -- | --
Lower limit | Whole number | Must be less than the upper limit
Upper limit | Whole number | Must be greater than the lower limit


<blockquote>
<p><strong>Note:</strong> Both limits must be whole numbers. Decimals will not be accepted.</p>
</blockquote>
<blockquote>
<p><strong>Note:</strong> The lower and upper limits cannot be equal — the upper limit must always be strictly greater than the lower limit.</p>
</blockquote>
<hr>
<h2>Colours</h2>
<ul>
<li>The result displays in <strong>green</strong></li>
<li>Error messages such as invalid input and limit order errors display in <strong>red</strong></li>
</ul>
<hr>
<h2>After the Result</h2>
<p>Once a number is generated, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to generate another number with new limits.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>