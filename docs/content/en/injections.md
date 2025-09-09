---
title: 'Injections'
description: 'Where and how $axios is injected in a Nuxt app'
position: 8
category: 'API'
---

This module injects a single axios instance as `$axios` into multiple places.

## Context and App

Available in all server/client contexts and Nuxt app options:

```js
export default async function (ctx) {
  // ctx.$axios
  const data = await ctx.$axios.$get('/health')
}
```

```js
export default function ({ app }) {
  // app.$axios
  app.$axios.onRequest((config) => {
    config.headers['X-From-App'] = '1'
  })
}
```

## Vue instances

Available on `this` inside components:

```js
export default {
  async mounted () {
    this.items = await this.$axios.$get('/items')
  }
}
```

## Vuex store

Available on the store instance, including actions:

```js
export const actions = {
  async load ({ commit, rootState }) {
    const items = await this.$axios.$get('/items')
    commit('setItems', items)
  }
}
```

Type augmentation is provided by this module so `$axios` is typed on `Context`, `NuxtAppOptions`, `Vue`, and `vuex Store` when using TypeScript.
