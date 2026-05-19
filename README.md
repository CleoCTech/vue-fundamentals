# .

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```


# How Vue Works

Traditional JavaScript:
  1. Get the element: document.getElementById('price')
  2. Change data: price = 60
  3. Manually update DOM: element.textContent = price
  4. Repeat for every change...

Vue.js:
  1. Declare data: const price = ref(60)
  2. Write template: <p>{{ price }}</p>
  3. Change data: price.value = 75
  4. Done. The page updates automatically.


  `<input id="price" type="text" >`

```
  <script>
  const price = document.getElementById('price')
  price = 60;
   element.textContent = price
  </script>

```  

onBeforeMount()  → Before the component renders (rare)
onMounted()      → After the component renders (MOST COMMON — fetch data here)
onBeforeUpdate() → Before the DOM updates (rare)
onUpdated()      → After the DOM updates (rare)
onBeforeUnmount()→ Before the component is removed (clean up)
onUnmounted()    → After the component is removed (clean up)