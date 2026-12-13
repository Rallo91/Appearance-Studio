# Appearance Studio para Spicetify

**Creado por @Rallo91**

### Sobre el desarrollo

Appearance Studio nació como un proyecto personal y fue desarrollado con asistencia significativa de ChatGPT para la generación de código, corrección de errores, optimización y documentación. Las decisiones de diseño visual, las pruebas y el mantenimiento del proyecto están a cargo de **_@Rallo91_**.

El proyecto es de código abierto y está abierto a sugerencias y contribuciones.

[English](README.md)

Editor visual flotante para Spotify de escritorio. Incluye fondos y colores en tiempo real, opacidad de paneles, letras, ajustes por pantalla, navegación automática y perfiles JSON. Permite usar fondos independientes sin requerir Hazy.

## Instalación
1. Instala Spicetify y selecciona **una sola** carpeta de idioma.
2. Copia `appearance-studio.js` a la carpeta Extensions de Spicetify (Windows: `%APPDATA%\spicetify\Extensions`). El archivo `.txt` contiene el mismo código.
3. Ejecuta:

```sh
spicetify config extensions appearance-studio.js
spicetify apply
```

4. Abre el icono de la paleta o pulsa Alt + Shift + A.

Desactiva reglas CSS que entren en conflicto. Selecciona una pantalla desde el menú principal y modifica sus controles. Los ajustes se guardan localmente; exporta los perfiles antes de borrar los datos de Spotify. Ambos idiomas comparten el formato de configuración. Las actualizaciones de Spotify pueden afectar los selectores o la navegación automática. Windows es la plataforma de desarrollo; otras plataformas no están verificadas.

Extensión comunitaria independiente, sin afiliación con Spotify ni Spicetify. Consulta LICENSE.

## Cambios en v1.0.1

- Corrección del panel derecho en letras a pantalla completa y títulos detrás de la biblioteca expandida.
- Corrección de degradados y fondos de color en mixes y radios de artistas.
- Esquinas redondeadas en videos.
- Notificaciones personalizables (fondo, texto, icono, esquinas, desenfoque y sombra).
- Compatibilidad con presets anteriores.
