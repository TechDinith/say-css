# Say CSS

**Utility-first CSS with a real component kit, 20+ OKLCH color scales, and dark mode built in - in a single dependency.**

[![npm version](https://img.shields.io/npm/v/@say-css/core.svg)](https://www.npmjs.com/package/@say-css/core)
[![license](https://img.shields.io/npm/l/@say-css/core.svg)](./LICENSE)
[![npm downloads](https://img.shields.io/npm/dm/@say-css/core.svg)](https://www.npmjs.com/package/@say-css/core)

Say CSS gives you Tailwind-style utilities **and** polished, themeable components from the same stylesheet, without a config file, a compiler, or a `tailwind.config.js`. Drop it in, write classes, ship.

```html
<button class="btn btn-primary">Get started</button>

<div class="card">
  <div class="card-header">Team plan</div>
  <div class="card-body">
    <p class="text-neutral-600 dark:text-neutral-400">Everything you need to ship.</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-ghost btn-sm">Cancel</button>
    <button class="btn btn-primary btn-sm">Upgrade</button>
  </div>
</div>
```

---

## Contents

- [What you get](#what-you-get)
- [Install](#install)
- [Quick start](#quick-start)
- [The mental model](#the-mental-model)
- [Utilities](#utilities)
- [Components](#components)
- [Theming](#theming)
- [Dark mode](#dark-mode)
- [Responsive and state variants](#responsive-and-state-variants)
- [Arbitrary values (JIT)](#arbitrary-values-jit)
- [Container queries](#container-queries)
- [Modern platform features](#modern-platform-features)
- [Accessibility](#accessibility)
- [TypeScript and editor support](#typescript-and-editor-support)
- [Package contents and size](#package-contents-and-size)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## What you get

- **Utility-first, no config.** The same `p-4`, `flex`, `grid-cols-3`, `text-xl`, `bg-primary-500`, `rounded-2xl` vocabulary you already know.
- **A component kit that matches.** `.btn`, `.card`, `.input`, `.badge`, `.alert`, `.avatar`, `.table`, `.modal`, `.tabs`, `.navbar`, `.toast`, `.accordion` and more - styled, themeable, and accessible.
- **20+ OKLCH color scales.** 11 shades each (50-950), with `primary` wired to semantic tokens.
- **Dark mode that actually works.** System preference by default, `.dark` / `.light` / `data-theme` overrides, and stable semantic tokens.
- **Responsive and state variants.** `sm:` `md:` `lg:` `xl:` `2xl:`, plus `hover:` `focus:` `active:` `disabled:` `dark:`.
- **Arbitrary values.** `p-[13px]`, `bg-[#fef3c7]`, `w-[320px]` - generated automatically by the Vite plugin.
- **Modern CSS, not polyfills.** Cascade layers, container queries, `color-mix()`, `:has()`, popover, `@starting-style`, view transitions, scroll-driven animation, and logical properties.
- **Zero runtime JavaScript.** Interactions use native HTML and CSS. Your bundle stays JavaScript-light.
- **TypeScript-friendly.** Ships a `SayClass` union type for autocomplete.
- **Tiny when you want it to be.** The component-only setup is about **10 kB gzipped**; the full utility bundle is about **130 kB gzipped**.

---

## Install

### Vite (recommended)

```bash
npm install @say-css/core
```

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import sayCss from "@say-css/core/vite";

export default defineConfig({
  plugins: [react(), sayCss()],
});
```

That is the whole setup. The plugin:

1. injects `@say-css/core` into your entry file, so the stylesheet loads automatically;
2. scans your source files and generates CSS for arbitrary values while you type;
3. refreshes the page when it finds new classes.

No `import` statement in your components is required.

### React, Next.js, Vue, Svelte, Astro, plain bundlers

Import the stylesheet once, in your root layout or entry file:

```js
// Next.js: app/layout.tsx
import "@say-css/core";

// Vite + Vue: src/main.ts
import "@say-css/core";

// SvelteKit: src/routes/+layout.svelte
import "@say-css/core";
```

Then optionally add the Vite plugin for arbitrary values.

### Plain HTML, no build step

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@say-css/core@0.1.0/dist/say.min.css" />
```

Or copy the file out of `node_modules` and serve it yourself:

```bash
cp node_modules/@say-css/core/dist/say.min.css ./say.min.css
```

```html
<link rel="stylesheet" href="./say.min.css" />
```

> The CDN URL is pinned to `0.1.0` on purpose. Use `@latest` only when you want automatic upgrades.

---

## Quick start

A complete, responsive page with no build step and no JavaScript:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="color-scheme" content="light dark" />
  <title>Say CSS demo</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@say-css/core@0.1.0/dist/say.min.css" />
</head>
<body class="bg-white text-neutral-900 dark:bg-neutral-950 dark:text-neutral-100 antialiased">
  <nav class="navbar">
    <a class="navbar-brand" href="/">Acme</a>
    <div class="navbar-links">
      <a class="navbar-link active" href="#">Product</a>
      <a class="navbar-link" href="#">Pricing</a>
      <button class="btn btn-primary btn-sm">Sign up</button>
    </div>
  </nav>

  <main class="container section">
    <div class="max-w-2xl">
      <span class="badge badge-primary">New</span>
      <h1 class="text-5xl font-bold tracking-tight mt-4 mb-4">
        Ship a modern UI in an afternoon
      </h1>
      <p class="text-lg text-neutral-600 dark:text-neutral-400 leading-relaxed mb-8">
        Utilities when you want control. Components when you want speed.
      </p>
      <div class="cluster">
        <button class="btn btn-primary btn-lg">Start building</button>
        <button class="btn btn-outline btn-lg">Read the docs</button>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-12">
      <div class="card card-body">
        <h2 class="font-semibold mb-1">Fast by default</h2>
        <p class="text-sm text-neutral-600 dark:text-neutral-400">No runtime, no config, no build step required.</p>
      </div>
      <div class="card card-body">
        <h2 class="font-semibold mb-1">Dark-first tokens</h2>
        <p class="text-sm text-neutral-600 dark:text-neutral-400">Contrast-safe colors in both themes.</p>
      </div>
      <div class="card card-body">
        <h2 class="font-semibold mb-1">Native interactions</h2>
        <p class="text-sm text-neutral-600 dark:text-neutral-400">Popover, details, and container queries.</p>
      </div>
    </div>
  </main>
</body>
</html>
```

---

## The mental model

Say CSS is built on cascade layers. The order is deliberate:

```css
@layer say.reset, say.tokens, say.base, say.components, say.utilities, say.variants, say.compat;
```

| Layer | Contains | You override with |
| --- | --- | --- |
| `say.reset` | Minimal reset | Your own CSS |
| `say.tokens` | OKLCH palette, semantic variables, type and space scales | CSS variables |
| `say.base` | `body` defaults, typography, focus, scrollbars | CSS variables or your own CSS |
| `say.components` | `.btn`, `.card`, `.input`, `.table`, ... | Utilities, component modifiers, or tokens |
| `say.utilities` | `p-*`, `flex`, `grid-cols-*`, `text-*`, ... | Higher layers or inline styles |
| `say.compat` | Fallbacks for older browsers | - |

Because utilities come after components, this works as you expect:

```html
<!-- padding and color utilities win over the component defaults -->
<div class="card bg-white p-8 dark:bg-neutral-900">...</div>
```

### Tokens are the source of truth

Every color, space, radius, shadow, and type size is a CSS variable:

```css
:root {
  --say-color-primary-500: oklch(0.62 0.18 30);
  --say-space-4: 1.25rem;
  --say-radius-xl: 1rem;
}
```

Override them globally, per section, or inline:

```html
<section style="--say-color-primary-500: oklch(0.7 0.18 150)">
  <button class="btn btn-primary">This button is green</button>
</section>
```

---

## Utilities

Say CSS covers the classes you reach for every day. A quick map:

| Area | Examples |
| --- | --- |
| Layout | `block` `flex` `grid` `hidden` `sticky` `fixed` `absolute` `z-50` |
| Flex / grid | `flex-row` `items-center` `justify-between` `gap-4` `grid-cols-12` `col-span-2` |
| Spacing | `p-4` `px-6` `py-2` `m-0` `mx-auto` `mt-8` `-mt-2` `space-y-4` |
| Sizing | `w-full` `w-1/2` `max-w-xl` `min-h-screen` `h-64` `aspect-video` |
| Typography | `text-sm` `text-5xl` `font-semibold` `leading-relaxed` `tracking-tight` `text-center` `truncate` |
| Color | `text-neutral-900` `bg-primary-500` `border-neutral-200` `ring-primary-300` |
| Surfaces | `rounded-xl` `shadow-lg` `border` `border-2` `divide-y` `overflow-hidden` |
| Effects | `opacity-75` `blur-sm` `backdrop-blur-lg` `transition-colors` `duration-200` `animate-spin` |
| States | `hover:bg-primary-600` `focus:ring-2` `active:scale-95` `disabled:opacity-50` `dark:text-white` |

Color classes follow a simple pattern:

```html
<div class="bg-blue-500 text-white hover:bg-blue-600 dark:bg-blue-400 dark:text-blue-950">
  Blue in light mode, lighter blue in dark mode
</div>
```

Available scales: `slate` `gray` `zinc` `neutral` `stone` `red` `orange` `amber` `yellow` `lime` `green` `emerald` `teal` `cyan` `sky` `blue` `indigo` `violet` `purple` `fuchsia` `pink` `rose`, plus the semantic `primary` alias. Every scale has `50` through `950`.

---

## Components

All components are plain classes. Most need no JavaScript.

### Buttons

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-outline">Outline</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-danger">Delete</button>
<button class="btn btn-success">Approve</button>

<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary btn-lg">Large</button>
<button class="btn btn-primary btn-xl">Hero</button>
<button class="btn btn-secondary btn-icon" aria-label="Settings">*</button>
<button class="btn btn-primary btn-block">Full width</button>
```

Disabled states work with the native attribute:

```html
<button class="btn btn-primary" disabled>Disabled</button>
```

### Cards

```html
<div class="card card-interactive">
  <div class="card-header">Billing</div>
  <div class="card-body">
    <p class="text-sm text-neutral-600 dark:text-neutral-400">Your next invoice is on the 1st.</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-ghost btn-sm">Cancel</button>
    <button class="btn btn-primary btn-sm">Update card</button>
  </div>
</div>
```

Variants: `.card-elevated` (stronger shadow), `.card-glass` (translucent surface), `.card-interactive` (hover lift).

### Form controls

```html
<label class="label" for="email">Email</label>
<input class="input" id="email" type="email" placeholder="you@example.com" />
<p class="hint">We only use this for receipts.</p>

<label class="label" for="plan">Plan</label>
<select class="select" id="plan">
  <option>Starter</option>
  <option>Pro</option>
</select>

<textarea class="textarea" placeholder="Anything else?"></textarea>

<label class="cluster">
  <input class="checkbox" type="checkbox" checked />
  <span class="text-sm">Send me product updates</span>
</label>

<button class="switch" role="switch" aria-checked="true" aria-label="Notifications"></button>
```

Error state:

```html
<input class="input input-error" aria-invalid="true" />
<p class="error-text">Enter a valid email address.</p>
```

### Badges and alerts

```html
<span class="badge badge-primary">New</span>
<span class="badge badge-success">Active</span>
<span class="badge badge-warning">Pending</span>
<span class="badge badge-danger">Failed</span>
<span class="badge badge-info">Info</span>
<span class="badge badge-outline">Outline</span>

<div class="alert alert-success">
  <strong class="alert-title">Saved.</strong> Your changes are live.
</div>
<div class="alert alert-warning">Storage is almost full.</div>
<div class="alert alert-danger">Something went wrong.</div>
<div class="alert alert-info">A new version is available.</div>
```

### Avatars, spinners, skeletons

```html
<span class="avatar avatar-md">KC</span>
<span class="avatar avatar-lg">AL</span>

<span class="spinner"></span>
<span class="spinner spinner-sm"></span>

<div class="skeleton" style="height: 1rem; width: 60%;"></div>
```

### Tables

```html
<table class="table table-striped">
  <thead>
    <tr><th>Name</th><th>Status</th><th>Role</th></tr>
  </thead>
  <tbody>
    <tr><td>Alice</td><td><span class="badge badge-success">Active</span></td><td>Admin</td></tr>
    <tr><td>Bob</td><td><span class="badge badge-warning">Pending</span></td><td>Editor</td></tr>
  </tbody>
</table>
```

Add `.table-compact` for denser rows.

### Navbar

```html
<nav class="navbar">
  <a class="navbar-brand" href="/">Acme</a>
  <div class="navbar-links">
    <a class="navbar-link active" href="#">Home</a>
    <a class="navbar-link" href="#">Docs</a>
    <button class="btn btn-primary btn-sm">Sign in</button>
  </div>
</nav>
```

### Modal

```html
<div class="modal-backdrop">
  <div class="modal">
    <div class="modal-header">
      <h2 class="modal-title">Delete project?</h2>
    </div>
    <p class="text-sm text-neutral-600 dark:text-neutral-400">
      This cannot be undone.
    </p>
    <div class="modal-footer">
      <button class="btn btn-ghost">Cancel</button>
      <button class="btn btn-danger">Delete</button>
    </div>
  </div>
</div>
```

For a native, JavaScript-free dialog, use the Popover API. Say CSS styles `[popover]` and animates it with `@starting-style`:

```html
<button class="btn btn-secondary" popovertarget="menu">Open menu</button>
<div id="menu" popover>Anything can go here.</div>
```

### Tabs

```html
<div class="tabs">
  <button class="tab active">Overview</button>
  <button class="tab">Activity</button>
  <button class="tab">Settings</button>
</div>
```

Tabs are visual only. Pair them with your framework's state, or use a small script to toggle `.active`.

### Accordion (native, no JavaScript)

```html
<div class="accordion">
  <details class="accordion-item" open>
    <summary class="accordion-trigger">What is Say CSS?</summary>
    <div class="accordion-content">A utility-first CSS library with components.</div>
  </details>
  <details class="accordion-item">
    <summary class="accordion-trigger">Does it need JavaScript?</summary>
    <div class="accordion-content">No. Native HTML and CSS handle it.</div>
  </details>
</div>
```

### Toast and tooltip

```html
<div class="toast">
  <span class="badge badge-success">Saved</span>
  <span class="text-sm">Your changes were saved.</span>
</div>

<button class="tooltip" data-tooltip="Copy to clipboard">
  Copy
</button>
```

### Typography and layout helpers

```html
<article class="prose">
  <h1>Article title</h1>
  <p>Readable defaults for long-form content.</p>
</article>

<hr class="divider" />

<div class="stack">...</div>        <!-- vertical flex, 1rem gap -->
<div class="cluster">...</div>      <!-- wrapping horizontal flex -->
<div class="center">...</div>       <!-- grid place-items center -->
<div class="bento">...</div>        <!-- auto-fit card grid -->
```

### Effects

```html
<div class="glass p-6 rounded-2xl">Frosted surface</div>
<h1 class="text-gradient">Gradient headline</h1>
<div class="gradient-border p-6 rounded-2xl">Animated border</div>
<div class="spotlight tilt card card-body">Pointer-reactive card</div>
<div class="reveal">Fades in as it scrolls into view</div>
```

Animation helpers: `.animate-fade-in` `.animate-slide-up` `.animate-scale-in` `.animate-spin` `.animate-pulse` `.animate-bounce`.

---

## Theming

### Semantic tokens

Use these instead of hard-coded colors so light and dark mode stay consistent:

| Token | Light | Dark |
| --- | --- | --- |
| `--say-color-bg` | `neutral-50` | `neutral-950` |
| `--say-color-bg-subtle` | `neutral-100` | `neutral-900` |
| `--say-color-bg-muted` | `neutral-200` | `neutral-800` |
| `--say-color-text` | `neutral-900` | `neutral-100` |
| `--say-color-text-muted` | `neutral-500` | `neutral-400` |
| `--say-color-border` | `neutral-200` | `neutral-800` |
| `--say-color-border-strong` | `neutral-300` | `neutral-700` |
| `--say-color-ring` | `primary-500` | `primary-500` |
| `--say-color-accent` | `primary-500` | `primary-500` |

They power the components automatically, so a button, card, and input all change together.

### Accent presets

Switch the whole `primary` scale with one attribute on `<html>` (or any ancestor):

```html
<html data-theme-preset="ocean">
```

Included presets: `ocean` (cyan-blue), `sunset` (orange), `forest` (green), and `mono` (neutral). Build your own with a few variables:

```css
/* Recommended: override the full 50-950 scale so tints and dark mode stay coherent */
[data-theme-preset="grape"] {
  --say-color-primary-50: oklch(0.985 0.0300 300);
  --say-color-primary-100: oklch(0.965 0.0500 300);
  --say-color-primary-200: oklch(0.92 0.0800 300);
  --say-color-primary-300: oklch(0.86 0.1200 300);
  --say-color-primary-400: oklch(0.7 0.1700 300);
  --say-color-primary-500: oklch(0.55 0.2000 300);
  --say-color-primary-600: oklch(0.45 0.1900 300);
  --say-color-primary-700: oklch(0.37 0.1700 300);
  --say-color-primary-800: oklch(0.28 0.1400 300);
  --say-color-primary-900: oklch(0.2 0.1000 300);
  --say-color-primary-950: oklch(0.13 0.0700 300);
  --say-color-ring: var(--say-color-primary-500);
  --say-color-accent: var(--say-color-primary-500);
}
```

If you only set `--say-color-primary-500`, the rest of the scale keeps its default and dark-mode badges can look inconsistent. Remap all 11 shades for production themes.

### Density

```html
<body data-density="compact">   <!-- tighter buttons and cards -->
<body data-density="spacious">  <!-- roomier layouts -->
```

---

## Dark mode

Dark mode follows `prefers-color-scheme` by default. Force a theme by putting `.dark` or `.light` on `<html>` (or use `data-theme="dark"`). A manual choice wins over the system preference.

### No-flash theme script

Put this in `<head>` before your stylesheet so the page never flashes the wrong theme:

```html
<script>
  (function () {
    var saved = localStorage.getItem("theme");
    var dark = saved ? saved === "dark" : window.matchMedia("(prefers-color-scheme: dark)").matches;
    document.documentElement.classList.add(dark ? "dark" : "light");
  })();
</script>
```

### Toggle button

```html
<button class="btn btn-secondary btn-sm" id="theme">
  <span class="dark:hidden">Dark</span>
  <span class="hidden dark:inline">Light</span>
</button>

<script>
  document.getElementById("theme").addEventListener("click", function () {
    var root = document.documentElement;
    var dark = root.classList.toggle("dark");
    root.classList.toggle("light", !dark);
    localStorage.setItem("theme", dark ? "dark" : "light");
  });
</script>
```

> The `dark:` variant works from either `.dark` on an ancestor or `[data-theme="dark"]`.

---

## Responsive and state variants

Breakpoints are mobile-first:

| Prefix | Min width |
| --- | --- |
| `sm:` | 640px |
| `md:` | 768px |
| `lg:` | 1024px |
| `xl:` | 1280px |
| `2xl:` | 1536px |

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  ...
</div>

<a class="text-neutral-600 hover:text-primary-600 focus:text-primary-700 dark:text-neutral-400 dark:hover:text-white">
  Link
</a>
```

Variants compose left to right, the same way you would read them:

```html
<p class="hidden md:block dark:text-neutral-300">Visible from 768px up.</p>
```

---

## Arbitrary values (JIT)

Need a one-off value? Use square brackets. With the Vite plugin installed, Say CSS scans your files and generates the class automatically.

```html
<div class="p-[13px] w-[320px] bg-[#fef3c7] rounded-[10px] text-[14px]">
  Custom spacing and color
</div>

<div class="hover:bg-[#111827] md:grid-cols-[1fr_2fr] dark:text-[#e5e7eb]">
  Variants work too
</div>
```

Supported prefixes:

`p` `px` `py` `pt` `pr` `pb` `pl` `m` `mx` `my` `mt` `mr` `mb` `ml` `gap` `gap-x` `gap-y` `w` `h` `min-w` `max-w` `min-h` `max-h` `top` `right` `bottom` `left` `basis` `z` `rounded` `opacity` `leading` `tracking` `aspect` `blur` `backdrop-blur` `cursor` `duration` `delay` `order` `grow` `shrink` `text` `bg` `border`.

The generator lives in `scripts/jit.mjs`; the Vite plugin calls it for you. To generate manually:

```bash
node node_modules/@say-css/core/scripts/jit.mjs ./src
```

> Arbitrary values are not part of the prebuilt `dist/` file. They are generated per project, which is why they are cheap.

---

## Container queries

Import the optional container variants bundle:

```js
import "@say-css/core/container-variants.css";
```

Then mark a container and style its children by the container's width, not the viewport:

```html
<div class="container" style="container-type: inline-size">
  <div class="@md:flex @md:items-center @md:gap-6 @lg:grid @lg:grid-cols-2">
    <div>Left</div>
    <div>Right</div>
  </div>
</div>
```

The `.container` class already sets `container-type: inline-size`, so the inline style above is optional. Container prefixes are `@sm:` `@md:` `@lg:` `@xl:` `@2xl:` and are independent of viewport breakpoints.

> This bundle is large because it contains every utility for every container breakpoint. Import it only when you need it.

---

## Modern platform features

Say CSS uses the platform instead of shipping JavaScript:

- **Cascade layers** keep component and utility styles predictable.
- **OKLCH colors** give perceptually even scales and better contrast.
- **`color-mix()`** builds translucent surfaces and shadows from tokens.
- **Popover API** with `@starting-style` for animated menus and dialogs.
- **Anchor positioning** for tooltips that follow their trigger (`.anchor` / `.anchored`).
- **View transitions** for smooth page changes (`::view-transition-new(root)`).
- **Scroll-driven animations** for reveal effects (`.reveal`).
- **Container queries** for component-level responsiveness.
- **Logical properties** (`margin-inline`, `padding-block`) for RTL layouts.
- **Forced-colors, reduced-motion, reduced-transparency, and print** styles are included.

---

## Accessibility

- Visible `:focus-visible` outlines on every interactive component.
- Semantic tokens keep text and surfaces at readable contrast in both themes.
- Disabled states use `aria-disabled` and the native `disabled` attribute.
- Errors use `aria-invalid` as well as `.input-error`.
- Motion respects `prefers-reduced-motion`.
- High-contrast users get forced-colors overrides.
- Tooltips and popovers are CSS-only; pair them with `aria-describedby` when the content is essential.

Accessibility is a shared responsibility: use the right HTML element, label your inputs, and test with a screen reader.

---

## TypeScript and editor support

Say CSS ships a union type of every class name:

```ts
import type { SayClass } from "@say-css/core";

const className: SayClass = "btn btn-primary";
```

The package includes `types/index.d.ts` and a `SayProps` interface for React-style components. A VS Code extension scaffold lives in `extensions/vscode/` in the repository.

For editor completions in plain HTML, install the VS Code extension or point your editor at `types/classes.json` (generated in the repository).

---

## Package contents and size

| File | Size (gzip) | Use it for |
| --- | --- | --- |
| `dist/say.min.css` | ~130 kB | Everything: utilities + components. Drop-in. |
| `dist/say.css` | ~141 kB | Same, readable for debugging. |
| `components.css` + tokens + colors + base | ~10 kB | Lean apps that only need components. |
| `utilities.css` + tokens + colors + base | ~132 kB | Utility-only builds. |
| `container-variants.css` | ~86 kB | Only when you use container-query classes. |
| `jit.css` | tiny | Generated arbitrary values for this project. |

### Custom bundle

If you do not want the full prebuilt file, compose exactly what you need. These are real CSS `@import`s, handled by Vite, webpack, or PostCSS:

```css
/* app.css */
@import "@say-css/core/reset.css";
@import "@say-css/core/colors.css";
@import "@say-css/core/tokens.css";
@import "@say-css/core/base.css";

/* pick one or both */
@import "@say-css/core/components.css";
@import "@say-css/core/utilities.css";
```

Keep the imports in this order. It mirrors the cascade layers in the full bundle.

### What is inside the package

```text
dist/          Prebuilt bundles (say.css, say.min.css)
src/           Source CSS (reset, colors, tokens, base, utilities, components, jit, container variants)
scripts/       Build, color generation, JIT scanner
plugins/       Vite plugin
types/         TypeScript class unions
```

---

## Troubleshooting

**Some utility classes are missing.**
The prebuilt bundle contains the full utility set, but arbitrary values like `p-[13px]` are generated per project. Add the Vite plugin, or run `scripts/jit.mjs` manually.

**`dark:` classes do nothing.**
Put `.dark` on `<html>` (or any ancestor), or use `data-theme="dark"`. A `.light` class on the root opts out of the system dark preference.

**My utilities are not overriding a component.**
Utilities live after components in the layer order, so they should win. If a component uses a shorthand (`background`, `padding`), use the matching utility (`bg-*`, `p-*`) or override the token instead.

**The CSS file is ~2.1 MB.**
That is the readable full bundle. Use `dist/say.min.css` in production, or build a lean bundle with only the layers you need. Bundlers minify and gzip it further.

**I use Next.js / Vue / Svelte / Astro.**
Import `@say-css/core` once in the root layout. The Vite plugin is optional and only needed for arbitrary values.

**My build fails on `@import "@say-css/core"`.**
Import the CSS by its package path in JavaScript (`import "@say-css/core"`), or use `@say-css/core/say.min.css` from CSS. Some bundlers require the explicit subpath for CSS.

**I want to remove the compatibility layer.**
Edit `src/index.css` and drop `@import "./compat.css" layer(say.compat);`. Or build a custom bundle without it.

---

## License

MIT. See [LICENSE](./LICENSE).

Built for people who want to ship a beautiful interface without drowning in configuration.
