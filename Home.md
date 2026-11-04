# Selah Plugin Documentation

Welcome to the Selah Plugin API documentation. Selah supports community plugins that can extend the app in powerful ways—from adding entirely new views to your sidebar, to injecting custom widgets and shortcuts onto your Home Screen.

## Table of Contents
- [Getting Started](Getting-Started)
- [Category Types](Category-Types)
- [Home Screen Integrations](Home-Screen-Integrations)
- [Utilities & APIs](Utilities-and-APIs)

## ⚠️ Security Warning
Plugins are executable JavaScript code that run inside Selah with full access to the Tauri APIs. **Only install plugins from authors you trust.** While Selah provides a sandboxed file system (`ctx.fs`) for plugins to store data, this is an advisory boundary. Always review the code of a plugin before installing it.