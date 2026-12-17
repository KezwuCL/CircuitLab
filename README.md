# CircuitLab → VoltFlow redirect

CircuitLab was renamed **VoltFlow**. The website now lives at <https://kezwucl.github.io/VoltFlow/> and its code is in [KezwuCL/VoltFlow](https://github.com/KezwuCL/VoltFlow).

This repository only keeps old links working. It contains no copy of the website.

## How it works

- Each old page (`calculator/`, `information/`, `formulas/`, `about/`, `builder/`, `simulator/` and the home page) has a small `index.html`. A short script swaps `/CircuitLab` for `/VoltFlow` in the address and keeps any `?query` and `#section`. For example, `/CircuitLab/calculator/#parallel` goes to `/VoltFlow/calculator/#parallel`.
- `404.html` handles any other old address the same way, because GitHub Pages shows it for paths that do not exist here.
- If JavaScript is off, a `meta refresh` tag opens the matching VoltFlow page (without the query or section). In `404.html` the old page is unknown, so it opens the VoltFlow home page. Every page also shows a link.
- The script only acts on addresses that start with `/CircuitLab`, so it cannot loop.

GitHub Pages cannot send a true HTTP 301 redirect, so this uses the browser-side method instead. The pages are marked `noindex` and point search engines to the new address with a canonical link.
