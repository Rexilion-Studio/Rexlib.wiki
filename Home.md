<h1 data-path-to-node="2">🦖 Welcome to the Rexlib Wiki</h1><p data-path-to-node="3"><b data-path-to-node="3" data-index-in-node="0">Rexlib</b> is a lightweight, high-performance Lua library designed to eliminate boilerplate and simplify complex tasks. Whether you are managing tables, handling background tasks, or creating reactive watchers, Rexlib provides a streamlined API to get the job done.</p><hr data-path-to-node="4"><h3 data-path-to-node="5">🚀 Quick Start</h3><p data-path-to-node="6">To get started with Rexlib, simply require the module in your project:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c2775595771="" class="ng-tns-c2775595771-175 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c2775595771="" class="code-block ng-tns-c2775595771-175 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_2076ddcf14433e45&quot;,&quot;c_27e731a24eecd6c8&quot;,null,&quot;rc_6efc2962dea6e457&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwjCv-nlieGTAxUAAAAAHQAAAAAQngQ"><div _ngcontent-ng-c2775595771="" class="code-block-decoration header-formatted gds-title-s ng-tns-c2775595771-175 ng-star-inserted" style=""><span _ngcontent-ng-c2775595771="" class="ng-tns-c2775595771-175">Lua</span><div _ngcontent-ng-c2775595771="" class="buttons ng-tns-c2775595771-175 ng-star-inserted"><!----><button _ngcontent-ng-c2775595771="" aria-label="Kopírovať kód" mat-icon-button="" mattooltip="Kopírovať kód" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c2775595771-175 mat-unthemed ng-star-inserted" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_2076ddcf14433e45&quot;,&quot;c_27e731a24eecd6c8&quot;,null,&quot;rc_6efc2962dea6e457&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c2775595771="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><!----><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span><span class="mat-ripple mat-mdc-button-ripple"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c2775595771="" class="formatted-code-block-internal-container ng-tns-c2775595771-175"><div _ngcontent-ng-c2775595771="" class="animated-opacity ng-tns-c2775595771-175"><pre _ngcontent-ng-c2775595771="" class="ng-tns-c2775595771-175"><code _ngcontent-ng-c2775595771="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c2775595771-175"><span class="hljs-keyword">local</span> Rexlib = <span class="hljs-built_in">require</span>(<span class="hljs-built_in">path</span>.to.Rexlib)

<span class="hljs-comment">-- Example: Run a function in the background</span>
Rexlib.runinBackground(<span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">()</span></span>
    <span class="hljs-built_in">print</span>(<span class="hljs-string">"This is running without blocking the main thread!"</span>)
<span class="hljs-keyword">end</span>)
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><hr data-path-to-node="8"><h3 data-path-to-node="9">📚 API Reference</h3><p data-path-to-node="10">Explore the core modules of Rexlib to see what's possible:</p><div class="horizontal-scroll-wrapper">
Module | Description
-- | --
Utility & Math | Percentage calculations and value tracking.
Table Management | Deep cloning, filtering, and listing tools.
Execution Logic | Background tasks, custom waits, and loops.
Watchers | Reactive value checking and system cleanup.

