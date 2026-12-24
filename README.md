<p align="center">
  <img src="rigpulse.png" width="96" alt="Logo de RigPulse" />
</p>

<h1 align="center">RigPulse</h1>

<p align="center">
  Temperaturas, salud de discos, limpieza, antivirus y seguridad, modo rendimiento y modo gaming para Windows 10/11, en una sola ventana.<br/>
  Gratis. Sin anuncios. No envía tus datos a ningún sitio.
</p>

<p align="center">
  <a href="https://github.com/HectorGabrielhg/RigPulse/releases/latest"><b>Descargar la última versión</b></a>
</p>

---

## Qué hace

| Sección | |
|---|---|
| **Panel** | Uso de CPU, RAM, GPU y disco en tiempo real, temperaturas y espacio de cada unidad, con su tipo (HDD, SSD o M.2). Las unidades que conectas o quitas aparecen y desaparecen solas. |
| **Recomendaciones** | Revisa temperaturas, RAM, discos, archivos basura y programas de inicio, y te dice qué conviene hacer. Tú eliges qué se aplica. |
| **Programas de inicio** | Lo que arranca con Windows. Puedes desactivarlo y volver a activarlo (no desinstala nada). |
| **Salud de discos** | SMART leído directamente del disco (NVMe, SATA y SSD en cajas USB): vida útil restante, horas, datos escritos, temperatura, sectores dañados, registro de errores del propio disco y la tabla completa de atributos. Estado **Bueno / No ideal / Precaución / Malo**: «No ideal» avisa de un disco sin sectores dañados que ya no está como nuevo. **Autoprueba** interna del disco y **test de superficie** que mide el tiempo de lectura de cada zona y vuelve a probar las zonas lentas. |
| **Temperaturas** | Historial de CPU, gráfica y disco por días o semanas, y comparación de este mes con el anterior con un uso parecido, para ver si tu PC se calienta más que antes. |
| **Almacenamiento** | Qué carpetas y archivos ocupan más (con barras de porcentaje), y cachés de navegadores y programas. Analiza un disco varias veces más rápido que la consola. En los **archivos más grandes** te dice qué es cada uno y si conviene borrarlo, y puedes enviarlos a la Papelera tras confirmar (los del sistema y de programas no se pueden marcar). |
| **Limpieza** | Temporales, cachés, miniaturas, shaders, logs, Windows Update y papelera, con vista previa antes de borrar. Tú eliges: enviar a la Papelera (recuperable) o borrar directamente, que libera el espacio al momento. |
| **Archivos duplicados** | Encuentra archivos con el mismo contenido, aunque tengan otro nombre. Tú eliges qué copia se queda; las demás van siempre a la Papelera. |
| **Memoria RAM** | Procesos que más consumen, con su porcentaje de la RAM, y liberación de memoria. |
| **Modo rendimiento** | Para trabajar con programas pesados: máximo rendimiento de energía, menos efectos visuales y más prioridad para la app que usas. Se puede activar solo al abrir los programas que elijas. Al desactivarlo todo vuelve a como estaba. |
| **Modo gaming** | Alto rendimiento y prioridad al juego, manual o automático al abrir un juego; las apps en segundo plano le ceden CPU, memoria y disco. Resumen de cada partida (FPS, 1 % low, temperaturas y qué apps molestaron) y una revisión del PC para juegos. **Perfiles por juego**, con los juegos de Steam, Epic, Riot, Xbox, GOG, EA, Ubisoft y Battle.net detectados solos, y una **recomendación** de perfil y de gráficos sacada de tus partidas. |
| **Mini panel** | Ventana pequeña siempre encima con temperaturas, uso, FPS y ping mientras juegas. Si un juego en pantalla completa exclusiva lo tapa, te dice por qué y cómo arreglarlo (sin meterse en el juego). |
| **Antivirus y seguridad** | Vigila en tiempo real Descargas, Escritorio y cada memoria USB, con el motor de Microsoft Defender y reglas propias (doble extensión, programas disfrazados de documento, `.zip` sospechosos, `autorun.inf`…). Avisa si un programa nuevo se pone a arrancar con Windows o si muchos documentos cambian de golpe, revisa las protecciones de Windows y busca archivos sospechosos. Tú decides: cuarentena, ignorar o marcar como de confianza. También puedes detener un análisis de Defender y elegir cuánta CPU usa. Complementa a Defender, no lo sustituye. |
| **Controladores** | Busca los que le faltan a tu PC y los que tienen uno más nuevo, y descarga e instala los que ofrece Windows Update, siempre con tu confirmación. Marca los muy antiguos y, para lo que Windows Update no tiene, abre la web de NVIDIA, AMD, Intel o tu placa base, o el catálogo de Microsoft. |
| **Ficha del PC** | Placa base, procesador, gráfica, RAM y discos, para copiar en un foro o guardar en un **PDF** listo para imprimir o enviar. Sin números de serie ni tu nombre. |
| **Privacidad** | Ajustes de telemetría de Windows, uno por uno y con opción de deshacer. |
| **Respaldo** | Copias de carpetas o discos a otro disco, incrementales, con vista previa, velocidad y tiempo restante. Motor de copia propio, más rápido que Robocopy. Guarda las **versiones anteriores** de lo que cambia o se quita, **verifica** cada copia, se puede **programar** (cada día, cada semana o al conectar el disco) y **restaurar** archivos por fecha. |
| **Actualizaciones** | Avisa cuando hay una versión nueva de RigPulse y la instala con un clic, comprobando antes su huella SHA-256. Nunca se instala sola. |
| **Ajustes** | Tema (ocho, entre ellos Blanco y Negro), mini panel, limpieza programada y qué páginas ver en el menú de la izquierda (si quitas «Antivirus y seguridad», también se apaga su vigilancia). |

