# Trivia Musical

**Un juego de cultura musical con un catálogo abierto a nuevas playlists.**

![Estado](https://img.shields.io/badge/Estado-Proyecto_finalizado-167D68)
![Progreso](https://img.shields.io/badge/Alcance_original-100%25-167D68)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-26364A)
![Spotify](https://img.shields.io/badge/Spotify-Web_API-1DB954)

## Sobre el proyecto

Trivia Musical nació como un juego social basado en la selección aleatoria de canciones de Spotify y la visualización de sus metadatos. En lugar de depender de un banco cerrado de preguntas, utiliza playlists como fuente de contenido musical, permitiendo ampliar el catálogo sin preparar manualmente cada ronda.

## Funcionalidades

| Módulo | Descripción |
| --- | --- |
| Catálogo musical | Canciones procedentes de una playlist de Spotify. |
| Selección aleatoria | Elección de canciones para las rondas. |
| Metadatos | Consulta del título, álbum, año de publicación y artistas. |
| Reproductor | Integración de Spotify mediante un reproductor embebido. |

## Tecnología

HTML5, CSS3, JavaScript y Spotify Web API.

```mermaid
flowchart LR
    A[Playlist de Spotify] --> B[Selección aleatoria]
    B --> C[Consulta de metadatos]
    C --> D[Interfaz de juego]
```

## Estado del proyecto

**Finalizado · 100 % del alcance original.**

El proyecto funcionó como herramienta independiente y su concepto de juego musical se integró posteriormente en PEB. Por ello, su desarrollo independiente se da por cerrado.

Este repositorio conserva la implementación histórica. Para ejecutarla hoy puede ser necesario adaptar la autenticación y configuración a los requisitos actuales de Spotify.

---

Proyecto personal de **Alejandro Latorre López**.