</div><hr data-path-to-node="12"><h3 data-path-to-node="13">📊 Utility &amp; Math</h3><ul data-path-to-node="14"><li><p data-path-to-node="14,0,0"><code data-path-to-node="14,0,0" data-index-in-node="0">Rexlib.inPercent(value, maxvalue)</code></p><ul data-path-to-node="14,0,1"><li><p data-path-to-node="14,0,1,0,0">Returns the percentage of a value relative to its maximum.</p></li></ul></li><li><p data-path-to-node="14,1,0"><code data-path-to-node="14,1,0" data-index-in-node="0">Rexlib.getValue(Value)</code></p><ul data-path-to-node="14,1,1"><li><p data-path-to-node="14,1,1,0,0">Returns the current value. Useful for checking states mid-loop or inside watchers.</p></li></ul></li></ul><h3 data-path-to-node="15">📋 Table Management</h3><ul data-path-to-node="16"><li><p data-path-to-node="16,0,0"><code data-path-to-node="16,0,0" data-index-in-node="0">Rexlib.cloneTable(table)</code></p><ul data-path-to-node="16,0,1"><li><p data-path-to-node="16,0,1,0,0">Returns a complete deep copy of the target table.</p></li></ul></li><li><p data-path-to-node="16,1,0"><code data-path-to-node="16,1,0" data-index-in-node="0">Rexlib.filter(table, condition)</code></p><ul data-path-to-node="16,1,1"><li><p data-path-to-node="16,1,1,0,0">Returns a new table containing only items that pass the provided condition.</p></li></ul></li><li><p data-path-to-node="16,2,0"><code data-path-to-node="16,2,0" data-index-in-node="0">Rexlib.removeFromTable(table, listToRemove)</code></p><ul data-path-to-node="16,2,1"><li><p data-path-to-node="16,2,1,0,0">Efficiently removes multiple specified values from a target table.</p></li></ul></li><li><p data-path-to-node="16,3,0"><code data-path-to-node="16,3,0" data-index-in-node="0">Rexlib.listTable(table)</code></p><ul data-path-to-node="16,3,1"><li><p data-path-to-node="16,3,1,0,0">Debug tool that prints all keys and values within a table to the console.</p></li></ul></li></ul><h3 data-path-to-node="17">⚙️ Execution &amp; Logic</h3><ul data-path-to-node="18"><li><p data-path-to-node="18,0,0"><code data-path-to-node="18,0,0" data-index-in-node="0">Rexlib.wait(seconds)</code></p><ul data-path-to-node="18,0,1"><li><p data-path-to-node="18,0,1,0,0">A precise yielding function. Best used within background threads.</p></li></ul></li><li><p data-path-to-node="18,1,0"><code data-path-to-node="18,1,0" data-index-in-node="0">Rexlib.runinBackground(function)</code></p><ul data-path-to-node="18,1,1"><li><p data-path-to-node="18,1,1,0,0">Wraps the function in a coroutine, allowing it to run without yielding the main script.</p></li></ul></li><li><p data-path-to-node="18,2,0"><code data-path-to-node="18,2,0" data-index-in-node="0">Rexlib.repeatFunction(function, count)</code></p><ul data-path-to-node="18,2,1"><li><p data-path-to-node="18,2,1,0,0">Repeats a function <code data-path-to-node="18,2,1,0,0" data-index-in-node="19">n</code> times. Set <code data-path-to-node="18,2,1,0,0" data-index-in-node="32">count</code> to <code data-path-to-node="18,2,1,0,0" data-index-in-node="41">-1</code> for an infinite loop.</p></li></ul></li></ul><h3 data-path-to-node="19">👁️ Watchers &amp; Management</h3><ul data-path-to-node="20"><li><p data-path-to-node="20,0,0"><code data-path-to-node="20,0,0" data-index-in-node="0">Rexlib.changed(checkingFunction, bool)</code></p><ul data-path-to-node="20,0,1"><li><p data-path-to-node="20,0,1,0,0">Monitors the output of a function. Returns a table indicating when the value has changed.</p></li></ul></li><li><p data-path-to-node="20,1,0"><code data-path-to-node="20,1,0" data-index-in-node="0">Rexlib.clearWatchers()</code></p><ul data-path-to-node="20,1,1"><li><p data-path-to-node="20,1,1,0,0"><b data-path-to-node="20,1,1,0,0" data-index-in-node="0">Management Command:</b> Clears all active watchers. Use this during system shutdowns or major resets.</p></li></ul></li></ul><hr data-path-to-node="21"><h3 data-path-to-node="22">🤝 Contributing &amp; Support</h3><p data-path-to-node="23">Rexlib is developed by <b data-path-to-node="23" data-index-in-node="23">Rexilion Studio</b>. If you encounter bugs or have feature requests for v1.1, please visit the following:</p><ul data-path-to-node="24"><li><p data-path-to-node="24,0,0">🛠️ <response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><link-block _nghost-ng-c4128793340="" class="ng-star-inserted"><!----><!----><a _ngcontent-ng-c4128793340="" target="_blank" rel="noopener" externallink="" _nghost-ng-c3993669497="" jslog="197247;track:generic_click,impression,attention;BardVeMetadataKey:[[&quot;r_2076ddcf14433e45&quot;,&quot;c_27e731a24eecd6c8&quot;,null,&quot;rc_6efc2962dea6e457&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" href="https://www.google.com/search?q=https://github.com/Rexilion-Studio/Rexlib/issues" class="ng-star-inserted" data-hveid="0" decode-data-ved="1" data-ved="0CAAQ_4QMahgKEwjCv-nlieGTAxUAAAAAHQAAAAAQowQ">Issue Tracker</a><!----></link-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></p></li><li><p data-path-to-node="24,1,0">💬 <response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><link-block _nghost-ng-c4128793340="" class="ng-star-inserted"><!----><!----><a _ngcontent-ng-c4128793340="" target="_blank" rel="noopener" externallink="" _nghost-ng-c3993669497="" jslog="197247;track:generic_click,impression,attention;BardVeMetadataKey:[[&quot;r_2076ddcf14433e45&quot;,&quot;c_27e731a24eecd6c8&quot;,null,&quot;rc_6efc2962dea6e457&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" href="https://www.google.com/search?q=https://discord.gg/YOUR_LINK_HERE" class="ng-star-inserted" data-hveid="0" decode-data-ved="1" data-ved="0CAAQ_4QMahgKEwjCv-nlieGTAxUAAAAAHQAAAAAQpAQ">Discord Support</a><!----></link-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></p></li><li><p data-path-to-node="24,2,0">💎 <response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><link-block _nghost-ng-c4128793340="" class="ng-star-inserted"><!----><!----><a _ngcontent-ng-c4128793340="" target="_blank" rel="noopener" externallink="" _nghost-ng-c3993669497="" jslog="197247;track:generic_click,impression,attention;BardVeMetadataKey:[[&quot;r_2076ddcf14433e45&quot;,&quot;c_27e731a24eecd6c8&quot;,null,&quot;rc_6efc2962dea6e457&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" href="https://www.google.com/search?q=https://patreon.com/RexilionStudio" class="ng-star-inserted" data-hveid="0" decode-data-ved="1" data-ved="0CAAQ_4QMahgKEwjCv-nlieGTAxUAAAAAHQAAAAAQpQQ">Patreon</a><!----></link-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></p></li></ul><blockquote data-path-to-node="25"><p data-path-to-node="25,0"><i data-path-to-node="25,0" data-index-in-node="0">Rexilion Studio — Innovation through simplicity.</i></p></blockquote>🦖 Welcome to the Rexlib Wiki