## Instalación

Hay dos versiones, con las mismas funciones. Descárgalas desde [Releases](https://github.com/HectorGabrielhg/RigPulse/releases/latest):

| | Completa (recomendada) | Portable |
|---|---|---|
| Archivo | `RigPulse-Setup-x.y.z.exe` | `RigPulse-Portable-x.y.z.zip` |
| Cómo se usa | Ábrelo y sigue los pasos. Se instala solo para tu usuario, sin pedir administrador | Descomprime el .zip y abre `RigPulse.exe`. Funciona también desde un USB |
| Menú Inicio y escritorio | ✔ | ✘ |
| Arrancar con Windows y limpieza programada | ✔ | ✘ |
| Dónde guarda tus ajustes | `%LOCALAPPDATA%\PCOptimizer` | Carpeta `Datos`, junto a `RigPulse.exe` |
| Cómo se quita | *Ajustes → Desinstalar RigPulse* o *Configuración → Aplicaciones* | *Ajustes → Desinstalar RigPulse* o borrando su carpeta |

Requisitos: Windows 10 u 11 de 64 bits. No necesitas instalar Python ni nada más.

### "Windows protegió su PC"

Al abrir el instalador, Windows SmartScreen puede mostrar ese aviso. Sale con casi todos los programas nuevos que no tienen un certificado de firma de pago; no significa que se haya detectado nada. Para seguir: **Más información → Ejecutar de todas formas**.

Si quieres comprobar que el archivo es el original, compara su huella SHA-256 con la que aparece en la página de cada versión:

```powershell
Get-FileHash .\RigPulse-Setup-2.10.1.exe -Algorithm SHA256
```

Descárgalo solo desde esta página. Si lo encuentras en otro sitio, no es oficial.

### Análisis en VirusTotal

El instalador de la versión 2.10.1 se analizó el 24 de diciembre de 2026: **0 detecciones de 69 antivirus**. [Ver el informe completo](https://www.virustotal.com/gui/file/289a1c9015b12973faadb10c15a197cf738fa267b0c6be7a56fd626729b22478).

## Permisos de administrador

RigPulse funciona sin administrador. Con administrador se desbloquean la temperatura de la CPU y la placa base, los datos completos de salud de los discos SATA y USB (Windows solo deja leerlos así, aunque el disco vaya dentro del PC; los NVMe internos se leen sin permisos), la limpieza de carpetas del sistema y la medición de FPS. Instalar un controlador pide ese permiso en el momento. La primera vez que lo abres te pregunta si quieres que arranque así.

## Privacidad

RigPulse no envía datos personales ni de uso a ningún servidor. Solo se conecta a internet una vez por semana para ver si hay versiones nuevas de RigPulse (en esta página de GitHub) y de los componentes de sensores, sin enviar nada tuyo (las dos comprobaciones se pueden desactivar en Ajustes), y cuando tú lo pides. Tu configuración se guarda en `%LOCALAPPDATA%\PCOptimizer` (la versión portable, en su carpeta `Datos`).

## Errores y sugerencias

Abre un [issue](https://github.com/HectorGabrielhg/RigPulse/issues) contando qué pasó, tu versión de Windows y, si puedes, una captura.

## Licencia

RigPulse es **freeware**: gratis para uso personal, con el código cerrado. Puedes compartir el enlace a esta página, pero no redistribuir el instalador ni la versión portable en otros sitios. Las condiciones completas están en [LICENSE](LICENSE).

Incluye componentes de código abierto (Qt y PySide6 bajo LGPL v3, LibreHardwareMonitor, PresentMon, psutil y otros), que mantienen sus propias licencias. La lista completa va con la app, en la carpeta `licenses`, y también en [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 Héctor Gabriel
