![Portfolio 3D](.github/cover.webp)

# Portfolio 3D

Una versión anterior de mi portfolio, hecha como experimento: al entrar elegís un camino y cada uno muestra mi trabajo de una forma distinta, incluida una ciudad en 3D y un juego.

Mi portfolio actual está en **[holasoyian.vercel.app](https://holasoyian.vercel.app)**.

## Tecnología

React 19, Vite, Three.js con React Three Fiber, Framer Motion y Tailwind. El formulario de contacto usa Express y Resend.

## Correrlo en tu computadora

```bash
npm install
npm run dev
```

## Dónde está cada cosa

| Archivo | Contenido |
| --- | --- |
| `src/components/WelcomeScreen.jsx` | Pantalla de elección |
| `src/components/CityCanvas.jsx` | Ciudad en 3D |
| `src/components/RpgGame.jsx` | Juego |
| `server.js` | Servidor y formulario de contacto |
