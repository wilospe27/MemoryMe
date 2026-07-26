# Método Campayo — entrenador web

Entrenador de los tres métodos de Ramón Campayo, en un solo archivo HTML sin dependencias:

- **📕 Aprende inglés en 7 días** — 816 palabras con pronunciación figurada y asociación inverosímil, 135 frases de práctica, gramática y el plan de 7 días. Repaso espaciado, dictado por voz y test.
- **🧠 Desarrolla una mente prodigiosa** — tabla de conversión número→consonante, casillero mental de 100 casillas personalizable, conversor bidireccional, cadenas de asociación y psicotecnia.
- **⚡ Curso definitivo de lectura rápida** — test de ppm con tablas valorativas, ejercicios de campo visual y los cinco entrenamientos del *Turbo-Speed Reader* (EL, EO, EPM, EVM, EMD) reconstruidos en el navegador.
- **📎 Biblioteca** — adjunta tus propios PDF; se guardan en IndexedDB, en tu dispositivo.

## Privacidad y derechos de autor

Este repositorio **no contiene los libros**. Solo el programa de entrenamiento y las tablas y ejercicios necesarios para usarlo, a modo de material de estudio personal.

Los PDF que adjuntes en la Biblioteca se guardan **exclusivamente en el almacenamiento local de tu navegador** (IndexedDB). No se suben a este repositorio ni a ningún servidor.

Los libros son obra de Ramón Campayo, publicados por Editorial EDAF. Si el método te sirve, cómpralos.

## Uso

Abre `index.html`. No necesita servidor, aunque la instalación como app y el modo sin conexión requieren servirlo por HTTP (por ejemplo, GitHub Pages).

## Sincronización

El progreso se guarda en `localStorage`, por dispositivo. Desde **🏠 Inicio** puedes:

- Subirlo y bajarlo con un **Gist secreto** de GitHub (necesitas un token personal con permiso `gist`).
- Exportarlo e importarlo como archivo JSON.

## Estructura

```
index.html              la app entera
manifest.webmanifest    metadatos de instalación (PWA)
sw.js                   service worker para uso sin conexión
icon-192.png
icon-512.png
```

## Actualizar

Al subir una versión nueva, incrementa `CACHE` en `sw.js` (`campayo-v1` → `campayo-v2`) para que los navegadores descarten la copia antigua.
