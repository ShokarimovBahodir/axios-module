---
title: 'Types and Options'
description: 'TypeScript types and full options for @nuxtjs/axios'
position: 9
category: 'API'
---

## TypeScript

This module ships types augmenting Nuxt and Vue contexts with `$axios` and providing `NuxtAxiosInstance` helpers.

Key definitions (see `types/index.d.ts`):

- `NuxtAxiosInstance` extends `AxiosStatic` with:
  - `$request`, `$get`, `$delete`, `$head`, `$options`, `$post`, `$put`, `$patch`
  - `setBaseURL`, `setHeader`, `setToken`, `create`
  - `onRequest`, `onResponse`, `onError`, `onRequestError`, `onResponseError`
- Module augmentations:
  - `@nuxt/types` Context and NuxtAppOptions: `$axios: NuxtAxiosInstance`
  - `vue/types/vue` Vue: `$axios: NuxtAxiosInstance`
  - `vuex/types/index` Store: `$axios: NuxtAxiosInstance`
- Request config augmentation: `AxiosRequestConfig` accepts `progress?: boolean`

Example:
```ts
import { Plugin } from '@nuxt/types'

const plugin: Plugin = ({ $axios }) => {
  $axios.onRequest((config) => {
    config.headers = config.headers || {}
    config.headers['X-Request-Id'] = String(Date.now())
  })
}

export default plugin
```

## Options

All options are configured under `axios` in `nuxt.config.js` and can be overridden by runtime config.

```js
export default {
  modules: ['@nuxtjs/axios'],
  axios: {
    // Options here
  },
  publicRuntimeConfig: {
    axios: { browserBaseURL: process.env.BROWSER_BASE_URL }
  },
  privateRuntimeConfig: {
    axios: { baseURL: process.env.BASE_URL }
  }
}
```

### List of options

- **baseURL**: `string` — default `http://[HOST]:[PORT][PREFIX]` (env: `API_URL`)
- **browserBaseURL**: `string` — default: `baseURL` (env: `API_URL_BROWSER`)
- **https**: `boolean` — force https in URLs
- **progress**: `boolean` — enable Nuxt progress bar integration (client-only)
- **retry**: `boolean | IAxiosRetryConfig` — enable and configure axios-retry
- **credentials**: `boolean` — auto-set `withCredentials` for same-origin/baseURL requests
- **proxy**: `boolean | object` — integrate with `@nuxtjs/proxy`
- **proxyHeaders**: `boolean` — forward SSR request headers
- **proxyHeadersIgnore**: `string[]` — headers to strip in SSR
- **headers**: `{ common?, delete?, get?, head?, post?, put?, patch? }` — default headers
- **host**, **port**, **prefix** — used to build defaults for base URLs; also configurable via env `API_HOST`/`HOST`, `API_PORT`/`PORT`, `API_PREFIX`

Notes:
- When `proxy` is enabled, prefer `prefix` instead of `baseURL`.
- When `https` is `true`, both `baseURL` and `browserBaseURL` are converted to `https`.
- `progress` can be disabled per-request with `config.progress = false`.
