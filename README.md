# Botitas UI Kit — Actividad #5

Biblioteca visual para un sistema de rescate y adopción animal, desarrollada con HTML5 y CSS3 puro, sin frameworks.

## Archivos
- `index.html`: página de demostración de Botitas.
- `style.css`: variables, componentes y diseño adaptable.
- `README.md`: guía del proyecto.

## Ejecutar
Descomprime el ZIP, abre la carpeta en Visual Studio Code y abre `index.html` en un navegador. También puedes usar Live Server.

## Componentes
Botones primario, secundario y de peligro; formularios `input` y `select`; tarjetas de animales; badges de urgencia alta, media y baja; alerta informativa y paleta de colores.

## Design System
Las variables están en `:root`, al inicio de `style.css`. Puedes modificar allí colores, tipografía, bordes y sombras.

## Accesibilidad y responsive
Se usan etiquetas semánticas, etiquetas de formulario, foco visible, navegación por teclado, media queries y `prefers-reduced-motion`.

## Git y GitHub
Sustituye `USUARIO` y `REPOSITORIO` por tus datos reales:
```bash
git init
git switch -c feature/ui-kit
git add index.html style.css README.md
git commit -m "feat: crear Botitas UI Kit"
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin feature/ui-kit
```
Integración a develop:
```bash
git switch develop
git pull origin develop
git merge feature/ui-kit
git push origin develop
```
Si develop no existe, créala según las instrucciones del docente. Toma capturas reales de los comandos y resultados.
