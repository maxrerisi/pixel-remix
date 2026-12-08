# Pixel Remix

Rebuilds one image (the **shape**, right) using only the exact pixels of another (the **colors**, middle), and shows the result on the left. Images come from [picsum](https://picsum.photos). Click any image to cycle it; **Flip** swaps colors and shape.

Single static page: `index.html`.

## Run locally

```bash
python3 -m http.server 8765
```

## Deploy with Coolify

**Dockerfile** build pack, port **80**, health check path `/healthz`. Domain: `remix.rerisi.com`.
