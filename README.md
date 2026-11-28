# Mesa de ayuda de servicios del campus

Proyecto del curso de Programación Web de la Universidad de Lima.

Este repositorio tiene el front-end, hecho con React y Vite. Todas las historias, de HU-1 (cuenta y acceso) a HU-7 (métricas y usuarios), usan la API REST, que está en el repositorio [Trabajo-Programacion-Web-backend](https://github.com/Nevetzzz15/Trabajo-Programacion-Web-backend).

## Integrantes

- Raul Alexander Calizaya Zumaran
- Jhonatan Jesus Castañeda Condori
- Steven Jean Paul De La Cruz Palomino
- Alexander Sebastian Garay Guiño
- Aaron D'Alessandro Lopez De La Cruz
- Paolo Junior Tacsa Crispin
- Natalie Lucia Vigo Manrique

## Cómo probarlo

Se necesita tener Node.js instalado.

```
git clone https://github.com/Nevetzzz15/Trabajo-Programacion-Web.git
cd Trabajo-Programacion-Web/frontend
npm install
npm run dev
```

Luego abre http://localhost:5173 en el navegador.

Para iniciar sesión la API debe estar encendida: sigue los pasos del README de [Trabajo-Programacion-Web-backend](https://github.com/Nevetzzz15/Trabajo-Programacion-Web-backend).

## Despliegue en Vercel

La aplicación está publicada en https://mesa-ayuda-gilt.vercel.app y usa la API de https://mesa-ayuda-api-2uei.onrender.com/api (las cuentas de prueba son las del README del backend).

1. En Vercel, importa este repositorio y elige `frontend` como *Root Directory*. Vercel reconoce Vite: compila con `npm run build` y publica la carpeta `dist`.
2. En *Environment Variables* agrega `VITE_API_URL` con la URL de la API en Render más `/api` (por ejemplo `https://mesa-ayuda-api.onrender.com/api`). Si la cambias, vuelve a desplegar, porque Vite la fija al compilar.
3. Copia la URL que te da Vercel y ponla como `CORS_ORIGIN` de la API en Render, sin `/` al final.

Vercel está conectado a este repositorio: cada cambio que llega a `main` se publica solo en unos minutos.

`frontend/vercel.json` hace que cualquier ruta (como `/supervisor/cola`) cargue la aplicación, así funcionan los enlaces directos y recargar la página.
