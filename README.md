<p align="center"><img src="./assets/playstray-logo.webp" alt="Logotipo oficial de PLAYSTRAY" width="620"></p>

<h1 align="center">PLAYSTRAY</h1>

<p align="center"><strong>Browser Game Launcher</strong><br><em>Get lost in games. Find your favorites.</em></p>

<p align="center">
  <a href="https://github.com/Many39/PLAYSTRAY/releases/download/v0.4.12/PLAYSTRAY_0.4.12_Portable.zip"><img alt="Descargar PLAYSTRAY v0.4.12" src="https://img.shields.io/badge/Descargar-PLAYSTRAY_v0.4.12-6559e8?style=for-the-badge&logo=github"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-0078D4?style=for-the-badge">
  <img alt="Portable" src="https://img.shields.io/badge/Edición-Portable-00a9b9?style=for-the-badge">
  <a href="https://paypal.me/edgarmrs"><img alt="Donar con PayPal" src="https://img.shields.io/badge/Donar-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white"></a>
</p>

<p align="center"><a href="#descargas">Descargar</a> · <a href="#características">Características</a> · <a href="#instalación-y-actualizaciones">Instalación</a> · <a href="#soporte">Soporte</a> · <a href="./CHANGELOG.md">Cambios</a> · <a href="#apoya-el-proyecto">Donar</a></p>

---

## Acerca de PLAYSTRAY

Todos tus juegos web, reunidos en un solo lugar. PLAYSTRAY es un launcher de videojuegos de navegador para Windows que permite descubrir, organizar y ejecutar juegos desde una biblioteca, sin abrir una pestaña separada para cada título.

## Estado del proyecto

> **En desarrollo activo — no es una versión final.** PLAYSTRAY se está desarrollando poco a poco. La biblioteca, la compatibilidad y las funciones seguirán mejorando con nuevas versiones. Es posible encontrar errores, cambios y funciones todavía incompletas. Las sugerencias y los reportes de la comunidad son bienvenidos.

## Descargas

**PLAYSTRAY v0.4.12 ya está disponible para Windows x64 como versión preliminar.**

[![Descargar PLAYSTRAY para Windows](https://img.shields.io/badge/Descargar_Windows-v0.4.12-6559e8?style=for-the-badge&logo=windows)](https://github.com/Many39/PLAYSTRAY/releases/download/v0.4.12/PLAYSTRAY_0.4.12_Portable.zip)

| Archivo | Tamaño aproximado | Estado |
| --- | --- | --- |
| [PLAYSTRAY_0.4.12_Portable.zip](https://github.com/Many39/PLAYSTRAY/releases/download/v0.4.12/PLAYSTRAY_0.4.12_Portable.zip) | 503 MB | Versión preliminar · Portable x64 |

[Notas de esta versión](https://github.com/Many39/PLAYSTRAY/releases/tag/v0.4.12) · [Todas las versiones](https://github.com/Many39/PLAYSTRAY/releases)

Descarga el ZIP portable de los activos de la versión. El archivo automático de GitHub «Source code (zip)» contiene la documentación de este repositorio, no el launcher.

## Características

| Biblioteca | Experiencia de juego |
| --- | --- |
| Búsqueda, filtros por género y vistas de cuadrícula y lista | Navegación web integrada y pantalla completa |
| Favoritos y grupos personalizados | Protección contra publicidad, ventanas emergentes y redirecciones no deseadas |
| Portadas y sinopsis personalizables | Perfiles de teclado y mando por juego |
| Una ficha por título, con selección de versiones | Capturas y grabaciones locales |

La compatibilidad con los controles, los juegos web y los sitios externos varía según el título y el dispositivo.

## Instalación y actualizaciones

### Primera instalación

1. Descarga el ZIP de la versión portable desde [Releases](https://github.com/Many39/PLAYSTRAY/releases).
2. Extrae todo el contenido en una carpeta de tu elección.
3. Ejecuta `Playstray.exe`. Mantén el ejecutable junto a las DLL y la carpeta `resources`.
4. Necesitarás conexión a Internet para acceder a los juegos de navegador.

### Requisitos

- Windows x64.
- Espacio suficiente para extraer el paquete y guardar tus datos locales.
- Conexión a Internet para los juegos web.
- Teclado y ratón; mando opcional, según la compatibilidad de cada juego.

### Actualizar sin perder tus preferencias

Cierra PLAYSTRAY, respalda la carpeta `NexoPlayData` que se encuentra junto al ejecutable y conserva una copia antes de actualizar. Extrae la nueva distribución en otra carpeta y copia allí tu respaldo, con el launcher cerrado. No compartas esta carpeta: puede contener datos de navegación y sesiones.

Si una versión ofrece el archivo `SHA256SUMS.txt`, puedes comprobar el hash SHA-256 del ZIP descargado con PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\PLAYSTRAY_0.4.12_Portable.zip
```

Sustituye el nombre del archivo por el de la descarga y compara el resultado con el valor publicado. Un hash verifica la integridad; no sustituye una firma digital.

## Soporte

- [Reportar un error](https://github.com/Many39/PLAYSTRAY/issues/new?template=bug_report.md)
- [Proponer una mejora](https://github.com/Many39/PLAYSTRAY/issues/new?template=sugerencia.md)
- [Consultar el historial de cambios](./CHANGELOG.md)

Para reportar un problema, indica la versión de PLAYSTRAY, tu versión de Windows, el juego afectado y los pasos para reproducirlo. No publiques contraseñas, cookies, tokens, datos personales ni tu carpeta de datos completa.

## Apoya el proyecto

PLAYSTRAY continúa evolucionando. Si te gusta el launcher y quieres ayudar a que siga desarrollándose, puedes hacer una aportación voluntaria mediante PayPal. Las donaciones son opcionales y no son necesarias para utilizar la aplicación.

[![Donar con PayPal](https://img.shields.io/badge/Apoyar_PLAYSTRAY-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/edgarmrs)

## Sobre la distribución

Este repositorio contiene documentación pública de PLAYSTRAY. El programa es distribuido como un paquete portable en Releases. No es un repositorio de código fuente del launcher.

PLAYSTRAY carga juegos alojados en sitios web externos y no incluye ROMs, instalaciones ni los ejecutables de videojuegos.
