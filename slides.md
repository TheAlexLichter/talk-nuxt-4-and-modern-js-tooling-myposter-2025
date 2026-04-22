---
theme: ./theme
title: "From Framework to Toolchain: What is possible with Nuxt 4, Rolldown & Oxc"
website: lichter.io
handle: TheAlexLichter
favicon: https://lichter.io/img/me@2x.jpg
highlighter: shiki
lineNumbers: true
layout: intro
transition: fade
---

# From Framework to Toolchain

## What Nuxt 4, Rolldown and Oxc make possible now!

### Vue Paris Sep 2025

<style>

h2 {
  @apply !mt-16;
}

h3 {
  @apply !mt-32 !text-lg;
}
</style>

---
layout: two-cols
heading: About me
---

<template v-slot:default>
<div class="flex flex-col justify-center items-center h-full">
  <img class="w-75 rounded-full" src="https://lichter.io/img/me@2x.webp" />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>
</template>

<template v-slot:right>
<VClicks class="space-y-2 mt-10 text-xl h-full">

* DevRel at <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" />
* <mdi-account-check class="dark:text-green-100 text-green-700" /> **Web Engineering Consultant**
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</VClicks>
</template>

---
layout: intro
---

# <logos-vue /> Vue.js 3.6.0 Alphas are out!

---

# <logos-vue /> Vue.js 3.6.0 Alphas are out!

<VClicks>

* Vapor Mode (experimental)
* Alien Signals port
* Vue will likely become **the fastest modern JavaScript framework**

</VClicks>

---
layout: intro
---

# <logos-nuxt-icon/> Nuxt <span class="text-[#00DC82]">4</span>

---
layout: intro
---

# <logos-nuxt-icon/> Nuxt <span class="text-[#00DC82]">4</span> is out too!

---

# <span class="text-[#00DC82]">Features</span> in Nuxt <span class="text-[#00DC82]">4</span>

---
layout: intro
---

# NONE<span>*</span>

---

# NONE

<VClicks>


* Amazing features in every minor release
* Major release = Breaking changes
* Still "a few features"

</VClicks>

---
layout: intro
---

# Why did Nuxt 4 take so long?

---

# Why did Nuxt 4 take so long?

<VClicks>

* Aim: One major release per year
* Nuxt 4 should've shipped with Nitro v3 changes
* Also, assess which breaking changes need to be done
* Nitro v3 is still not out.

</VClicks>

---
layout: intro
---

# After one sunny day in the US...

---

# After one sunny day in the US...

<VClicks depth="2">

* Talk to the Nuxt team and propose:
  * Let's ship Nuxt 4 with the current Nitro v2
  * Add all breaking changes we have until now
  * Reward people who migrated via `compatibilityVersion`
  * Ship Nitro v3 later, as experimental flag and/or in another major Nuxt 5
* People agreed!
* Goal: **Easy Migration**

</VClicks>

---
layout: intro
---

# How to ensure an easy migration?

---

# How to ensure an easy migration?

<VClicks>

* Clear migration path
* Extensive migration guide
* Codemods for common changes
* Opt-out for breaking changes to unblock upgrading
* PRs to community modules to ensure compatibility and help the ecosystem

</VClicks>

---
layout: intro
---

# Did it work?

---

# Did it work?

<VClicks>

* You tell me! Anyone here who has tried Nuxt 4 and migrated?
* Feedback so far is very positive
* Applications are migrated over in around 15 minutes to a couple of days (depending on the size and complexity of the app)

</VClicks>

---
layout: intro
---

# What will happen to Nuxt 3?

---

# What will happen to Nuxt 3?

<VClicks>

* Nuxt 3 will be maintained for ~6 months
* Backporting of features and bug fixes
* After that, no further support

</VClicks>

---
layout: intro
---

# Let's <span class="underline"> **not** </span> make majors a **marketing thing**

---
layout: intro
---

# <span class="text-[#00DC82]">Features</span>

---

# <span class="text-[#00DC82]">Features</span>

<VClicks depth="2">

* New directory structure
  * `app` folder for everything related to Vue/Nuxt
  * `server` folder for API routes and everything in the Nitro-context
  * `shared` folder for contextless code (types, zod schemas)
* Restructured `tsconfig.json`
* Faster CLI
* Better Data Fetching

</VClicks>

---
layout: intro
---

# <span class="text-[#00DC82]">Features in v4.1</span>



---

# <span class="text-[#00DC82]">Features in v4.1</span>

<VClicks depth="2">

* More stable chunk names through an import map
* 🦀 Experimental Rolldown Support (often ~3x speedup)
* Lazy hydration without auto imports
* Modules can specify dependencies
* Lifecycle hooks for modules
* and more*

