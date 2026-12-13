<h1>How to use IsaHtaEdge Utilitary Scripting???</h1>
<p>If you are a programmer (like me) and want a modern .hta (HTML Application), this is the solution, with lots of command codes&nbsp;to use!!! Using .ihe files</p>
<p>These are the commands and tags that are added to .ihe files (that use HTML code + custom tags &amp; commands):</p>
<h3>Supported Commands and Tags in <code>.ihe</code> Files</h3>
<p><code>.ihe</code>&nbsp;files combine <strong>HTML/CSS/JavaScript</strong> interfaces with window configuration, legacy Windows Script Host scripts, and native <strong>WebView2</strong> integration in <strong>IsaHtaEdge</strong>.</p>
<h4>1. Window Configuration (<code>&lt;APP:CONFIG&gt;</code>)</h4>
<p>Controls the window behavior and appearance when opening an <code>.ihe</code> file:</p>
<ul><li><code>title</code> / <code>caption</code>: sets the window title.</li><li><code>width</code> and <code>height</code>: sets the window width and height in pixels (values greater than <code>100</code>).</li><li><code>border</code>: sets the window border style (<code>none</code>, <code>dialog</code>, or <code>thin</code>).</li><li><code>controlbox</code>: shows or hides the title bar control buttons (<code>true</code>/<code>false</code>, <code>yes</code>/<code>no</code>, or <code>1</code>/<code>0</code>).</li></ul>
<h4>2. Script Blocks</h4>
<ul><li><code>&lt;script&gt;</code> / <code>&lt;script type="module"&gt;</code>: runs modern JavaScript inside WebView2 with full access to the DOM, CSS, and web APIs.</li><li><code>&lt;script=vbs&gt;</code>: runs VBScript blocks through Windows Script Host (<code>wscript.exe</code> by default, or <code>cscript.exe</code> when <code>host="cscript"</code> or <code>host="console"</code>).</li><li><code>&lt;script=jswsh&gt;</code>: runs Windows Script Host JScript blocks through <code>wscript.exe</code> (or <code>cscript.exe</code> when <code>host="cscript"</code> or <code>host="console"</code>).</li></ul>
<h4>3. Icon and Relative Paths</h4>
<ul><li><code>&lt;link rel="icon" ...&gt;</code>: sets a custom icon for the page/window (supporting relative paths in the <code>.ihe</code> directory, URLs, or <code>data:image/...</code>). If omitted, <strong>IsaHtaEdge</strong> automatically applies the default extension/application icon.</li><li><code>&lt;base href="[https://app.local/](https://app.local/)" /&gt;</code>: local base tag automatically injected into <code>&lt;head&gt;</code> to help resolve relative asset paths when loading <code>.ihe</code> files.</li></ul>
<h4>4. Windows Bridge (<code>window.chrome.webview.hostObjects.win</code>)</h4>
<p>Methods exposed to JavaScript through <code>WindowsBridge</code>:</p>
<ul><li><code>Alert(message)</code>: displays a Windows alert dialog titled <code>IsaHtaEdge</code>.</li><li><code>Run(command)</code>: launches a command, program, or file through the Windows shell.</li></ul>
<p><br></p>
# <<SITE:IMPORT>> Tag
Use `<SITE:IMPORT>` inside an `.ihe` file to launch or embed an external website directly inside IsaHtaEdge using the Microsoft Edge WebView2 runtime.

```HTML
<SITE:IMPORT
    url="https://example.com/"
    title="My Imported Site"
    mode="navigate"
    zoom="1.0"
    maximized="false"
    fullscreen="false"
    useragent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) IsaHtaEdge/1.0" />
```
### Supported Attributes
`url` / `src` / `href`: Target `http` or `https` address to load.

`title` / `caption`: Overrides the window title bar text.

`mode`: Chooses between `navigate` (opens the external site directly in its native origin, default) and `iframe` (embeds the site inside a full-bleed `<iframe>` while keeping local folder access via `https://app.local/`.

`zoom`: Sets the initial WebView2 zoom level (for example, `1.0`, `1.2`, or `120%`).

`maximized`: Opens the window maximized when set to `true` (`1` or `yes`).

`fullscreen`: Opens the window borderless and maximized when set to `true` (`1` or `yes`).

`useragent` / `ua`: Sets a custom `User-Agent` string on WebView2 settings for the session.
