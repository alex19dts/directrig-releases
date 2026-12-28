# DirectRig & DirectRig Pro — Descargas y Actualizaciones

Canal oficial de distribución para Windows 10/11 (x64). El código fuente permanece privado; aquí se publican únicamente los instaladores, sus sumas **SHA-256** y el manifiesto firmado de las actualizaciones (`manifest.json`).

## Última versión

- **[Descargar última Release](https://github.com/alex19dts/directrig-releases/releases/latest)**
- **[Historial de cambios de todas las versiones · Changelog](CHANGELOG.md)**
- **[Manual](https://directrig.com/manual)** · **[Manual in English](https://directrig.com/en/manual)**

El instalador unificado (`DirectRig-Setup-<version>-win64.exe`) incluye ambas aplicaciones:
- **DirectRig** — Host VST2/VST3 y ASIO/WASAPI de ultra baja latencia para directo, con afinador cromático, analizador espectral, curva de respuesta, auditoría de Windows/USB y Modo Bunker.
- **DirectRig Pro** — Todo lo incluido en DirectRig más Patcher multi-canal VST2/VST3 paralelo/serie con PDC y sidechain, capturas de amplis (`.nam`) e IR de cabinas (`.wav`), ecualizador, Looper por capas, un Máster para todos los presets, setlists, snapshots y tres bancos **A/B/C** en cada preset, para tocar en directo con la pedalera.

## Licencias y Modo Trial

Al instalarlo sin licencia funciona en **modo Trial funcional sin caducidad** (audio ASIO/WASAPI, plugins y diagnóstico activos con sesión limpia).

- **Licencia DirectRig:** desbloquea todas las funciones de DirectRig (guardar y abrir presets `.drig` y perfiles de audio `.drigp`, Modo Bunker y aplicar optimizaciones de Windows).
- **Licencia DirectRig Pro:** desbloquea **DirectRig Pro y DirectRig** completos (setlists, bancos A/B/C y plugins ilimitados). Un preset de DirectRig se abre tal cual en Pro. Los archivos `.drigpatch` y los perfiles `.drig` de versiones anteriores se siguen abriendo. Quien ya tenga DirectRig puede actualizar a Pro con descuento (*upgrade*).

## Verificación SHA-256 y Windows SmartScreen

- Cada lanzamiento incluye `SHA256SUMS.txt` y verificación automática SHA-256 integrada dentro del actualizador de ambas aplicaciones (**Ayuda → Buscar actualizaciones**).
- **Aviso de Windows Defender SmartScreen:** el instalador aún no lleva firma Authenticode, así que Windows puede mostrar el aviso *«Windows protegió su PC»*. Verifica el hash SHA-256 con `Get-FileHash <archivo>.exe -Algorithm SHA256` contra `SHA256SUMS.txt` y pulsa **Más información → Ejecutar de todas formas**.
