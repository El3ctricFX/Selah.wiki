<h2>📥 How to Install a Plugin</h2>
<p>If you downloaded a plugin from the community (usually a <code>.zip</code> file), here is how to install it:</p>
<ol>
  <li>Extract the plugin folder (it should contain a <code>manifest.json</code> and an <code>index.js</code>).</li>
  <li>Open your Selah vault folder on your computer.</li>
  <li>Find the hidden <code>.plugins</code> folder (create it if it doesn't exist).</li>
  <li>Drop the plugin folder inside <code>.plugins</code>.</li>
  <li>Open Selah and go to <strong>Settings &gt; General</strong> and make sure "Enable plugins" is turned on.</li>
  <li>Go to <strong>Settings &gt; Plugins</strong> and click <strong>"Reload plugins"</strong>.</li>
</ol>
<hr>
<h1>Selah Plugin API Documentation</h1>
<p>Welcome to the Selah Plugin API! Selah supports community plugins that can extend the app in powerful ways—from adding entirely new views to your sidebar, to injecting custom widgets, shortcuts, and even whole custom home screens.</p>
<h2>⚠️ Security & Trust Warning</h2>
<p>Plugins are executable JavaScript code that run inside Selah with access to the app environment and Tauri APIs. <strong>Only install plugins from authors you trust.</strong></p>
<p>While Selah provides a sandboxed file system (<code>ctx.fs</code>) for plugins to store their own data, this is an advisory boundary, not a hard security sandbox. Always review the code of a plugin before installing it.</p>
<hr>
<h2>Getting Started</h2>
<p>Plugins live in the <code>.plugins/</code> folder inside your vault.</p>
<h3>Folder Structure</h3>
<pre><code class="language-text">&lt;vault&gt;/.plugins/my-plugin/
├── manifest.json
├── index.js
└── data/           &lt;-- Automatically created by Selah for storing plugin files</code></pre>
<h3>manifest.json</h3>
<p>Every plugin must have a <code>manifest.json</code> at the root of its folder:</p>
<pre><code class="language-json">{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": "Your Name",
  "apiVersion": 1,
  "permissions": ["filesystem"]
}</code></pre>
<p><em>Note: The <code>id</code> must be alphanumeric with dashes or underscores (no spaces). <code>apiVersion</code> must be <code>1</code>. The <code>permissions</code> array is optional and is only used to warn the user on the plugin card.</em></p>
<h3>index.js</h3>
<p>The <code>index.js</code> file is executed when the app loads or when the plugin is reloaded. Selah passes an API object called <code>selah</code> into this file. Top-level <code>await</code> is supported.</p>
<pre><code class="language-javascript">// A simple category type
selah.registerCategoryType({
    id: "my-type", 
    label: "My Type", 
    icon: "✨",
    render(container, ctx) {
        container.textContent = "Hello from " + ctx.name;
        return () => { /* optional cleanup */ };
    }
});</code></pre>
<hr>
<h2>Category Types</h2>
<p>Category Types allow you to create entirely new views in Selah's sidebar. When rendering, you receive a <code>ctx</code> object with:</p>
<ul>
  <li><code>ctx.dir</code>: Absolute path to this category's folder.</li>
  <li><code>ctx.vaultPath</code>: Absolute path to the vault.</li>
  <li><code>ctx.fs</code>: Sandboxed file storage (scoped to this category's folder).</li>
  <li><code>ctx.sidebarContainer</code>: An empty DOM element in the sidebar you can render into.</li>
  <li><code>ctx.theme</code>: An object containing Tailwind CSS classes (<code>bg</code>, <code>surface</code>, <code>border</code>, <code>text</code>, <code>accent</code>).</li>
</ul>
<pre><code class="language-javascript">selah.registerCategoryType({
    id: "my-custom-view",
    label: "My Custom View",
    icon: "🚀",
    layout: "default", // "default" shows sidebar. "full" currently behaves the same.
    render(container, ctx) {
        container.innerHTML = `&lt;h1 style="color: var(--c-text)"&gt;Welcome to ${ctx.name}&lt;/h1&gt;`;
        return () => { container.innerHTML = ""; }; // Cleanup
    },
    // Optional: Actions users can pin as Home Screen shortcuts
    shortcutActions: [
        {
            id: "do-something",
            label: "Do Something Cool",
            icon: "✨",
            run() {
                console.log("Shortcut clicked!");
            }
        }
    ]
});</code></pre>
<hr>
<h2>Home Screen Integrations</h2>
<p>Plugins have three distinct ways to interact with the Home Screen.</p>
<h3>1. Home Widgets</h3>
<p>Widgets are injected into specific slots on the default Home Screen. Users toggle these in <strong>Settings &gt; Home &gt; Widgets</strong>.</p>
<pre><code class="language-javascript">selah.registerHomeWidget({
    id: "my-widget",
    label: "My Widget",
    icon: "📖",
    // Options: "header", "above-shortcuts", "below-shortcuts", "above-verse"
    slot: "above-verse", 
    render(container, ctx) {
        container.textContent = "Hello";
        return () => { /* optional cleanup */ };
    }
});</code></pre>
<h3>2. Home Shortcuts</h3>
<p>Single buttons that appear on the Home Screen. Users toggle these in <strong>Settings &gt; Home &gt; Widgets</strong>.</p>
<pre><code class="language-javascript">selah.registerShortcut({
    id: "open-timer",
    label: "Start Timer",
    icon: "⏱️",
    onClick() { console.log("Timer started!"); }
});</code></pre>
<h3>3. Custom Home Screens</h3>
<p>Completely replaces the default Home layout (greeting, search bar, shortcuts). <strong>Note:</strong> The Psalm 19:14 verse is always pinned at the bottom and cannot be removed.</p>
<pre><code class="language-javascript">selah.registerHomeScreen({
    id: "sveltab-clone",
    label: "Sveltab Layout",
    description: "A completely custom home screen",
    render(container, ctx) {
        // Use React, vanilla JS, or a library like Gridstack here!
        container.innerHTML = `&lt;div style="color: var(--c-text); padding: 20px;"&gt;My Home Screen&lt;/div&gt;`;
    }
});</code></pre>
<hr>
<h2>Utilities &amp; APIs</h2>
<h3>The Selah Rich Text Editor (<code>selah.Editor</code>)</h3>
<p>Plugins have access to the exact same Rich Text Editor used in Selah's Daily Journal and Abba views. This means <strong>users can use <code>[[</code> wiki-links and the <code>/</code> slash menu inside your plugin!</strong></p>
<pre><code class="language-javascript">// Requires React and ReactDOM (passed as the 2nd and 3rd arguments to index.js)
render(container, ctx, React, ReactDOM) {
    const root = ReactDOM.createRoot(container);
    root.render(React.createElement(selah.Editor, { 
        path: ctx.dir + "/my-note.selah", 
        vaultPath: ctx.vaultPath 
    }));
}</code></pre>
<h3>Picking Notes from the Vault (<code>selah.pickNote()</code>)</h3>
<p>Opens the native file picker so the user can select a note from anywhere in their vault. You can then pass this path to <code>selah.Editor</code> to link a custom view to a real journal entry.</p>
<pre><code class="language-javascript">const notePath = await selah.pickNote();
if (notePath) {
    // User picked a note! You can save this path and render it later.
    console.log("Selected:", notePath);
}</code></pre>
<h3>Sandboxed File System (<code>selah.fs</code>)</h3>
<p>Store data safely in <code>&lt;plugin&gt;/data/</code>. Path traversal (<code>..</code>) is blocked.</p>
<pre><code class="language-javascript">// Reading and writing text
await selah.fs.writeText("config.json", JSON.stringify({ theme: "dark" }));
const text = await selah.fs.readText("config.json");

// Reading and writing binary files (images, audio)
const bytes = await selah.fs.readFile("image.png");
await selah.fs.writeFile("audio.mp3", new Uint8Array([...]));
await selah.fs.copyFile("a.png", "b.png");

// Other file operations
const exists = await selah.fs.exists("config.json");
const files = await selah.fs.list(); // Returns an array of filenames
await selah.fs.mkdir("subfolder"); // Creates a folder
await selah.fs.remove("old_file.txt"); // Moves to system trash

// Open a native save dialog
const savePath = await selah.fs.saveDialog({ defaultPath: "export.txt" });</code></pre>
<h3>Persistent Settings (<code>selah.settings</code>)</h3>
<p>Easily save plugin-wide settings without dealing with JSON files directly. Data is stored in <code>&lt;plugin&gt;/data/settings.json</code>.</p>
<pre><code class="language-javascript">selah.settings.set("userPreference", "dark");
const pref = selah.settings.get("userPreference", "light");</code></pre>
<h3>Timers &amp; Cleanup</h3>
<p>Use <code>selah.setInterval</code> and <code>selah.setTimeout</code> instead of the native browser functions. Selah will automatically clean these up when the plugin is disabled, preventing memory leaks.</p>
<pre><code class="language-javascript">selah.setInterval(() => {
    console.log("This stops when the plugin unloads!");
}, 5000);

selah.onUnload(() => {
    console.log("Plugin is unloading...");
});</code></pre>
<h3>Slash Menu Items</h3>
<p>Add custom templates to the <code>/</code> menu inside the editor.</p>
<pre><code class="language-javascript">selah.registerSlashItem({
    title: "My Template",
    icon: "📝",
    aliases: ["tpl"],
    markdown: "## Heading\n\n- [ ] Task",
});</code></pre>
<h3>Configuration UI</h3>
<p>Provide a custom settings UI for your plugin that users access via the "Configure" button in the Plugins menu.</p>
<pre><code class="language-javascript">selah.registerConfiguration((container) => {
    container.innerHTML = "&lt;h3&gt;Plugin Settings&lt;/h3&gt;";
    // Return a cleanup function (optional)
    return () => { container.innerHTML = ""; };
});</code></pre>
<hr>
<h2>🎨 Styling (CSS Variables)</h2>
<p>To make your plugin match the user's selected theme, use Selah's CSS variables instead of hardcoding colors:</p>
<ul>
  <li><code>var(--c-bg)</code> - Main background</li>
  <li><code>var(--c-surface)</code> - Panel background</li>
  <li><code>var(--c-border)</code> - Borders</li>
  <li><code>var(--c-text)</code> - Primary text</li>
  <li><code>var(--c-text-muted)</code> - Dimmer text</li>
  <li><code>var(--c-accent)</code> - Accent color (blue by default)</li>
</ul>
<pre><code class="language-html">&lt;div style="background: var(--c-surface); color: var(--c-text); border: 1px solid var(--c-border);"&gt;
  Hello World
&lt;/div&gt;</code></pre>
<hr>
<h2>⚙️ Advanced Notes</h2>
<h3>Using React</h3>
<p>Selah passes <code>React</code> and <code>ReactDOM</code> into the execution context as the second and third arguments. You do not need to bundle React with your plugin.</p>
<p><strong>Note:</strong> The plugin engine uses <code>new Function()</code>, so <strong>JSX is not supported out of the box</strong>. You must use <code>React.createElement()</code> directly, or compile your plugin using a bundler like Vite or esbuild.</p>
<hr>
<h2>💡 Full "Hello World" Example</h2>
<p>Here is a complete <code>index.js</code> that registers a custom view, a home screen shortcut, and a setting. You can copy this into a new plugin folder to see how it all connects.</p>
<pre><code class="language-javascript">// index.js
selah.registerCategoryType({
    id: "my-tool",
    label: "My Tool",
    icon: "🛠️",
    render(container, ctx) {
        const currentColor = selah.settings.get("color", "var(--c-accent)");
        
        // Use CSS variables so it respects light/dark mode!
        container.innerHTML = `
            &lt;div style="padding: 20px; text-align: center;"&gt;
                &lt;h1 style="color: ${currentColor};"&gt;Welcome to My Tool!&lt;/h1&gt;
                &lt;p style="color: var(--c-text-muted)"&gt;Your data folder is at: ${ctx.dir}&lt;/p&gt;
            &lt;/div&gt;
        `;
    },
    shortcutActions: [
        {
            id: "go-to-tool",
            label: "Open My Tool",
            icon: "🛠️",
            run() {
                alert("Go to the sidebar and click 'My Tool'!");
            }
        }
    ]
});

// Add a custom configuration button to the Plugins menu
selah.registerConfiguration((container) => {
    // Read the current setting (defaults to blue)
    const currentColor = selah.settings.get("color", "#3b82f6");
    
    container.innerHTML = `
        &lt;div style="padding: 10px; color: var(--c-text);"&gt;
            &lt;h3&gt;My Tool Settings&lt;/h3&gt;
            &lt;label&gt;Theme Color: &lt;/label&gt;
            &lt;input type="color" id="colorPicker" value="${currentColor}"&gt;
        &lt;/div&gt;
    `;
    
    const picker = container.querySelector("#colorPicker");
    picker.addEventListener("input", (e) => {
        selah.settings.set("color", e.target.value);
    });
});
</code></pre>