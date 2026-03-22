<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Calculator</h1>
<p>The Calculator tool performs arithmetic between two numbers. The input order is first number, then operation, then second number.</p>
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
Available operations:
+    - addition
-    - subtraction
*    - multiplication
/    - division
**   - exponentiation
sqrt - square root
%    - percentage (num2% of num1)
//   - floor division (integer division)
Please enter the operation you would like to perform:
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
Square Root | sqrt | Applied to the first number only
Percentage | % | Calculates num2% of num1
Floor Division | // | Returns the whole number quotient, no remainder. Cannot divide by zero


<hr>
<h2>Exponent Restrictions</h2>
<p>The <code>**</code> operator has a few restrictions that will return an error message rather than a result:</p>
<ul>
<li><strong>0 raised to 0 or a negative power</strong> — mathematically undefined</li>
<li><strong>A negative number raised to a fractional power</strong> — not supported (would produce a complex number)</li>
</ul>
<p>All other exponent combinations are valid, including negative exponents on non-zero bases and fractional exponents on positive numbers.</p>
<hr>
<h2>Square Root</h2>
<p><code>sqrt</code> only requires a first number — you will not be asked for a second number. The square root of a negative number is not supported.</p>
<hr>
<h2>Percentage</h2>
<p><code>%</code> calculates what num2% of num1 is. For example:</p>
<pre><code>Please enter your first number:
&gt; 200
&gt; %
Please enter the percentage you would like to calculate. e.g., 50 for 50%:
&gt; 25
Your answer is 50.0
</code></pre>
<hr>
<h2>Floor Division</h2>
<p><code>//</code> divides two numbers and returns the whole number result, discarding any remainder. For example:</p>
<pre><code>Please enter your first number:
&gt; 7
&gt; //
Please enter your second number:
&gt; 2
Your answer is 3
</code></pre>
<p>Regular division of <code>7 / 2</code> would give <code>3.5</code> — floor division discards the <code>.5</code> and returns <code>3</code>.</p>
<hr>
<h2>Colours</h2>
<ul>
<li>The operations list header displays in <strong>yellow</strong></li>
<li>Results display in <strong>green</strong></li>
<li>Error messages such as invalid operations and divide by zero display in <strong>red</strong></li>
</ul>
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