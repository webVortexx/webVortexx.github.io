# Rahul Prajapati · Portfolio

DevOps / SRE portfolio: a single static page with a scroll-driven three.js sky world.

## Run locally

Serve the folder over HTTP (opening `index.html` as a file blocks the textures):

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Structure

- `index.html` — the whole site (styles, content and scripts)
- `lib/` — bundled libraries and fonts, so nothing loads from a CDN
- `media/` — hero photo and floating island textures

## Credits

- [three.js](https://threejs.org) (MIT)
- [GSAP](https://gsap.com) and ScrollTrigger (GSAP standard licence)
- [Lenis](https://github.com/darkroomengineering/lenis) (MIT)
- Fonts: Archivo, Inter and JetBrains Mono via [Fontsource](https://fontsource.org) (SIL Open Font License)
- Brand icons: [Simple Icons](https://simpleicons.org) (CC0)
