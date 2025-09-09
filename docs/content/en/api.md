---
title: 'API Reference'
description: 'Public API of @nuxtjs/axios and the injected $axios instance'
position: 7
category: 'API'
---

This page documents the public APIs exposed by this module.

## Injected instance: `$axios`

$axios is injected into:

- Context (`ctx.$axios`)
- Nuxt App (`app.$axios`)
- Vue instances (`this.$axios`)
- Vuex store (`store.$axios`)

### HTTP methods

Each of the standard axios methods is available and returns an AxiosResponse Promise:

- `request(config)`
- `delete(url, config?)`
- `get(url, config?)`
- `head(url, config?)`
- `options(url, config?)`
- `post(url, data?, config?)`
- `put(url, data?, config?)`
- `patch(url, data?, config?)`

#### `$` shortcuts (data-only)

These return the `data` property directly:

- `$request(config)`
- `$delete(url, config?)`
- `$get(url, config?)`
- `$head(url, config?)`
- `$options(url, config?)`
- `$post(url, data?, config?)`
- `$put(url, data?, config?)`
- `$patch(url, data?, config?)`

Example:
```js
// Axios style
const response = await this.$axios.get('/users')
const users = response.data

// Fetch style
const users = await this.$axios.$get('/users')
```

### Helpers

- `setBaseURL(baseURL: string)` — change base URL at runtime
- `setHeader(name: string, value?: string | false, scopes?: string | string[])` — set or clear default headers (per-scope)
- `setToken(token: string | false, type?: string, scopes?: string | string[])` — set Authorization header conveniently
- `create(options?: AxiosRequestConfig)` — create a new axios instance inheriting defaults

Examples:
```js
// base URL
this.$axios.setBaseURL('https://api.example.com')

// header for all requests
this.$axios.setHeader('X-Client', 'web')

// token for selected scopes
this.$axios.setToken('abc123', 'Bearer', ['post', 'delete'])

// derived instance
const api = this.$axios.create({ headers: { common: { Accept: 'text/plain' }}})
```

### Interceptor helpers

- `onRequest(fn)`
- `onResponse(fn)`
- `onError(fn)`
- `onRequestError(fn)`
- `onResponseError(fn)`

```js
export default ({ $axios, redirect }) => {
  $axios.onError((error) => {
    if (error.response?.status === 401) redirect('/login')
  })
}
```

### Cancelation utilities

- `CancelToken` — factory: `this.$axios.CancelToken.source()`
- `isCancel(error)`

```js
const source = this.$axios.CancelToken.source()
const req = this.$axios.$get('/users', { cancelToken: source.token })
// Later
source.cancel('User navigated away')
```

### Progress

Client-only progress integration respects `config.progress !== false`:
```js
await this.$axios.$get('/heavy', { progress: false })
```

## Module options (overview)

See the detailed Options reference, including defaults and env overrides: [Options](/options).

Key options:
- `baseURL`, `browserBaseURL`, `https`
- `progress`, `retry`, `credentials`
- `proxy`, `proxyHeaders`, `proxyHeadersIgnore`
- `headers`

## Types

TypeScript consumers get `NuxtAxiosInstance` with the helpers above, and module options are available via `Configuration['axios']`. See [Types](/helpers) and definitions in `types/index.d.ts`.
