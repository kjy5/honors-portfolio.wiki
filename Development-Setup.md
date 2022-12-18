These are the tools I used and the steps I took to create a working environment to build and develop this website. This
includes what packages I installed and any special notes for importing and/or setup.

# Tools

- [JetBrains WebStorm](https://www.jetbrains.com/webstorm/)
- [Node.js 18](https://nodejs.org/en/)
- [Vite](https://vitejs.dev/)

# Vite Setup

- `npm create vite@latest`
- Using `react-swc-ts` template
    - Chose React over other frameworks for compatibility with many popular libraries
    - Chose SWC over Babel for faster compilation
    - Chose TypeScript over JavaScript for type safety
- Installed `@vitejs/plugin-legacy` to support older browsers
    - `npm i -D @vitejs/plugin-legacy`
    - `npm i -D terser` (dependency of `@vitejs/plugin-legacy`)
    - Added to `vite.config.ts`:
      ```js
      plugins: [
          // other plugins
          legacy({
              targets: ['defaults', 'not IE 11']
          })
      ];
      ```
- Added `base: '/honors-portfolio/` to `vite.config.ts` to support GitHub Pages

# Libraries: installations, imports, and any special notes

- Sass: `npm i -D sass`
- Three.js: `npm i three`
  - `npm i -D @types/three` (for TypeScript)
  - `import * as THREE from 'three';`
  - 