</VClicks>


---
layout: intro
---

# <span class="text-[#00DC82]">Upcoming</span> Features (core & modules)

---

# <span class="text-[#00DC82]">Upcoming</span> Features (core & modules)

<VClicks depth="2">

* Perf Hints Module
* a11y Module
* Strongly typed fetch calls (coming to Nitro v3)
* Streaming with SSR
* Performance improvements (with and without `rolldown-vite`)

</VClicks>

---
layout: intro
---

# Anything <span class="text-[#00DC82]">else</span> you want to see or ask?

---
layout: intro
---

# What do all these frameworks have in common?


---
layout: intro
preload: false
transition: none
---

<div class="flex justify-center items-center h-full w-full">

<div class="grid grid-cols-4 gap-y-8 gap-x-32 items-center">

  <!-- Row 1 -->
  <logos-analog size="4rem" />
  <logos-angular-icon size="4rem" />
  <logos-react size="4rem" />
  <logos-vue size="4rem" />

  <!-- Row 2 -->
  <logos-svelte-icon size="4rem" />
  <logos-solidjs-icon size="4rem" />
  <logos-ember size="4rem" />
  <logos-remix-icon class="filter filter-invert" size="4rem" />

  <!-- Row 3 -->
  <img src="https://raw.githubusercontent.com/TanStack/tanstack.com/refs/heads/main/public/images/logos/logo-color-600.png ?raw=true" class="w-20" />
  <logos-laravel size="4rem" />
  <logos-ruby size="4rem" />
  <logos-marko size="4rem" />

  <!-- Row 4 -->
  <img src="https://vitepress.dev/vitepress-logo-large.svg" alt="VitePress" class="w-16 ml-2" />
  <logos-qwik-icon size="4rem" />
  <logos-redwoodjs size="4rem" />
  <logos-nuxt-icon size="4rem" />

</div>

</div>

---
layout: intro
preload: false
transition: none
---

<h1 class="mt-12 flex justify-center items-center" v-motion :initial="{ scale: 0.1 }" :enter="{ scale: 3, transition: { duration: 500 } }">

<logos-vitejs class="text-10xl"/>

</h1>

---

# Current Vite "Stack"

<div class="flex flex-col items-center justify-center space-y-8">

  <!-- Vite Logo -->
  <logos-vitejs class="text-9xl mb-4" />

  <!-- Tool Logos and Responsibilities with swirl animation -->
  <div class="grid grid-cols-3 gap-12 mt-6">
    <div
      v-motion
      v-click
      :initial="{ x: -120, y: 0, scale: 0.7, opacity: 0.7 }"
      :enter="{ x: 0, y: 0, scale: 0.9, opacity: 1, transition: { delay: 100, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-esbuild size="2.5rem" />
      <span class="font-semibold mt-2">esbuild</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Pre-bundling, Transforms,<br>
        and Minification
      </span>
    </div>
    <div
      v-motion
      v-click
      :initial="{ y: 80, scale: 0.7, opacity: 0.7 }"
      :enter="{ y: 0, scale: 0.9, opacity: 1, transition: { delay: 200, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-rollup size="2.5rem" />
      <span class="font-semibold mt-2">Rollup</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Bundling, Plugins,<br>
        and (limited) Chunk Control
      </span>
    </div>
    <div
      v-motion v-click
      :initial="{ x: 120, y: 0, scale: 0.7, opacity: 0.7 }"
      :enter="{ x: 0, y: 0, scale: 0.9, opacity: 1, transition: { delay: 300, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-swc size="2.5rem" />
      <span class="font-semibold mt-2">SWC</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Alternative for Transforms<br>
        React Fast Refresh
      </span>
    </div>
  </div>

</div>
---

# Unifying

