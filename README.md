# Astro: a CSS `?url` import emits an empty JS chunk

Since Astro 7.5.3, a client script that imports a stylesheet with `?url` also imports an empty JS chunk.

```sh
npm install
npm run build
ls -l dist/_astro
```

With 7.5.3, `dist/_astro` holds a 0-byte `a-86e95aa4.*.js`, which the page's script imports. With 7.5.2 (`npm install -E astro@7.5.2`, then build again) it holds only the stylesheet, and the script is inlined in `dist/index.html`.
