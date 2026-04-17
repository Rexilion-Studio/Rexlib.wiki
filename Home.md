<h1 data-path-to-node="1">🦖 Welcome to the Rexlib Wiki</h1>

<p data-path-to-node="2">
<b>Rexlib</b> is a lightweight, high-performance Lua library designed to eliminate boilerplate and speed up development.
It provides tools for math utilities, table management, async execution, and a reactive watcher system.
</p>

<hr data-path-to-node="3">

<h3 data-path-to-node="4">🚀 Quick Start</h3>

<p data-path-to-node="5">To get started, require Rexlib in your project:</p>

<pre><code>
local Rexlib = require(path.to.Rexlib)

Rexlib.runinBackground(function()
    print("This runs without blocking the main thread!")
end)
</code></pre>

<hr data-path-to-node="6">

<h3 data-path-to-node="7">📚 API Reference</h3>

<p data-path-to-node="8">
Explore Rexlib’s modules below. Each function is designed to reduce boilerplate and improve workflow speed.
</p>

<div data-path-to-node="9">
Module | Description
-- | --
Utility & Math | Percent tools, value helpers, discounts
Table Management | Cloning, filtering, removing, listing tables
Execution Logic | Coroutines, waits, repeat systems
Watchers | Reactive change detection system
Management | System control + watcher lifecycle tools
</div>

<hr data-path-to-node="10">

<h2 data-path-to-node="11">📊 Utility &amp; Math</h2>

<ul data-path-to-node="12">

<li>
<p><code>Rexlib.inPercent(value, maxvalue)</code></p>
<ul><li>Returns percentage of a value relative to its maximum</li></ul>
</li>

<li>
<p><code>Rexlib.getValue(value)</code></p>
<ul><li>Returns current runtime value (useful inside loops and watchers)</li></ul>
</li>

<li>
<p><code>Rexlib.Discount(percentagetodiscount, valuetodiscount)</code></p>
<ul><li>Applies percentage discount to a value (must be greater than 0)</li></ul>
</li>

</ul>

<hr data-path-to-node="13">

<h2 data-path-to-node="14">📋 Table Management</h2>

<ul data-path-to-node="15">

<li>
<p><code>Rexlib.cloneTable(table)</code></p>
<ul><li>Creates a deep copy of a table</li></ul>
</li>

<li>
<p><code>Rexlib.filter(table, condition)</code></p>
<ul><li>Filters a table using a condition function and returns a new one</li></ul>
</li>

<li>
<p><code>Rexlib.removeFromTable(table, listToRemove)</code></p>
<ul><li>Removes multiple values from a table efficiently</li></ul>
</li>

<li>
<p><code>Rexlib.listTable(table)</code></p>
<ul><li>Prints all keys and values for debugging purposes</li></ul>
</li>

</ul>

<hr data-path-to-node="16">

<h2 data-path-to-node="17">⚙️ Execution &amp; Logic</h2>

<ul data-path-to-node="18">

<li>
<p><code>Rexlib.wait(seconds)</code></p>
<ul><li>Precise delay function (best used in background threads)</li></ul>
</li>

<li>
<p><code>Rexlib.runinBackground(function)</code></p>
<ul><li>Runs a function in a coroutine without blocking execution</li></ul>
</li>

<li>
<p><code>Rexlib.repeatFunction(function, count)</code></p>
<ul><li>Repeats a function N times (use -1 for infinite loops)</li></ul>
</li>

</ul>

<hr data-path-to-node="19">

<h2 data-path-to-node="20">👁️ Watchers System</h2>

<ul data-path-to-node="21">

<li>
<p><code>Rexlib.changed(checkingFunction, returnThread)</code></p>
<ul><li>Creates a watcher that triggers when a value changes</li></ul>
</li>

<li>
<p><code>Rexlib.getValue(value)</code></p>
<ul><li>Reads live value state for watcher comparisons</li></ul>
</li>

</ul>

<hr data-path-to-node="22">

<h2 data-path-to-node="23">🛠️ Management Commands</h2>

<ul data-path-to-node="24">

<li>
<p><code>Rexlib.clearWatchers()</code></p>
<ul><li>Clears all active watchers (use only for full reset or shutdown)</li></ul>
</li>

<li>
<p><code>Rexlib.killWatcher(thread)</code></p>
<ul><li>Stops a specific watcher thread (may break dependent systems)</li></ul>
</li>

<li>
<p><code>Rexlib.listWatchers()</code></p>
<ul><li>Lists all active watchers currently running</li></ul>
</li>

<li>
<p><code>Rexlib.holdBreath()</code></p>
<ul><li>Pauses all watcher-based systems globally</li></ul>
</li>

<li>
<p><code>Rexlib.resumeBreath()</code></p>
<ul><li>Resumes all watcher-based systems</li></ul>
</li>

</ul>

<hr data-path-to-node="25">

<h2 data-path-to-node="26">📦 Important Notes</h2>

<ul data-path-to-node="27">
<li>Certain functions depend on the watcher system to function correctly</li>
<li>Clearing watchers may break active systems</li>
<li>Hold/Resume affects all reactive logic globally</li>
</ul>

<hr data-path-to-node="28">

<blockquote data-path-to-node="29">
CERTAIN REXLIB FUNCTIONS ARE REQUIRED TO RUN OTHER REXLIB FUNCTIONS!!!
</blockquote>

<p data-path-to-node="30">
This project was built as a first major release using GitHub. It is not perfect, but it is designed to save time and reduce repetitive coding work.
</p>

<p data-path-to-node="31">
-- Made by Seb and Fej
</p>