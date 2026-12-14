<p align="center">
  <img src="rigpulse.png" width="96" alt="Logo de RigPulse" />
</p>

<h1 align="center">RigPulse</h1>

<p align="center">
  Temperaturas, salud de discos, limpieza y modo gaming para Windows 10/11, en una sola ventana.<br/>
  Gratis. Sin anuncios. No envía tus datos a ningún sitio.
</p>

<p align="center">
  <a href="https://github.com/HectorGabrielhg/RigPulse/releases/latest"><b>Descargar la última versión</b></a>
</p>

---

## Qué hace

| Sección | |
|---|---|
| **Panel** | Uso de CPU, RAM, GPU y disco en tiempo real, temperaturas y espacio de cada unidad. |
| **Recomendaciones** | Revisa temperaturas, RAM, discos, archivos basura y programas de inicio, y te dice qué conviene hacer. Tú eliges qué se aplica. |
| **Programas de inicio** | Lo que arranca con Windows. Puedes desactivarlo y volver a activarlo (no desinstala nada). |
| **Salud de discos** | Estado SMART, vida útil restante, horas encendido, datos escritos, temperatura y errores. |
| **Almacenamiento** | Qué carpetas y archivos ocupan más, y cachés de navegadores y programas. |
| **Limpieza** | Temporales, cachés, miniaturas, shaders, logs, Windows Update y papelera, con vista previa antes de borrar. |
| **Memoria RAM** | Procesos que más consumen y liberación de memoria. |
| **Modo gaming** | Alto rendimiento y prioridad al juego, manual o automático al abrir un juego. |
| **Mini panel** | Ventana pequeña siempre encima con temperaturas, uso y FPS mientras juegas. |
| **Seguridad** | Análisis con Microsoft Defender y cuarentena de archivos sospechosos. |
| **Privacidad** | Ajustes de telemetría de Windows, uno por uno y con opción de deshacer. |
| **Respaldo** | Copias de carpetas o discos a otro disco, incrementales y con vista previa. |

## Instalación

1. Descarga `RigPulse-Setup-x.y.z.exe` desde [Releases](https://github.com/HectorGabrielhg/RigPulse/releases/latest).
2. Ábrelo y sigue los pasos. Se instala solo para tu usuario y no pide permisos de administrador para instalarse.

Requisitos: Windows 10 u 11 de 64 bits. No necesitas instalar Python ni nada más.

Se desinstala desde *Configuración → Aplicaciones*, como cualquier otro programa.

### "Windows protegió su PC"

Al abrir el instalador, Windows SmartScreen puede mostrar ese aviso. Sale con casi todos los programas nuevos que no tienen un certificado de firma de pago; no significa que se haya detectado nada. Para seguir: **Más información → Ejecutar de todas formas**.

Si quieres comprobar que el archivo es el original, compara su huella SHA-256 con la que aparece en la página de cada versión:

```powershell
Get-FileHash .\RigPulse-Setup-2.0.0.exe -Algorithm SHA256
```

Descárgalo solo desde esta página. Si lo encuentras en otro sitio, no es oficial.

## Permisos de administrador

RigPulse funciona sin administrador. Con administrador se desbloquean la temperatura de la CPU y la placa base, los datos completos de salud de los discos, la limpieza de carpetas del sistema y la medición de FPS. La primera vez que lo abres te pregunta si quieres que arranque así.

## Privacidad

RigPulse no envía datos personales ni de uso a ningún servidor. Solo se conecta a internet una vez por semana para ver si hay versiones nuevas de los componentes de sensores (se puede desactivar en Ajustes) y cuando tú lo pides. Tu configuración se guarda en `%LOCALAPPDATA%\PCOptimizer`.

## Errores y sugerencias

Abre un [issue](https://github.com/HectorGabrielhg/RigPulse/issues) contando qué pasó, tu versión de Windows y, si puedes, una captura.

## Licencia

RigPulse es **freeware**: gratis para uso personal, con el código cerrado. Puedes compartir el enlace a esta página, pero no redistribuir el instalador en otros sitios. Las condiciones completas están en [LICENSE](LICENSE).

Incluye componentes de código abierto (Qt y PySide6 bajo LGPL v3, LibreHardwareMonitor, PresentMon, psutil y otros), que mantienen sus propias licencias. La lista completa va con la app, en la carpeta `licenses`, y también en [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 Héctor Gabriel
