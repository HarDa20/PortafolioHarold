# Portafolio — Harold David Hernández

Sitio estático (HTML/CSS/JS puro, sin dependencias) listo para publicarse en GitHub Pages.

## Estructura

```
portfolio/
├── index.html
├── style.css
├── script.js
└── assets/
    └── cv/
        └── Harold_Hernandez_CV.pdf
```

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `HarDa20/portafolio` (público).
2. Sube estos archivos a la raíz del repositorio (o dentro de una carpeta `docs/`, según prefieras):
   ```bash
   git init
   git add .
   git commit -m "Primer despliegue del portafolio"
   git branch -M main
   git remote add origin https://github.com/HarDa20/portafolio.git
   git push -u origin main
   ```
3. En GitHub, entra a **Settings → Pages**.
4. En "Build and deployment", elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/ (root)` (o `/docs` si la usaste).
5. Guarda. En 1-2 minutos tu sitio quedará publicado en:
   `https://HarDa20.github.io/portafolio/`

También puedes usar un repositorio especial `HarDa20.github.io` (sin necesidad de configurar Pages) para que el sitio quede en la raíz de tu dominio de GitHub.

## Personalizar después

- **Foto**: agrega una imagen tuya (por ejemplo `assets/foto.jpg`) y colócala en el hero si quieres — el diseño actual no depende de una foto, pero admite una fácilmente.
- **Proyectos con demo/repo público**: si subes alguno de tus proyectos a GitHub como repositorio independiente, puedo añadir enlaces "Ver demo" / "Ver código" a las tarjetas de la sección Proyectos.
- **Colores/tipografía**: todos los valores están centralizados como variables CSS al inicio de `style.css` (`:root`), fáciles de ajustar.
