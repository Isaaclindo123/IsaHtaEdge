<h1>How to use IsaHtaEdge???</h1>
<p>If you are a programmer (like me) and want a modern .hta (HTML Application), this is the solution, with lots of command codes&nbsp;to use!!! Using .ihe files</p>
<p>These are the commands and tags that are added to .ihe files (that use HTML code + custom tags &amp; commands):</p>
<h3>Supported Commands and Tags in <code>.ihe</code> Files</h3>
<p><code>.ihe</code>&nbsp; files combine <strong>HTML/CSS/JavaScript</strong> interfaces with window configuration, legacy Windows Script Host scripts, and native <strong>WebView2</strong> integration in <strong>IsaHtaEdge</strong>.</p>
<h4>1. Window Configuration (<code>&lt;APP:CONFIG&gt;</code>)</h4>
<p>Controls the window behavior and appearance when opening an <code>.ihe</code> file:</p>
<ul><li><code>title</code> / <code>caption</code>: sets the window title.</li><li><code>width</code> and <code>height</code>: sets the window width and height in pixels (values greater than <code>100</code>).</li><li><code>border</code>: sets the window border style (<code>none</code>, <code>dialog</code>, or <code>thin</code>).</li><li><code>controlbox</code>: shows or hides the title bar control buttons (<code>true</code>/<code>false</code>, <code>yes</code>/<code>no</code>, or <code>1</code>/<code>0</code>).</li></ul>
<h4>2. Script Blocks</h4>
<ul><li><code>&lt;script&gt;</code> / <code>&lt;script type="module"&gt;</code>: runs modern JavaScript inside WebView2 with full access to the DOM, CSS, and web APIs.</li><li><code>&lt;script=vbs&gt;</code>: runs VBScript blocks through Windows Script Host (<code>wscript.exe</code> by default, or <code>cscript.exe</code> when <code>host="cscript"</code> or <code>host="console"</code>).</li><li><code>&lt;script=jswsh&gt;</code>: runs Windows Script Host JScript blocks through <code>wscript.exe</code> (or <code>cscript.exe</code> when <code>host="cscript"</code> or <code>host="console"</code>).</li></ul>
<h4>3. Icon and Relative Paths</h4>
<ul><li><code>&lt;link rel="icon" ...&gt;</code>: sets a custom icon for the page/window (supporting relative paths in the <code>.ihe</code> directory, URLs, or <code>data:image/...</code>). If omitted, <strong>IsaHtaEdge</strong> automatically applies the default extension/application icon.</li><li><code>&lt;base href="https://app.local/"&gt;</code>: local base tag automatically injected into <code>&lt;head&gt;</code> to help resolve relative asset paths when loading <code>.ihe</code> files.</li></ul>
<h4>4. Windows Bridge (<code>window.chrome.webview.hostObjects.win</code>)</h4>
<p>Methods exposed to JavaScript through <code>WindowsBridge</code>:</p>
<ul><li><code>Alert(message)</code>: displays a Windows alert dialog titled <code>IsaHtaEdge</code>.</li><li><code>Run(command)</code>: launches a command, program, or file through the Windows shell.</li></ul><p><strong>IN IH2:</strong></p><p><code>&lt;SITE:IMPORT&gt;</code> Tag</p><p>Use <code>&lt;SITE:IMPORT&gt;</code> inside an <code>.ihe</code> file to launch or embed an external website directly inside <b>IsaHtaEdge</b> using the Microsoft Edge WebView2 runtime.</p><p><span class="ng-tns-c2966385472-101">HTML</span></p><p><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></p><pre>
&lt;SITE:IMPORT
    url="https://example.com/"
    title="My Imported Site"
    mode="navigate"
    zoom="1.0"
    maximized="false"
    fullscreen="false"
    useragent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) IsaHtaEdge/1.0" /&gt;
