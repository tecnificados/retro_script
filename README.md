# Retro portable para Windows

Este repositorio prepara una instalación portable de **ES-DE**, **DOSBox Staging** y **ScummVM** para organizar y jugar a juegos DOS y aventuras compatibles desde Windows. El proceso se ejecuta desde un `.bat`, descarga los componentes que faltan, conserva las descargas en una caché local, extrae los paquetes una sola vez, crea los lanzadores y guarda un registro.

## Inicio rápido

1. Descarga o clona este repositorio en una carpeta local de Windows.
2. Ejecuta `setup.bat`. El setup puede tardar mientras descarga ES-DE, DOSBox y los juegos configurados.
3. Cuando termine sin errores, ejecuta `run.bat` para abrir ES-DE.
4. En ES-DE, selecciona un juego y pulsa Intro. Los lanzadores incluidos ejecutan DOSBox a pantalla completa. Break Machine usa un perfil propio de 6000 ciclos de CPU; Extreme Pinball estira la imagen para ocupar también los lados de una pantalla panorámica, lo que puede deformar un poco sus proporciones.

Para volver a configurar, vuelve a ejecutar `setup.bat`. Los ZIP válidos de `.setup-cache` se reutilizan. Para borrar la caché y la instalación descargada o extraída y empezar de cero, ejecuta `clean.bat`; conserva los scripts, la documentación, `extra_games.csv` y `metadata_sources.csv`.

## Juegos incluidos inicialmente

El setup ofrece estos juegos fijos; los paquetes de juego se omiten individualmente si no se pueden descargar o no contienen un ejecutable reconocido:

| Juego | Tipo de versión | Año | Portal de descarga |
| --- | --- | --- | --- |
| Break Machine | Shareware; el paquete configurado es la edición freeware v1.4 | 1995 | [Internet Archive](https://archive.org/download/break-machine-freeware-v14/break-machine-freeware-v14.zip) |
| Extreme Pinball | Demo | 1995 | [DOSGames.com](https://dosgames.com/files/DOSBOX_EXTREMEPINBALL.ZIP) |
| DOOM | Shareware | 1993 | [DOSGames.com](https://dosgames.com/files/DOSBOX_DOOM.ZIP) |
| Prince of Persia | Demo jugable | 1990 | [DOSGames.com](https://dosgames.com/files/pop1.zip) |
| Hexxagon | Shareware | 1993 | [DOSGames.com](https://dosgames.com/files/hexx.zip) |
| One Must Fall 2097 | Freeware, versión completa | 1994 | [DOSGames.com](https://dosgames.com/files/omf2097.zip) |
| Jazz Jackrabbit | Shareware 1.1 | 1994 | [DOS Games Archive](https://image.dosgamesarchive.com/games/jazz.zip) |
| The Lost Vikings | Demo | 1993 | [DOSGames.com](https://dosgames.com/files/vikings.zip) |
| Worms Reinforcements | Demo | 1995 | [Internet Archive](https://archive.org/download/worms_202611/WORMS.zip) |

## ScummVM y aventuras freeware

El setup descarga [ScummVM](https://www.scummvm.org/en/downloads/) en versión portable dentro de `ES-DE\Emulators\scummvm`, la ruta que detecta ES-DE en Windows, y usa el sistema ScummVM ya incluido. Los subtítulos quedan activados globalmente y también se fuerzan en cada lanzamiento desde ES-DE. Cada aventura tiene su propia carpeta bajo `ES-DE\ES-DE\ROMs\scummvm`; sus archivos de datos y su descriptor `.scummvm` quedan juntos dentro de ella, sin mezclar archivos de juegos distintos. La carpeta enlaza directamente con su juego para que se lance con una sola selección, sin navegar dentro y volver a seleccionar el mismo título. El setup aplana la carpeta interna del ZIP para que no haya una extracción duplicada.

| Juego | Tipo | Año | Portal y paquete |
| --- | --- | --- | --- |
| Beneath a Steel Sky | Freeware, edición CD 1.2 con voces en inglés y subtítulos en castellano | 1994 | [ScummVM](https://downloads.scummvm.org/frs/extras/Beneath%20a%20Steel%20Sky/bass-cd-1.2.zip) |
| Dráscula: The Vampire Strikes Back | Freeware; base en inglés, complemento de idiomas que incluye español y música en MP3 | 1996 | [ScummVM, base](https://downloads.scummvm.org/frs/extras/Drascula_%20The%20Vampire%20Strikes%20Back/drascula-1.0.zip), [complemento de idiomas](https://downloads.scummvm.org/frs/extras/Drascula_%20The%20Vampire%20Strikes%20Back/drascula-int-1.0.zip) y [complemento musical MP3](https://downloads.scummvm.org/frs/extras/Drascula_%20The%20Vampire%20Strikes%20Back/drascula-audio-mp3-2.0.zip) |
| Lure of the Temptress | Freeware, edición española | 1992 | [ScummVM](https://downloads.scummvm.org/frs/extras/Lure%20of%20the%20Temptress/lure-es-1.1.zip) |
| Maniac Mansion Deluxe | Freeware, remake hecho por fans; incluye traducción al español y los datos para ScummVM/AGS | 2004 | [Internet Archive](https://archive.org/download/mmd_20240815/MMD.zip) |

ScummVM y sus juegos se intentan instalar por separado de los paquetes DOS. Si falla la descarga o extracción de un juego, se registra el aviso y se continúa con el resto. Las imágenes y páginas fuente de estas fichas están en [`metadata_sources.csv`](metadata_sources.csv). El paquete de Dráscula indicado por el usuario es un complemento de idiomas; el setup añade además la versión freeware base y el complemento oficial de música MP3, extrayendo las pistas en la subcarpeta `audio` del juego. Maniac Mansion Deluxe es un remake freeware de fans compatible con el motor AGS de ScummVM; el setup incluye sus datos y solo crea la entrada de juego si encuentra `Maniac.exe`.

Las categorías describen el paquete incluido o su distribución; no reemplazan los términos de licencia de sus titulares. Si algún titular o representante se pone en contacto conmigo para señalar una irregularidad, retiraré cuanto antes el material afectado del proyecto y de sus descargas.

## Añadir juegos

Los juegos adicionales se declaran en [`extra_games.csv`](extra_games.csv), en UTF-8 y separado por punto y coma. El encabezado es:

```csv
Title;DownloadUrl;Executable;Year
```

Cada fila requiere título, URL directa a un ZIP y uno o más ejecutables incluidos en el ZIP. `Executable` admite un nombre como `TET.EXE`, una ruta relativa como `BIN\JUEGO.EXE` o varios comandos separados por comas, por ejemplo `INSTALL.EXE, JUEGO.EXE`; se ejecutan en ese orden dentro de la misma sesión de DOSBox. No se permiten rutas absolutas ni segmentos `..`. Si un nombre sin ruta aparece más de una vez en el ZIP, hay que indicar su ruta relativa. El año es opcional y se usa en el nombre mostrado y en los metadatos locales de ES-DE. Ejemplo actual:

```csv
Tet42;https://archive.org/download/Tet42SW1989EduardKappelA.BanzhafStrategyPuzzle/Tet42.zip;SETUP.EXE,TET.EXE;1989
```

El setup procesa todas las filas con la misma lógica: descarga el ZIP en `.setup-cache\extra-<slug>.zip`, lo descomprime en su carpeta `Games\Extras\<slug>` y genera un lanzador en ES-DE. El lanzador monta la carpeta raíz del juego en DOSBox y ejecuta los archivos declarados en `Executable` en orden, manteniendo disponibles los demás archivos y subcarpetas del ZIP. Si falla la descarga, extracción o detección de cualquiera de los ejecutables, el setup omite ese juego, lo registra como aviso y sigue con los demás. No hay reglas especiales por juego para las filas del CSV. El año queda como metadato local; el scraping depende del proveedor que tengas configurado en ES-DE. Jazz Jackrabbit es un juego fijo del setup y conserva su configuración de sonido de primera ejecución.

El setup prepara los metadatos de DOS a partir de las páginas indicadas en [`metadata_sources.csv`](metadata_sources.csv). Descarga la descripción en inglés y traduce un extracto al castellano con MyMemory, un servicio gratuito con cuota diaria. Guarda la traducción en el `gamelist.xml` de ES-DE. Si falla la traducción, conserva la descripción que ya hubiera, registra un aviso en `setup.log` y continúa preparando la captura.

Para un juego extra, añade el nombre exacto del `.bat` generado, la página en inglés y, opcionalmente, una URL directa de imagen. El setup usa esa URL o busca una imagen Open Graph o Twitter en la página. Conserva las imágenes en `.setup-cache\metadata-images`, convierte los GIF a PNG y prepara los metadatos y las capturas en `.setup-cache\metadata-staging` antes de copiarlos a ES-DE. El título y el año proceden del catálogo local.

Después de editar el CSV, ejecuta `setup.bat` otra vez.

## Registro y solución de problemas

- `setup.log`: registro acumulado de descargas y configuración, escrito en UTF-8.
- `ES-DE\ES-DE\logs\es_log.txt`: registro de ES-DE; se activa con `--debug`.
- Cada juego extra tiene además un registro de lanzamiento junto a sus lanzadores.

Si una descarga falla, revisa la URL, la conexión y el error concreto en `setup.log`. Los errores DNS pueden depender del entorno o la red desde la que se ejecuta el setup. Al reintentar, los paquetes completos ya guardados en caché no se descargan de nuevo. Una descarga parcial `.part` se valida antes de reutilizarse.

Si el ZIP se descargó pero no se configuró, revisa que cada nombre o ruta de `Executable` coincida con un archivo del ZIP. Si un archivo está en una subcarpeta, especifica la ruta relativa. El setup valida y ejecuta solo los archivos que declares, en el orden indicado.

## Archivos y estado del proyecto

- [Estado técnico y catálogo](docs/estado-del-proyecto.md)
- [Flujo del setup, caché y CSV](docs/flujo-setup.md)
- [Guía para retomar el proyecto](docs/retomar-proyecto.md)
- [Fuentes de metadatos iniciales](metadata_sources.csv)

ES-DE se navega con teclado o mando; la versión usada no ofrece navegación nativa con ratón. Los binarios descargados, juegos extraídos, ES-DE, DOSBox y logs están excluidos de Git mediante `.gitignore`. Se versionan los scripts, `extra_games.csv` y esta documentación. El usuario realiza sus propios commits.

## Licencias

El setup descarga componentes y juegos de terceros desde los portales enlazados en el catálogo. Las etiquetas freeware, demo y shareware identifican el tipo de paquete que se seleccionó; no sustituyen la licencia de cada titular. Si algún titular o representante se pone en contacto conmigo para señalar una irregularidad, retiraré cuanto antes el material afectado del proyecto y de sus descargas. Consulta `LICENSE` para la licencia del contenido propio del repositorio y verifica los términos de cada descarga antes de redistribuirla.

## Monitor diario de URL

El flujo **Verificar URL de Retro Script** se programa a las 06:17 UTC cada día (07:17 en invierno y 08:17 en verano en la España peninsular). En GitHub también puedes lanzarlo desde **Actions → Verificar URL de Retro Script → Run workflow** cuando el flujo esté en la rama predeterminada. El repositorio debe tener Actions e Issues habilitados y permitir escritura en incidencias al token del flujo.

El subproyecto Java descubre los archivos PowerShell del repositorio con Git y extrae las URL HTTP(S) entre comillas. Resuelve las variables de versión de las cadenas con comillas dobles y sigue los catálogos CSV referenciados mediante `Join-Path $Root` o `Join-Path $PSScriptRoot`. Así incorpora las descargas, fichas e imágenes que utiliza el instalador. Para MyMemory sustituye el texto variable por una frase de prueba y valida la traducción recibida. Si una ficha de Windows carece de imagen configurada, comprueba la imagen indicada en sus metadatos HTML. Para ZIP e imágenes lee los primeros 12 bytes, lo que permite detectar páginas de error sin descargar paquetes enteros.

Cada comprobación fallida se reintenta una vez. Si persiste algún fallo, el flujo queda en rojo y crea una incidencia con el recurso, la URL, el error y el enlace a la ejecución. Los fallos posteriores actualizan la misma incidencia abierta. Una ejecución satisfactoria la cierra automáticamente.

Desde la raíz del repositorio, con Git, JDK 21 o superior y Maven, puedes inspeccionar el inventario y ejecutar las comprobaciones:

```sh
mvn -f tools/url-check/pom.xml compile exec:java "-Dexec.args=--list"
mvn -f tools/url-check/pom.xml compile exec:java "-Dexec.args=--report informe.md"
```

El inventario indica el archivo y la línea de cada enlace de PowerShell, o la fila identificada por el juego en los CSV. Una variable de URL sin resolver produce un error de extracción.

## Autoría

Juan Carlos Ballesteros Hermida — Tecnificados — [www.tecnificados.com](https://www.tecnificados.com)