Rexlib is a lightweight, high-performance Lua library designed to eliminate boilerplate and simplify complex tasks. Whether you are managing tables, handling background tasks, or creating reactive watchers, Rexlib provides a streamlined API to get the job done.
🚀 Quick Start

To get started with Rexlib, simply require the module in your project:
Lua

local Rexlib = require(path.to.Rexlib)

-- Example: Run a function in the background
Rexlib.runinBackground(function()
    print("This is running without blocking the main thread!")
end)

📚 API Reference

Explore the core modules of Rexlib to see what's possible:
Module	Description
[Utility & Math](https://www.google.com/search?q=%23-utility--math)	Percentage calculations and value tracking.
[Table Management](https://www.google.com/search?q=%23-table-management)	Deep cloning, filtering, and listing tools.
[Execution Logic](https://www.google.com/search?q=%23-execution--logic)	Background tasks, custom waits, and loops.
[Watchers](https://www.google.com/search?q=%23-watchers--management)	Reactive value checking and system cleanup.
📊 Utility & Math

    Rexlib.inPercent(value, maxvalue)

        Returns the percentage of a value relative to its maximum.

    Rexlib.getValue(Value)

        Returns the current value. Useful for checking states mid-loop or inside watchers.

📋 Table Management

    Rexlib.cloneTable(table)

        Returns a complete deep copy of the target table.

    Rexlib.filter(table, condition)

        Returns a new table containing only items that pass the provided condition.

    Rexlib.removeFromTable(table, listToRemove)

        Efficiently removes multiple specified values from a target table.

    Rexlib.listTable(table)

        Debug tool that prints all keys and values within a table to the console.

⚙️ Execution & Logic

    Rexlib.wait(seconds)

        A precise yielding function. Best used within background threads.

    Rexlib.runinBackground(function)

        Wraps the function in a coroutine, allowing it to run without yielding the main script.

    Rexlib.repeatFunction(function, count)

        Repeats a function n times. Set count to -1 for an infinite loop.

👁️ Watchers & Management

    Rexlib.changed(checkingFunction, bool)

        Monitors the output of a function. Returns a table indicating when the value has changed.

    Rexlib.clearWatchers()

        Management Command: Clears all active watchers. Use this during system shutdowns or major resets.

🤝 Contributing & Support

Rexlib is developed by Rexilion Studio. If you encounter bugs or have feature requests for v1.1, please visit the following:

    🛠️ [Issue Tracker](https://www.google.com/search?q=https://github.com/Rexilion-Studio/Rexlib/issues)

    💬 [Discord Support](https://www.google.com/search?q=https://discord.gg/YOUR_LINK_HERE)

    💎 [Patreon](https://www.google.com/search?q=https://patreon.com/RexilionStudio)

    Rexilion Studio — Innovation through simplicity.