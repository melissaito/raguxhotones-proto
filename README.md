# Ragu x Hot Ones

Single-page scroll experience. Uses a 3D jar model (`saucejar.glb`).

## Run locally

**Important:** Start the server **from this folder** so the page and model load correctly.

```bash
cd "/Users/melissaito/Desktop/Personal Work & Resources/ragu/raguxhotones-proto"
npx serve .
```

Then open: **http://localhost:3000**

Do **not** open `http://localhost:3000/raguxhotones-proto/` — that path only works if you ran `npx serve` from the parent folder, and can cause 404s. Run `npx serve .` from inside `raguxhotones-proto` and use **http://localhost:3000** (root).
