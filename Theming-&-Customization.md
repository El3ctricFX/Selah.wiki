<h1>Theming & Customization</h1>
<p>Selah is designed to look exactly the way you want it to. You can change the colors, add cover images, and personalize your notes.</p>

<h2>App Themes (Light & Dark)</h2>
<p>By default, Selah supports a crisp Light mode and a beautiful Dark mode. You can switch between them in <strong>Settings &gt; Appearance</strong>.</p>
<p>If you want something unique, you can create a <strong>Custom Theme</strong> where you pick your own background colors, text colors, and accent colors.</p>

<h2>Note Covers & Icons</h2>
<p>Make your notes stand out! At the top of any note (including Daily Journals), you can:</p>
<ul>
  <li><strong>Add an Icon:</strong> Click "Add icon" to open the emoji picker and choose an icon that represents the note (e.g., 🌸 for a journal, 📚 for a study note).</li>
  <li><strong>Add a Cover:</strong> Click "Add cover" to upload an image or paste a link. You can adjust the image position and add a gradient overlay so your text stays readable.</li>
</ul>

<h2>Adjusting the Editor Width</h2>
<p>If you are writing on a wide monitor, long lines of text can be hard to read. In <strong>Settings &gt; Appearance</strong>, you can change the document width to keep your notes centered and readable.</p>

<hr>

<h2>🎨 Creating a Custom Theme (Advanced)</h2>
<p>If you know a little bit of CSS, you can create your own custom theme entirely from scratch. Selah relies on standard CSS variables (Custom Properties) to style the entire app.</p>

<p>To create a custom theme, you just need to override these specific variables. Here is the complete list of the most important CSS variables you can change:</p>

<pre><code class="language-css">/* The main app background and surface colors */
--c-bg: #1e1e2e;          /* The deepest background color (e.g., sidebar) */
--c-surface: #282a36;     /* The main background for cards, modals, and the editor */
--c-surface-alt: #2d2f3d; /* Slightly lighter surface (hover states) */

/* Text Colors */
--c-text: #f8f8f2;        /* The primary text color */
--c-text-muted: #a6accd;  /* Dimmer text (descriptions, placeholders) */
--c-text-dim: #6272a4;    /* Very dim text (icons, inactive states) */

/* Borders and Accents */
--c-border: #44475a;      /* The main border color */
--c-border-light: #6272a4;/* Lighter border for subtle separations */
--c-accent: #bd93f9;      /* The primary accent color (buttons, active tabs) */
--c-accent-hover: #ff79c6;/* Accent color when hovering over a button */</code></pre>

<h3>How to apply your theme</h3>
<p>Selah has a custom theme editor built-in. When you go to <strong>Settings &gt; Appearance</strong> and select "Custom", you can paste a color hex code (like <code>#1e1e2e</code>) into the color pickers provided for each part of the app (Background, Surface, Text, Accent, etc.).</p>

<h3>Example: A "Dracula" Theme</h3>
<p>Here is an example of what you would input to make Selah look like the popular "Dracula" color palette:</p>
<ul>
  <li><strong>Main Background:</strong> <code>#282a36</code></li>
  <li><strong>Sidebar Background:</strong> <code>#21222c</code></li>
  <li><strong>Text Color:</strong> <code>#f8f8f2</code></li>
  <li><strong>Accent Color:</strong> <code>#bd93f9</code> (Purple)</li>
</ul>

<h3>Styling Plugins</h3>
<p>If you are building a custom plugin, you should always use these variables instead of hardcoding colors (like <code>#000000</code>). This ensures that your plugin automatically matches the user's Light, Dark, or Custom theme!</p>

<pre><code class="language-html">&lt;div style="background: var(--c-surface); color: var(--c-text); border: 1px solid var(--c-border);"&gt;
  This box will automatically match the user's theme!
&lt;/div&gt;</code></pre>