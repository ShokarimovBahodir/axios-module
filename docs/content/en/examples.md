---
title: 'Examples'
description: 'Common usage patterns for @nuxtjs/axios'
position: 10
category: 'Guides'
---

## Setup and basic usage

```js{}[nuxt.config.js]
export default {
  modules: ['@nuxtjs/axios'],
  axios: {
    baseURL: 'http://localhost:3000/api'
  }
}
```

```vue{}[pages/index.vue]
<template>
  <div>
    <p>IP: {{ ip }}</p>
  </div>
</template>
<script>
export default {
  async asyncData({ $axios }) {
    const ip = await $axios.$get('https://icanhazip.com')
    return { ip }
  }
}
</script>
```

## Authentication token

```js{}[plugins/auth.ts]
export default function ({ $axios, store }) {
  $axios.onRequest((config) => {
    const token = store.state.auth?.token
    if (token) {
      $axios.setToken(token, 'Bearer')
    } else {
      $axios.setToken(false)
    }
    return config
  })
}
```

## Runtime baseURL switching

```js{}[plugins/baseURL.js]
export default function ({ $axios, route }) {
  if (route.path.startsWith('/admin')) {
    $axios.setBaseURL('https://api.example.com/admin')
  } else {
    $axios.setBaseURL('https://api.example.com/public')
  }
}
```

## Retry failed requests

```js{}[nuxt.config.js]
export default {
  modules: ['@nuxtjs/axios'],
  axios: {
    retry: { retries: 3 }
  }
}
```

## Disable progress for specific requests

```js
await this.$axios.$get('/heavy', { progress: false })
```

## Cancel requests

```js
const source = this.$axios.CancelToken.source()

this.$axios.$get('/user', { cancelToken: source.token })
  .catch((error) => {
    if (this.$axios.isCancel(error)) {
      console.log('Canceled')
    }
  })

// later
source.cancel('Stopped by user')
```

## Create a derived instance

```js{}[plugins/api.js]
export default function ({ $axios }, inject) {
  const api = $axios.create({
    headers: {
      common: { 'X-API': '1' }
    }
  })

  api.setBaseURL('https://my_api.example.com')

  inject('api', api)
}
```

## Proxy configuration

```js{}[nuxt.config.js]
export default {
  modules: ['@nuxtjs/axios'],
  axios: { proxy: true },
  proxy: {
    '/api/': { target: 'https://backend.example.com', pathRewrite: { '^/api/': '' } }
  }
}
```
