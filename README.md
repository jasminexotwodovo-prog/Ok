# Realistic Makeup Editor (PWA)

Mobile‑first, privacy‑first, non‑destructive makeup editor. 100% client‑side.

## Scripts

- `npm run dev` — start Vite dev server
- `npm run build` — production build
- `npm run preview` — preview build

## Tech

React + TypeScript + Vite, WebGL2/WebGPU (fallback to WebGL2), MediaPipe FaceMesh, Zustand, Immer.
PWA: offline + home‑screen install. No uploads; everything on‑device.

## Dev Notes

- Start with one face, then enable multi‑face chips.
- Overlays only. Never warp the face mesh.
- Keep “one‑click natural” subtle and editable.
