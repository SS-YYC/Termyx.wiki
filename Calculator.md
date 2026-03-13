<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Calculator</h1>
<p>The Calculator tool performs basic arithmetic between two numbers. The input order is first number, then operation, then second number.</p>
<hr>
<h2>Launching the Tool</h2>
<p>From the directory, type:</p>
<pre><code>&gt; calculator
</code></pre>
<p>or</p>
<pre><code>&gt; calc
</code></pre>
<hr>
<h2>Usage</h2>
<pre><code>Please enter your first number:
&gt; 10
Please enter the operation you would like to perform (+, -, *, /, **)
&gt; *
Please enter your second number:
&gt; 5
Your answer is 50.0
</code></pre>
<hr>
<h2>Supported Operations</h2>

Operation | Symbol | Notes
-- | -- | --
Addition | + |  
Subtraction | - |  
Multiplication | * |  
Division | / | Cannot divide by zero
Exponent | ** | See restrictions below


<hr>
<h2>Exponent Restrictions</h2>
<p>The <code>**</code> operator has a few restrictions that will return an error message rather than a result:</p>
<ul>
<li><strong>0 raised to 0 or a negative power</strong> — mathematically undefined</li>
<li><strong>A negative number raised to a fractional power</strong> — not supported (would produce a complex number)</li>
</ul>
<p>All other exponent combinations are valid, including negative exponents on non-zero bases and fractional exponents on positive numbers.</p>
<hr>
<h2>After the Calculation</h2>
<p>Once a result is displayed, you will be asked:</p>
<pre><code>Do this again? (y/n):
&gt;
</code></pre>
<ul>
<li>Type <code>y</code> to perform another calculation from the beginning.</li>
<li>Type anything else to return to the main directory prompt.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>