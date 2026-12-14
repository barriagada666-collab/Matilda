# Matilda

<p align="center">
  <img src="assets/logo.svg" alt="Logo de la aplicación" width="110" />
</p>

[![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=for-the-badge&labelColor=7f1d1d&logo=html5&logoColor=white)](https://github.com/barriagada666-collab)

Sitio web educativo de un solo archivo sobre la novela **_Matilda_**, de **Roald Dahl**: resumen de la obra, biografía del autor y cuestionario interactivo.

## Contenido

- Biografía de Roald Dahl y obras principales.
- Resumen de la trama: Matilda Wormwood, la biblioteca de la señora Phelps, la escuela Crunchem, la señorita Honey y la señora Trunchbull.
- Cuestionario con preguntas de opción múltiple y explicación de respuestas.
- Diseño responsive con Google Fonts (Montserrat / Nunito) y Font Awesome.

## Tecnologías

- **HTML5, CSS y JavaScript puro**, todo embebido en `index.html`.
- Sin dependencias, build ni etapa de compilación.

## Ejecución

Abrir `index.html` en un navegador. Si se prefiere servir por HTTP:

```bash
cd Matilda
python3 -m http.server 8000
```

Luego visitar `http://localhost:8000`.

## Estructura

```
index.html   Documento único con estilos, contenido y lógica del cuestionario
```
