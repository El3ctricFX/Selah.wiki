<h1>Plugins & Extensions</h1>
<p>Selah supports community plugins that can add entirely new views, custom home screens, and interactive blocks directly into your notes.</p>

<h2>📥 Installing Community Plugins</h2>
<p>The easiest and safest way to install plugins is directly inside the app:</p>
<ol>
  <li>Open Selah and go to <strong>Settings &gt; Plugins</strong>.</li>
  <li>Click <strong>Browse Community Plugins</strong>.</li>
  <li>Find a plugin and click <strong>Install</strong>.</li>
</ol>
<p><em>Selah automatically verifies the code against a locked registry to ensure the plugin hasn't been tampered with.</em></p>

<h2>📂 Installing Plugins Manually</h2>
<p>If you downloaded a plugin from GitHub or a friend (and it's not in the Community list), you can install it in seconds:</p>
<ol>
  <li>If the plugin was downloaded as a <code>.zip</code> file, extract (unzip) it first so you have a normal folder.</li>
  <li>Open Selah and go to <strong>Settings &gt; Plugins</strong>.</li>
  <li>Click the blue <strong>Import Plugin</strong> button at the top.</li>
  <li>Select the folder that contains the <code>manifest.json</code> and <code>index.js</code>.</li>
  <li>Selah will automatically copy the files to the correct location and load the plugin!</li>
</ol>

<h2>🛠️ Creating Your Own Plugins</h2>
<p>If you know how to code (or want to learn), you can build your own plugins to extend Selah! Plugins are written in JavaScript and can use React to create custom interfaces.</p>

<p>To learn how the Plugin API works and how to publish your plugin to the Community Registry, please read the Developer Documentation:</p>

<ul>
  <li><a href="https://github.com/El3ctricFX/selah-plugins/wiki/API-Reference" target="_blank"><strong>Plugin API Reference</strong></a></li>
  <li><a href="https://github.com/El3ctricFX/selah-plugins/wiki/Submission-Guide" target="_blank"><strong>How to Submit a Plugin</strong></a></li>
</ul>