<div class="flex flex-col items-center justify-center space-y-8">

  <!-- Vite Logo -->
  <logos-vitejs class="text-9xl mb-4"
    v-motion
    :initial="{ scale: 1 }"
    :enter="{ scale: 1.5, y: 40, transition: { delay: 1000, duration: 600 } }" />

  <!-- Tool Logos and Responsibilities with swirl animation -->
  <div class="grid grid-cols-3 gap-12 mt-6">
    <div
      v-motion
      :initial="{ x: 0, y: 0, scale: 0.9, opacity: 1 }"
      :enter="{ x: -120, y: 0, scale: 0.9, opacity: 0, transition: { delay: 100, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-esbuild size="2.5rem" />
      <span class="font-semibold mt-2">esbuild</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Pre-bundling, Transforms,<br>
        and Minification
      </span>
    </div>
    <div
      v-motion
      :initial="{ y: 0, scale: 0.9, opacity: 1 }"
      :enter="{ y: 80, scale: 0.7, opacity: 0, transition: { delay: 200, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-rollup size="2.5rem" />
      <span class="font-semibold mt-2">Rollup</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Bundling, Plugins,<br>
        and (limited) Chunk Control
      </span>
    </div>
    <div
      v-motion
      :initial="{ x: 0, y: 0, scale: 0.9, opacity: 0.9 }"
      :enter="{ x: 120, y: 0, scale: 0.7, opacity: 0, transition: { delay: 300, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-swc size="2.5rem" />
      <span class="font-semibold mt-2">SWC</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Alternative for Transforms<br>
        React Fast Refresh
      </span>
    </div>
  </div>
</div>

---

# Rolldown-Vite

<div class="flex flex-col items-center justify-center space-y-8">
  <div class="relative">
    <div class="relative inline-block">
      <logos-vitejs size="15rem" class="mb-4" />
      <span class="absolute bottom-0 right-2">
        <VoidzeroIconsRolldown size="7rem" class="rounded-full shadow-2xl border-2 border-black/50" />
      </span>
    </div>
  </div>
</div>

---
layout: image
image: /announcing-rolldown-vite.png
---

<div class="text-xs">

