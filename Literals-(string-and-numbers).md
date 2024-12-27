<html><head></head><body><h3>Wiki: Literals and Functions in Templates</h3>
<p>This document explains the syntax, rules, and limitations of <strong>string literals</strong>, <strong>number literals</strong>, and their integration within <strong>functions</strong> in template syntax. Templates support embedding functions with literals as arguments, such as <code>{{ function("string", 123, 45.67) }}</code>.</p>
<hr>
<h2>Syntax Overview</h2>
<p><strong>Supported Argument Types</strong>:</p>
<ul>
<li><strong>String Literals</strong>: <code>"string_value"</code></li>
<li><strong>Number Literals</strong>: <code>integer</code> or <code>float</code></li>
</ul>
</li>
</ol>
<hr>
<h3><strong>String Literals</strong></h3>
<p>String literals are enclosed in double quotes (<code>"</code>), allowing for escape sequences.</p>
<h4>Syntax Rules:</h4>
<ol>
<li>
<p><strong>Double Quotes</strong>: Strings must start and end with <code>"</code>.</p>
<ul>
<li>Example: <code>"hello world"</code></li>
</ul>
</li>
<li>
<p><strong>Escape Sequences</strong>: Use a backslash (<code>\</code>) to escape characters like quotes or backslashes.</p>
<ul>
<li>Example: <code>"This is a \"valid\" string"</code></li>
</ul>
</li>
<li>
<p><strong>Proper Termination</strong>: Strings must end with a closing quote. Unterminated strings result in an error.</p>
</li>
</ol>
<h4>Example:</h4>
<pre><code class="language-text">{{ print_message("Hello, World!") }}
{{ concat("foo", "bar") }}
</code></pre>
<hr>
<h3><strong>Number Literals</strong></h3>
<p>Number literals can be integers or floats.</p>
<h4>Syntax Rules:</h4>
<ol>
<li>
<p><strong>Integers</strong>: Whole numbers without a decimal point.</p>
<ul>
<li>Example: <code>42</code></li>
</ul>
</li>
<li>
<p><strong>Floats</strong>: Numbers with a single decimal point.</p>
<ul>
<li>Example: <code>3.14159</code></li>
</ul>
</li>
<li>
<p><strong>Restrictions</strong>:</p>
<ul>
<li>A float can have only one decimal point (<code>.</code>).</li>
<li>Numbers cannot contain invalid characters like letters.</li>
</ul>
</li>
</ol>
<h4>Example:</h4>
<pre><code class="language-text">{{ add_numbers(10, 20.5) }}
</code></pre>
<hr>
<h2>Advanced Template Examples</h2>
<h3><strong>1. Simple Function with Literals</strong></h3>
<pre><code class="language-text">{{ greet("Alice") }}
</code></pre>
<p><strong>Explanation:</strong></p>
<ul>
<li>Calls the function <code>greet</code> with one string literal, <code>"Alice"</code>.</li>
</ul>
<hr>
<h3><strong>2. Function with Mixed Literals</strong></h3>
<pre><code class="language-text">{{ calculate("Circle", 10, 3.14159) }}
</code></pre>
<p><strong>Explanation:</strong></p>
<ul>
<li>Calls the function <code>calculate</code> with a string (<code>"Circle"</code>), an integer (<code>10</code>), and a float (<code>3.14159</code>).</li>
</ul>
<hr>
<h3><strong>3. Nested Functions</strong></h3>
<pre><code class="language-text">{{ outer_function("data", inner_function(123, "nested")) }}
</code></pre>
<p><strong>Explanation:</strong></p>
<ul>
<li>Calls <code>outer_function</code> with two arguments:
<ul>
<li>A string (<code>"data"</code>)</li>
<li>The result of <code>inner_function</code>, which takes an integer (<code>123</code>) and a string (<code>"nested"</code>).</li>
</ul>
</li>
</ul>
<hr>
<h2>Syntax Errors and Handling</h2>

Error Type | Message | Cause
-- | -- | --
Invalid String Syntax | Unterminated string literal | Missing closing quote (").
Invalid Number Syntax | The float just needs one '.' | A float contains more than one decimal point.
Invalid Character in Number | Invalid character in Number literal | Letters or symbols in a numeric value.
Missing Parentheses | Missing ')' in function call | Function arguments not properly enclosed.
Unknown Function | Function not implemented: {name} | Called function does not exist.

<h3>Limitations and Restrictions</h3>
<ol>
<li><strong>Functions Must Be Defined</strong>: Only implemented functions can be called.</li>
<li><strong>Argument Validation</strong>: Arguments must match the expected type and format.</li>
<li><strong>No Inline Arithmetic</strong>: Arithmetic operations (e.g., <code>10 + 20</code>) are not allowed directly in templates.</li>
</ol>
<hr>
<p>This guide serves as a reference for understanding and using literals and functions in templates. Proper handling ensures seamless integration of strings and numbers in dynamic function calls. Let me know if you'd like additional examples!</p></body></html>