</pre><h3>Supported Attributes</h3><ul><li><b><code>url</code> / <code>src</code> / <code>href</code>:</b> Target <code>http</code> or <code>https</code> address to load.</li><li><b><code>title</code> / <code>caption</code>:</b> Overrides the window title bar text.</li><li><b><code>mode</code>:</b> Chooses between <code>navigate</code> (opens the external site directly in its native origin, default) and <code>iframe</code> (embeds the site inside a full-bleed <code>&lt;iframe&gt;</code> while keeping local folder access via <code>[https://app.local/](https://app.local/)</code>).</li><li><b><code>zoom</code>:</b> Sets the initial WebView2 zoom level (for example, <code>1.0</code>, <code>1.2</code>, or <code>120%</code>).</li><li><b><code>maximized</code>:</b> Opens the window maximized when set to <code>true</code> (<code>1</code> or <code>yes</code>).</li><li><b><code>fullscreen</code>:</b> Opens the window borderless and maximized when set to <code>true</code> (<code>1</code> or <code>yes</code>).</li><li><b><code>useragent</code> / <code>ua</code>:</b> Sets a custom <code>User-Agent</code> string in WebView2 settings for the session.</li></ul>
<p>
  <strong>IsaHtaEdge</strong> is a desktop runtime and browser built with <strong>C# WinForms + WebView2</strong>
  (<code>.NET 10.0-windows</code>) designed to open and execute <strong><code>.ihe</code></strong> files, combining
  web interfaces (HTML, CSS, and JavaScript), window configuration (<code>&lt;APP:CONFIG&gt;</code> and
  <code>&lt;SITE:IMPORT&gt;</code>), automatic icon/favicon syncing, and polyglot
  <code>&lt;script=...&gt;</code> blocks or on-demand execution via <code>WindowsBridge</code>.
</p>

<h2>Key Features</h2>
<ul>
  <li>
    <strong>Core 15-language runtime:</strong> <code>cmd</code>, <code>powershell</code>, <code>vbs</code>,
    <code>jswsh</code>, <code>node</code>, <code>ts</code>, <code>python</code>, <code>php</code>,
    <code>sql</code> (SQL Server Express via <code>sqlcmd.exe</code> and local fallback via
    <code>sqlite3.exe</code>), <code>c</code>, <code>cpp</code>, <code>cs</code>, <code>java</code>,
    <code>rust</code>, and <code>go</code>.
  </li>
  <li>
    <strong>Bidirectional bridge (<code>window.chrome.webview.hostObjects.win</code>):</strong> exposes
    <code>Alert</code>, <code>Run</code>, and <code>RunScript(language, code, attributesJson)</code> to trigger
    scripts from UI buttons.
  </li>
  <li>
    <strong>Output directly inside the UI:</strong> supports <code>capture: "true"</code> and
    <code>callbackId</code>, dispatching the <code>isahtaedge:scriptOutput</code> event (and
    <code>window.onIsaScriptOutput</code>) with <code>exitCode</code>, <code>output</code>, <code>isError</code>,
    and <code>timestamp</code>.
  </li>
  <li>
    <strong>Safe HTML/JS parser:</strong> <code>ExtrairScriptsLegados</code> protects standard
    <code>&lt;script&gt;...&lt;/script&gt;</code> blocks without <code>=</code> in the opening tag to avoid
    conflicts with template strings and code snippets displayed on screen.
  </li>
  <li>
    <strong><code>.ihe</code> file association &amp; virtual folder:</strong> maps the file's directory to
    <a href="https://app.local/">https://app.local/</a> and automatically syncs window icons and favicons.
  </li>
</ul>

<h2>How to Install &amp; Run</h2>
<ol>
  <li>Extract the <strong>IsaHtaEdge</strong> package to a local folder (avoid running it directly from locked temporary directories).</li>
  <li>Make sure the <strong>Microsoft Edge WebView2 Runtime</strong> is installed on Windows.</li>
  <li>Launch <code>IsaHtaEdge.exe</code> or double-click any <code>.ihe</code> file.</li>
  <li><strong>Build/update tip:</strong> before overwriting the executable during local testing, close any running instance of <code>IsaHtaEdge.exe</code> to avoid file-in-use locks.</li>
</ol>

<h2><code>&lt;script=...&gt;</code> Block Syntax</h2>
<p>
  <code>&lt;script=...&gt;</code> blocks extracted from an <code>.ihe</code> file execute on load (or on click via
  <code>win.RunScript</code>):
</p>

<pre><code>&lt;script=python keepopen="true"&gt;
import sys
print("[Python]", sys.version.split()[0])
&lt;/script&gt;

&lt;script=sql server=".\SQLEXPRESS" database="master" trusted="true" trustcert="true" keepopen="true"&gt;
SELECT @@SERVERNAME AS ServerName, DB_NAME() AS CurrentDb;
&lt;/script&gt;

&lt;script=sql engine="sqlite" db=":memory:" keepopen="true"&gt;
SELECT 'SQLite OK' AS status, sqlite_version() AS version;
&lt;/script&gt;</code></pre>

<h3>Supported Attributes</h3>
<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Applies to</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>keepopen</code></td>
      <td>All</td>
      <td>Keeps the console window open after finishing (<code>true</code>/<code>false</code>)</td>
    </tr>
    <tr>
      <td><code>noconsole</code></td>
      <td>All</td>
      <td>Hides the console window when supported</td>
    </tr>
    <tr>
      <td><code>host</code></td>
      <td><code>vbs</code>, <code>jswsh</code></td>
      <td>Selects <code>cscript</code> (console) or <code>wscript</code> (GUI)</td>
    </tr>
    <tr>
      <td><code>engine</code></td>
      <td><code>sql</code></td>
      <td><code>mssql</code> (<code>sqlcmd.exe</code>, default) or <code>sqlite</code> (<code>sqlite3.exe</code>)</td>
    </tr>
    <tr>
      <td><code>server</code> / <code>instance</code></td>
      <td><code>sql</code> (MSSQL)</td>
      <td>SQL Server instance (default: <code>.\SQLEXPRESS</code>)</td>
    </tr>
    <tr>
      <td><code>database</code> / <code>db</code></td>
      <td><code>sql</code></td>
      <td>Database name (MSSQL) or <code>.db</code> path / <code>:memory:</code> (SQLite)</td>
    </tr>
    <tr>
      <td><code>trusted</code> / <code>user</code> / <code>password</code></td>
      <td><code>sql</code> (MSSQL)</td>
      <td>Windows Authentication (<code>-E</code>) or SQL login</td>
    </tr>
    <tr>
      <td><code>trustcert</code></td>
      <td><code>sql</code> (MSSQL)</td>
      <td>Passes <code>-C</code> to trust local server certificates</td>
    </tr>
    <tr>
      <td><code>capture</code> / <code>callbackId</code></td>
      <td><code>RunScript</code></td>
      <td>Captures <code>stdout</code>/<code>stderr</code> and returns via <code>isahtaedge:scriptOutput</code></td>
    </tr>
  </tbody>
</table>

<h2>Button Call Example (<code>WindowsBridge</code>)</h2>
<pre><code>const bridge = window.chrome?.webview?.hostObjects?.win;
const callbackId = "cb_" + Date.now();

window.addEventListener("isahtaedge:scriptOutput", (e) =&gt; {
  console.log(e.detail.language, e.detail.exitCode, e.detail.output);
});

bridge?.RunScript(
  "python",
  "print('Hello from bridge!')",
  JSON.stringify({ capture: "true", callbackId })
);</code></pre>

<h2>Runtime Requirements by Language</h2>
<ul>
  <li><strong>Built into Windows:</strong> <code>cmd</code>, <code>powershell</code>, <code>vbs</code>, <code>jswsh</code>.</li>
  <li>
    <strong>External (must be in <code>PATH</code>):</strong> <code>node</code>, <code>tsc</code> (for <code>ts</code>),
    <code>python</code>/<code>py</code>, <code>php</code>, <code>sqlcmd</code> or <code>sqlite3</code>, <code>gcc</code>/<code>clang</code>,
    <code>g++</code>/<code>clang++</code>, <code>dotnet</code>, <code>javac</code>/<code>java</code>, <code>rustc</code>, <code>go</code>.
  </li>
</ul>

<h2>Security &amp; Best Practices</h2>
<ul>
  <li>Avoid storing plaintext passwords inside distributed <code>.ihe</code> files; for local SQL Server Express, prefer <code>trusted="true"</code>.</li>
  <li>For <code>vbs</code>/<code>jswsh</code> blocks with <code>capture: "true"</code>, use <code>host="cscript"</code> so output is written to <code>stdout</code>.</li>
  <li>Review third-party <code>.ihe</code> files before running them, since they can launch local processes.</li>
</ul>
