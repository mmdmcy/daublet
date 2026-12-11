# Daublet

Local paint app in the browser: images as movable layers, brush and eraser, shapes, arrows and text, export to PNG, JPEG or WebP.

A static web page with no dependencies and no build step; it runs from `index.html`.


## Layout

- `index.html`, `styles.css`: The page.
- `app.js`: Everything else: layers, tools, project files, export.
- `docs/`: [Architecture](docs/architecture.md), [product vision](docs/product-vision.md).
- `linuxmice-component.toml`: Catalog entry for lmice; Daublet does not need lmice.


## Status

| Check                 | Y/N |
|-----------------------|-----|
| `node --check app.js` | Y   |
| Automated UI tests    | N   |

Layers can be reordered, hidden, locked, duplicated and deleted.
Projects save as editable `.daublet.json` files.


## Use

Open `index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server 8000
```


## License

MIT, see [LICENSE](LICENSE).
