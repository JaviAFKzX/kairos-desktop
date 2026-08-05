# Kairos

**Kairos** es el asistente clínico de atención temprana de [Andaconmigo](https://andaconmigohub.com): una app de escritorio con un agente que trabaja contigo — lee y redacta informes, consulta el correo y la agenda, ejecuta tareas programadas y te acompaña en la orientación clínica preliminar.

> Kairos es una herramienta de orientación clínica preliminar. Verifica instrumentos, edades y protocolos contra manuales oficiales antes de decisiones clínicas.

## Descargar

Ve a la [**última versión**](https://github.com/JaviAFKzX/kairos-desktop/releases/latest) y descarga el instalador de tu sistema:

| Sistema | Archivo |
|---|---|
| **Windows** (x64) | `Kairos-Setup-X.Y.Z.exe` |
| **Mac** (Apple Silicon) | `Kairos-X.Y.Z-arm64.dmg` |

## Instalación en Windows

1. Descarga el `.exe` y ejecútalo.
2. Windows SmartScreen puede avisar (la app aún no lleva firma comercial): pulsa **Más información → Ejecutar de todas formas**.
3. Se instala solo y se abre. Listo.

## Instalación en Mac (importante)

Al no estar todavía firmada por Apple, macOS mostrará *«la app está dañada»*. **No lo está** — es la marca de cuarentena que macOS pone a todas las descargas. Para instalarla:

1. Abre el `.dmg` y arrastra **Kairos** a **Aplicaciones**.
2. Abre **Terminal** y ejecuta:

   ```bash
   xattr -cr /Applications/Kairos.app
   ```

3. Abre Kairos con normalidad desde Aplicaciones.

## Primer arranque

1. Inicia sesión con tu **cuenta Kairos** (o introduce tu API key en Ajustes).
2. Elige tu carpeta de trabajo si la app te la pide.
3. Escribe en el chat — Kairos hace el resto.

## Actualizaciones

- **Windows**: automáticas. La app descarga la versión nueva en segundo plano y se instala al cerrar y volver a abrir.
- **Mac**: descarga el `.dmg` nuevo de la [página de releases](https://github.com/JaviAFKzX/kairos-desktop/releases/latest) y repite la instalación (incluido el `xattr`).

## Privacidad

Tu trabajo clínico vive en **tu equipo**: las conversaciones y documentos se guardan en local. La inferencia va cifrada al gateway de Kairos (servidores en España). Sin rastreadores, sin analítica de terceros.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Mac: «la app está dañada» | Es la cuarentena de macOS: ejecuta `xattr -cr /Applications/Kairos.app` |
| Windows: aviso de SmartScreen | **Más información → Ejecutar de todas formas** |
| «Servicio en mantenimiento» al abrir | Revisa tu conexión; si persiste, cierra y reabre la app |
| No aparece una actualización (Windows) | Cierra la app del todo (icono de bandeja incluido) y reábrela |

---

Los archivos `latest.yml` y `.blockmap` de cada release son internos del sistema de actualizaciones automáticas — no hace falta tocarlos.
