# PATOLOGÍA · Registro de daños

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para registrar in situ daños, patologías e incidencias en edificios, con fotos, y generar un Word de apoyo para el informe.

**Abrir la app:** https://chocarat.github.io/PATOLOGIA/index.html

## Qué hace
- Recoge los datos generales del informe: expediente, tipo de informe, solicitante, inmueble, objeto de la inspección y documentación.
- Registra cada daño en una **ficha**: localización, tipología, descripción, valoración inicial y fotos.
- Permite marcar las fotos (mano alzada, flecha, círculo, recuadro) y hacer ráfagas de fotos.
- Genera un Word con los datos generales y las fichas, con sus fotografías.
- Muestra una vista previa en pantalla del documento antes de generar el Word.
- Funciona sin conexión una vez instalada. Solo la generación del Word y la vista previa necesitan internet, para cargar las librerías.
- Sincroniza con una carpeta (OneDrive) para trabajar entre móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio.

### Informe y fichas
Un **informe** reúne los datos del encargo. Su tipo determina cómo se ordenan las fichas:
- Edificio en régimen de división horizontal, con zonas comunes y elementos privativos.
- Elemento individual dentro de un edificio (local, vivienda…).
- Elemento individual independiente (vivienda unifamiliar, adosada, edificio completo).
- Otros (espacios libres, solares, obra en ejecución…).

Cada daño es una **ficha**, con estos campos:
- **Situación:** interior, exterior, envolvente o zonas anexas.
- **Localización:** dónde está (vivienda, escalera, pasillo, estancia…).
- **Tipología del daño:** desde una lista que se amplía con las que añadas.
- **Descripción:** texto libre, con dictado.
- **Predictamen:** gravedad (sin gravedad, leve, moderada, grave), marca de actuación urgente y causa probable. Es una valoración inicial tuya, no un dictamen, y sale en la ficha del Word.
- **Fotos** de la ficha.

Los días de visita del informe se rellenan solos con las fechas de las fichas.

### Vista previa
El botón **Vista previa** genera el Word y lo muestra en pantalla, a ancho completo y con zoom, sin guardar ni descargar nada. Está en Inicio, en Datos generales, en la lista de fichas y en la propia ficha (barra inferior, junto a «Hecho»); en todos los casos muestra el informe completo. Antes de generarla se guardan los cambios pendientes, así que refleja lo último escrito. Desde la vista previa se puede cerrar o generar el Word. Es una representación aproximada: el aspecto exacto es el del archivo .docx abierto en Word.

### Carga ligera
La lista de informes es solo un índice. Los datos completos de cada informe se cargan al abrirlo y se guardan por separado. Así la app arranca rápido aunque haya muchas fichas con fotos.

### Fotos
Las fotos se reducen para que la app y el Word no pesen demasiado. Con una carpeta de guardado elegida, los originales a resolución completa se guardan en `Fotos`, con una subcarpeta por expediente. Las fotos de una ráfaga que no se asignan a ninguna ficha se descartan de la app al cerrarla, pero los originales permanecen en la carpeta.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. La app escribe en ella:
- Los Word generados, opcionalmente en una subcarpeta por expediente.
- Los originales de las fotos.
- La copia automática (`pat-autocopia.json`).
- La carpeta `Intercambio`, con un JSON por informe.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de informes | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los informes, fichas y fotos | Copia de seguridad total |
| Intercambio | Un JSON por informe (`pat-….json`) | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
Los datos generales se rellenan cómodamente en el ordenador y las fichas se hacen en el móvil. Con **Sincronizar con la carpeta**, la app lee los JSON de `Intercambio` y trae los informes nuevos o actualizados. El servicio de sincronización de archivos (OneDrive, FolderSync) mueve los JSON entre dispositivos.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.2
- Aviso de uso en «Acerca de».
- Botón «Vista previa» también en la ficha, junto a «Hecho».
- La vista previa guarda antes los cambios pendientes, para reflejar lo último escrito.

### v2.1
- Vista previa en pantalla del documento antes de generar el Word (botones «Vista previa» junto a «Generar Word»).

### v2.0 y anteriores
- Sin documentar.
