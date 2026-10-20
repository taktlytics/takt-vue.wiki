<div align="center">

# @vskstudio/takt-vue

**Idiomatic Vue 3 wrapper for [Takt](https://github.com/taktlytics/takt-core) privacy-friendly analytics.**

[![npm version](https://img.shields.io/npm/v/@vskstudio/takt-vue?color=42b883&logo=npm)](https://www.npmjs.com/package/@vskstudio/takt-vue)
[![vue 3](https://img.shields.io/badge/vue-3-42b883?logo=vuedotjs&logoColor=fff)](https://vuejs.org)
[![license](https://img.shields.io/npm/l/@vskstudio/takt-vue?color=42b883)](./LICENSE)

</div>

---

A thin, SSR-safe Vue 3 layer over [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core). It never changes the wire payload or the privacy guarantees — it just makes Takt feel native in a Vue app.

- **`<Takt>` component** — drop it once near the root; it boots analytics after mount and provides the instance to the tree.
- **`useTakt()` composable** — grab the live instance anywhere; returns a never-throwing no-op before mount or during SSR.
- **`v-takt-event` directive** — declarative click tracking, reactive to its binding.
- **`TaktPlugin`** — one-line global install (`app.use`), registers the directive and (optionally) bootstraps a single instance.
- **`<takt-analytics>` custom element** — framework-agnostic, self-contained embed for non-Vue pages.

## Install

```bash
pnpm add @vskstudio/takt-vue @vskstudio/takt-core
```

`vue` (`^3.3`) and `@vskstudio/takt-core` are peer dependencies. Since 0.8.0 (route redaction), the core peer is `>=0.10.0`; earlier releases accept `>=0.9.0`. Since 0.10.0, the core peer is `>=0.12.1`.

## Quick start — component + composable

Mount `<Takt>` once (e.g. in `App.vue`). It fires an initial pageview, wires SPA navigation, and provides the instance to every descendant:

```vue
<script setup lang="ts">
import { Takt } from '@vskstudio/takt-vue'
</script>

<template>
  <Takt domain="example.com" :outbound="true" :files="['pdf', 'zip']">
    <RouterView />
  </Takt>
</template>
```

Then track custom events from any descendant component:

```vue
<script setup lang="ts">
import { useTakt } from '@vskstudio/takt-vue'

const takt = useTakt()

function onSignup() {
  takt.track('Signup', {
    props: { plan: 'pro' },
    revenue: { amount: '29.00', currency: 'EUR' },
  })
}
</script>

<template>
  <button @click="onSignup">Subscribe</button>
</template>
```

`useTakt()` resolves the instance provided by `<Takt>`. Called before mount (or on the server) it returns a safe no-op that never throws, so it is always safe to call.

On that no-op, `optOut()`, `optIn()` and `isOptedOut()` are real: they delegate to the core module functions, which read and write the `takt_ignore` localStorage flag directly. A cookie banner can record the visitor's choice before `<Takt>` has mounted, and the instance created later honours it.

### Component props

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `domain` | `string` | `location.hostname` | Site identifier sent with every event |
| `endpoint` | `string` | `/api/event` | Ingestion endpoint |
| `spa` | `boolean` | `true` | Track SPA navigations (history + popstate) |
| `outbound` | `boolean` | `false` | Auto-track outbound link clicks |
| `files` | `boolean \| string[]` | `false` | Auto-track file downloads (optionally an extension allowlist) |
| `respectDnt` | `boolean` | `true` | Suppress events when Do Not Track is on |
| `excludeLocalhost` | `boolean` | `true` | Suppress events on localhost / private IPs |
| `exclude` | `string[]` | — | Path prefixes never tracked, e.g. `['/app', '/account']` (segment-bounded, checked at send time) |
| `debug` | `boolean` | `false` | Log each payload to the console (`console.debug`) before sending it |
| `scrubUrl` | `(url: string) => string` | — | Transform each URL before it is sent: the page URL and the `props.url` of outbound clicks and file downloads. Function prop only |
| `redactRoutes` | `string[]` | none | Sensitive route patterns: a matching path is sent as the pattern, e.g. `['/verify/:token']` turns `/verify/abc` into `/verify/:token` (see [Route redaction](#route-redaction)) |
| `routeTemplates` | `boolean` | `false` | Send every page as its route template instead of its real path |
| `routeTemplate` | `() => string \| null \| undefined` | none | Resolver of the current route template, read only when `routeTemplates` is on |
| `router` | `RouterLike` | none | A Vue Router instance; when `routeTemplates` is on and no `routeTemplate` is given, `vueRouterTemplate(router)` is used |
| `redactUndecodablePaths` | `boolean` | `true` | Send an undecodable path as `/[redacted]`. `false` decodes it leniently. Since 0.10.0. |

All props except `router` are forwarded to the core; `router` only feeds `routeTemplate`.

## Consent

`optOut`, `optIn` and `isOptedOut` are exported from the package root (and from `./directives`). They need no instance:

```ts
import { optOut, optIn, isOptedOut } from '@vskstudio/takt-vue'

optOut()
isOptedOut()
optIn()
```

`isOptedOut()` reads localStorage, so call it in the browser (`onMounted` or an event handler) when the component is server-rendered.

## Route redaction

Since 0.8.0 (with `@vskstudio/takt-core` 0.10.0). Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. List the sensitive routes with `redactRoutes` and a matching path is sent as its pattern, while every other page keeps its real path:

```ts
createApp(App)
  .use(TaktPlugin, { domain: 'example.com', redactRoutes: ['/verify/:token', '/reset/:code'] })
  .mount('#app')
```

Patterns accept the Vue Router syntax (`:param`, `:param?`, `*`, `**`) as well as the bracket syntax (`[param]`, `[[optional]]`, `[...rest]`). The rule also covers same-origin referrers, outbound and download links, and 404 paths.

For a fully private app, `routeTemplates: true` sends every page as its route template (`/users/42` becomes `/users/:id`). Pass your router and the plugin reads the matched route for you:

```ts
import { createApp } from 'vue'
import { TaktPlugin } from '@vskstudio/takt-vue'
import { router } from './router'
import App from './App.vue'

createApp(App)
  .use(router)
  .use(TaktPlugin, { domain: 'example.com', routeTemplates: true, router })
  .mount('#app')
```

The same works on the component, `<Takt domain="example.com" route-templates :router="router">`. Under the hood it uses `vueRouterTemplate(router)`, exported from the package root, which returns the `path` of the deepest matched record (Vue Router already stores it as the full normalized path, e.g. `/users/:id`). Pass your own `routeTemplate` resolver to override it. The helper is typed structurally, so the package does not depend on `vue-router`.

On a public site this mode merges every article into one row, so prefer `redactRoutes` there. The CDN snippet does not support these options. Details and pattern syntax: [core wiki, Privacy](https://github.com/taktlytics/takt-core/wiki/Privacy#route-redaction).

## Declarative tracking — `v-takt-event`

For simple **click** tracking, skip the handler and bind the directive. It is reactive — changing the bound value updates what gets tracked, and the listener is cleaned up on unmount. At click time it tracks through the active instance (the one provided by `<Takt>` or `TaktPlugin`), falling back to the core default instance if you drive `init()` directly:

```vue
<script setup lang="ts">
import { vTaktEvent } from '@vskstudio/takt-vue'
</script>

<template>
  <button v-takt-event="{ name: 'Signup', props: { plan: 'pro' } }">
    Subscribe
  </button>

  <button v-takt-event="{ name: 'Purchase', revenue: { amount: '29.00', currency: 'EUR' } }">
    Buy
  </button>
</template>
```

The directive and the core functions are also available from the `./directives` subpath if you prefer a functional import:

```ts
import { vTaktEvent, track, pageview, optOut, optIn, isOptedOut } from '@vskstudio/takt-vue/directives'
```

## Plugin install

`app.use(TaktPlugin)` registers `v-takt-event` globally so you can use it without a per-component import. Pass options to also bootstrap a single instance (pageview + autocapture) without a `<Takt>` component:

```ts
import { createApp } from 'vue'
import { TaktPlugin } from '@vskstudio/takt-vue'
import App from './App.vue'

createApp(App)
  .use(TaktPlugin, { domain: 'example.com', outbound: true })
  .mount('#app')
```

Plugin options are the core `Config` (including `debug`, `redactRoutes`, `routeTemplates` and `routeTemplate`) plus `outbound`, `files`, `spa`, `track404` and `router`.

Installing without options registers only the directive — use `<Takt>` for instance lifecycle in that case. Instance bootstrapping is skipped on the server.

Since 0.10.0 (with `@vskstudio/takt-core` 0.12.1), a path that cannot be decoded, such as one with a malformed percent escape, is sent as `/[redacted]` by default, since the raw value may hide a secret. Pass `:redact-undecodable-paths="false"` on `<Takt>` or `redactUndecodablePaths: false` in `TaktPlugin` to decode it leniently instead.

## Custom element (no Vue required)

For non-Vue pages, import the `./element` subpath once. It registers `<takt-analytics>` (a self-contained custom element that bundles its own Vue runtime — no build step or import map needed) as a side effect:

```ts
import '@vskstudio/takt-vue/element'
```

```html
<takt-analytics domain="example.com" outbound></takt-analytics>
```

Boolean-style attributes (`outbound`, `files`) are presence flags — the element's `files` is presence-only (no extension allowlist; use the `<Takt>` component for that). The privacy defaults stay on unless explicitly disabled — `spa`, `respect-dnt`, and `exclude-localhost` only turn off when set to `"false"` (or `"0"`):

```html
<takt-analytics domain="example.com" spa="false" respect-dnt="false"></takt-analytics>
```

The `debug` attribute enables debug logging when present; `debug="false"` forces it back off.

`redact-routes` takes a comma-separated list of route patterns (`redact-routes="/verify/:token,/reset/:code"`). The element has no router, so there is no `routeTemplates` mode on it. `file-extensions` (comma-separated) restricts `files` downloads, and `redact-undecodable-paths="false"` decodes undecodable paths leniently.

`defineTaktElement()` is also exported for explicit, idempotent registration. The bundle is SSR-safe: importing it on the server is a no-op until `customElements` exists.

## Widgets

Thin wrappers over the server-rendered badge SVG and embed iframe. Both take a `domain`; everything else is optional.

```vue
<script setup lang="ts">
import { TaktBadge, TaktEmbed } from '@vskstudio/takt-vue'
</script>

<template>
  <TaktBadge domain="exemple.fr" variant="d" />
  <TaktEmbed domain="exemple.fr" theme="dark" />
</template>
```

`TaktBadge` renders an `<img>`:

| Prop | Type | Default |
| --- | --- | --- |
| `domain` | `string` | — (required) |
| `variant` | `'a' \| 'b' \| 'd'` | core default |
| `glyph` | `'unplug' \| 'dash' \| 'off' \| 'eyeoff'` | core default |
| `lang` | `'fr' \| 'en'` | core default |
| `alt` | `string` | `"takt"` (overridable) |
| `host` | `string` | public host |

`TaktEmbed` renders an `<iframe>`:

| Prop | Type | Default |
| --- | --- | --- |
| `domain` | `string` | — (required) |
| `theme` | `'light' \| 'dark' \| 'auto'` | core default |
| `lang` | `'fr' \| 'en'` | core default |
| `width` | `number \| string` | `404` |
| `height` | `number \| string` | `264` |
| `title` | `string` | `"takt"` |
| `host` | `string` | public host |

The embed iframe is sandboxed (`sandbox="allow-scripts allow-same-origin"`) and its `referrerpolicy` is locked to `strict-origin-when-cross-origin` — it is not configurable. It also loads lazily (`loading="lazy"`).

`host` must be an absolute `http(s)` URL (validated by core, which reduces it to its origin — any path or query is dropped). An empty `host` targets the same origin.

Read public stats with `createStats`:

```ts
import { createStats } from '@vskstudio/takt-vue'

const stats = createStats({ domain: 'exemple.fr' })
const summary = await stats.summary({ period: '7d' })
```

## SSR / Nuxt

Every entry is import-safe on the server — no module-load access to `window`, `document`, or `customElements`. The component defers all browser work to `onMounted`, `useTakt()` returns a no-op during the server pass, and the custom element only registers in the browser.

## Privacy

This wrapper sends nothing the core wouldn't: query strings and hashes are stripped from URLs by default, opt-out and Do Not Track are honored, and localhost / private IPs are excluded. See the [`@vskstudio/takt-core` privacy docs](https://www.npmjs.com/package/@vskstudio/takt-core#privacy) for the full contract and the frozen wire payload.

## License

MIT

---
Source: [github.com/taktlytics/takt-vue](https://github.com/taktlytics/takt-vue) · npm [`@vskstudio/takt-vue`](https://www.npmjs.com/package/@vskstudio/takt-vue) · core wiki: [Takt — Vanilla JS](https://github.com/taktlytics/takt-core/wiki)