[Source](https://voidzero.dev/posts/announcing-rolldown-vite)

</div>

---
layout: intro
---

# Why another bundler?!

---

# Why another bundler?!

<VClicks>

* Two bundlers in Vite lead to **increased complexity**
* Also **inconsistencies** between development and production
* Limitations per bundler / features that neither Rollup nor esbuild supports (out of scope)
* (Bundled) builds could be faster

</VClicks>

---

<img src="https://external-preview.redd.it/IAMB6TV2YcGBo67tBJGJLpE9T2HnPTR_acYEe4uJrG8.png?auto=webp&s=d8f1ca2c748425d0c6a81f5de20c9297739e56a1" class="mx-auto h-100">

<div class="text-xs">

[Source](https://www.reddit.com/r/programmingcirclejerk/comments/5vw0j5/rewrite_everything_in_rust/)

</div>

---

# Time to meet Rolldown

<h1 class="text-center" v-if="heading">{{ heading }}</h1>
<div class="grid grid-cols-5">
<div class="col-span-4">

* <span class="underline font-bold">More</span> **than a "rustified" Rollup!**

<VClicks depth="2">

* Combines the best parts of prior art:
  * Rollup's API and compat to the plugin ecosystem
  * Speed and options from esbuild (such as inject, define, ...)
  * Optimization features that you know from webpack (fine-grained chunking)
* Experimental features:
  * Module Federation support (after 1.0)
  * HMR built-in
  * Native CSS Bundling Support
* Minification via [Oxc](https://oxc.rs/)

</VClicks>

</div>
<div class="col-span-1">
  <div class="h-full flex justify-end items-center">
    <VoidzeroIconsRolldown size="10rem" />
  </div>
</div>
</div>

---
layout: intro
---

# It does not stop there!

<VClicks>

## To build a bundler, you need a lot of tools - a foundation.

</VClicks>

---
layout: intro
---

<VoidzeroIconsOxc class="text-9xl mb-4" />

# Oxc

## The JavaScript Oxidation Compiler

---

# Oxc Components

<VClicks depth="2">

* [Fastest](https://github.com/oxc-project/bench-javascript-parser-written-in-rust) Parser (3x than `swc`), spec-conform (passing all Test262 stage 4 tests)
* [Fastest](https://github.com/oxc-project/bench-resolver) Resolver (26x faster than `enhanced-resolve`)
* [Fastest](https://github.com/oxc-project/bench-transformer) Transformer (40x Babel, 4x `swc`)
  * DTS emits (with Isolated Declarations) are ~20-45x faster than `tsc`
* [Fastest](https://github.com/oxc-project/bench-javascript-linter) Linter - Oxlint (50~100x faster than ESLint)
* Minifier with [best speed/compression combo](https://github.com/privatenumber/minification-benchmarks)
* Prettier-compatible fast Formatter is work in progress (88.70% JS, 57.42% TS compatibility so far)

</VClicks>

<!--

Ecmascript conformance test suits

-->

---

# Oxlint is stable!

<VClicks depth="2">

* 500+ rules ported from popular ESLint plugins
* Used in [Preact](https://github.com/preactjs/preact/blob/main/oxlint.json), [Bun](https://github.com/oven-sh/bun/blob/main/oxlint.json), [Vue](https://github.com/vuejs/core/pull/13326) (PR almost merged), Shopify, Airbnb, Mercedes-Benz, and many other projects
* WIP: Fine-grained (per-glob) configuration and more

</VClicks>

<VClick>

```
Finished in 22.5s on 264925 files with 101 rules using 10 threads.
```

</VClick>

---

# Future Oxlint features

<VClicks depth="2">

* Type-aware Linting
  * Linting with type information at speed
  * By integrating `tsgolint` (based on `ts-go`)
  * Available in Technical Preview with 40 type-aware Rules!
* JS Plugins
  * Support for JS plugins (like ESLint)
  * Use existing rules or write own ones
  * API should be as ESLint compatible as possible...
  * ...while keeping the performance
  * First Prototype is already working, not public yet

</VClicks>

---

# Oxlint for the Vue community?

<VClicks depth="2">

* What works
  * Partial Linting of `.vue` files (script setup block)
  * Linting of all your TS and JS files
* What doesn't work **yet**
  * Template parsing and linting
  * `eslint-plugin-vue` rules support
  * Type-aware linting for Vue components

</VClicks>

---

# Future plans of Rolldown-Vite

<div class="grid grid-cols-5">
<div class="col-span-4">


<VClicks depth="2">

* Phase 1 (current)
  * Separate package to stabilize and test `rolldown-vite`
* Phase 1.5
  * Vite 8 beta instead of `rolldown-vite` package
* Phase 2
  * Merge changes into `vite` when stable and release vite 8
  * Rolldown is then the default Bundler for `vite`
  * Full Bundle Mode as opt-in
* Phase 3
  * Full Bundle Mode as default
 
</VClicks>

</div>
<div class="col-span-1">

<div class="flex flex-col items-center justify-center space-y-8 mt-16">
  <div class="relative">
    <div class="relative inline-block">
      <logos-vitejs size="15rem" class="mb-4" />
      <span class="absolute bottom-0 right-2">
        <VoidzeroIconsRolldown size="7rem" class="rounded-full shadow-2xl border-2 border-black/50" />
      </span>
    </div>
  </div>
</div>
</div>
</div>

---

# Full Bundle Mode?

<VClicks depth="2">

* Vite's Dev Server is *unbundled* and fast
* Slow **Dev** Server with large (enterprise-level) projects
  * Tens of thousands of requests as no bundling exist
  * Would perform better with bundling
* Goals
  * Same or better dev server perf for small to medium projects
  * Better dev server startup / hard reload performance for large projects

</VClicks>

---

# Ready to use it?

2.5~16x build time reduction, ~4x (up to 100x) memory reduction during build

<div class="flex flex-col items-center justify-center space-y-8">
  <div class="relative">
    <div class="relative inline-block">
      <logos-vitejs size="12rem" class="mb-4" />
      <span class="absolute bottom-0 right-2">
        <VoidzeroIconsRolldown size="5rem" class="rounded-full shadow-2xl border-2 border-black/50" />
      </span>
    </div>
  </div>
</div>

<div class="mx-auto text-center mt-8 space-y-4">

## Available to try now as `rolldown-vite`

### Guide at [vite.dev/rolldown](https://vite.dev/rolldown)

</div>

---
layout: intro
---

# That's not the end yet!

<VClicks> 

## We want to unify the whole toolchain

</VClicks>

<VoidzeroIconsVoidzeroLogo class="text-white mx-auto" size="15rem" />

---
layout: intro
---

# TL;DR

---

# TL;DR

<VClicks depth="2">

* Vue is awesome
  * But so are many other frameworks
* Nuxt 4 is giving you a bunch of breaking changes but is easy to migrate to
* Nuxt 5 might release earlier than a year from now with Nitro v3
  * Nitro could come as experimental flag before
* Nuxt will stay open source
* Always bet on Vite
* The future of tooling is bright
  * Try out Oxlint and Rolldown-Vite for super fast builds and linting

</VClicks>


---


# Thanks a lot to my sponsors!
<img src="https://raw.githubusercontent.com/manniL/static/main/sponsors.svg" class="h-80 mx-auto" alt="My GitHub sponsors">

---
layout: two-cols
heading: Thank you for your attention!
---

<template v-slot:default>

<div class="flex flex-col justify-center items-center h-full">
<img
  class="w-75 rounded-full"
  src="https://lichter.io/img/me@2x.webp"
  />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>

</template>

<template v-slot:right>

<div class="space-y-2 mt-10 text-xl h-full">

* DevRel at <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" />
* <mdi-account-check class="dark:text-green-100 text-green-700" /> Web Engineering Consultant
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</div>

</template>