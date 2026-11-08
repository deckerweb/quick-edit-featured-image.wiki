# Changelog

[Deutsch](CHANGELOG-de)

### 1.4.3 · 2026-11-08
- **Fixed:** Update deckerweb Library to 1.3.0 and Updater to 2.4.0, with catalog-independent updates, bounded downloads and stricter package checks.

### 1.4.2 · 2026-10-22
- **Fixed:** Use the bundled updater reliably when other plugins load older updater versions first.

### 1.4.1 · 2026-10-21
- **Improved:** Updated shared plugin catalog and update integration with Library 1.1.0 and Updater 2.2.0.
- **Fixed:** Hardened featured-image preview output.

### 1.4.0 · 2026-10-08
- **New:** Bundled deckerweb Updater 2.1.0 and Plugin Library 0.8.0 for the installed WordPress plugin.
- **Improved:** Open Quick Edit from any editable image preview, with action labels, screen-reader feedback and an unsaved-change reminder.
- **Improved:** Reliable image selection, replacement and removal when switching between Quick Edit rows.
- **Improved:** Accessible image controls, keyboard focus and thumbnail previews; the original table placeholder is preserved.
- **Improved:** English, informal German and formal German interface messages, including shared components.
- **Fixed:** Late media selections after canceling no longer affect another post. Enter on image controls no longer saves the entire post.
- **Fixed:** Update packages must match the offered newer version and include complete components; bulk updates receive the same checks.
- **Misc:** PHP 8.1 or newer is now required. ClassicPress support has ended.

### 1.3.0 · 2025-04-12
- **New:** Alternative standalone admin snippet.
- **Improved:** Custom translation loading and native featured-image labels.
- **Misc:** ClassicPress 2.x compatibility was confirmed for this release.

### 1.2.0 · 2025-04-06
- **New:** Installation and updates through Git Updater.
- **Improved:** Script localization and German language resources.

### 1.1.0 · 2025-03-28
- **New:** Site Health diagnostics, German translations and plugin-row links.
- **Improved:** Class-based implementation.

### 1.0.0 · 2025-03-14
- **New:** Set and remove featured images in Quick Edit, with per-post-type exclusions.
- **New:** Default exclusions for WooCommerce products and internal Meta Box post types.
