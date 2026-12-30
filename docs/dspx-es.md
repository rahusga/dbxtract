[DBXtract](es.md) · [English](dspx.md) · [Guía ilustrada](guia.md) · [Investigación](research.md)

# DBXtract 1.7 para DSPX — Beta 1

**Desarrollado por Raúl Hussein · Astrocitas**

DBXtract estima la señal de cada línea de emisión a partir de imágenes tomadas con una cámara a color (OSC) y filtros de doble banda. Con un máster abierto puedes extraer dos líneas. Con tres puedes obtener Hα, OIII, SII y Hβ. DSPX abre cada línea en un documento monocromo Float32 independiente.

[Descargar Beta 1](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) · [Elegir los másteres](#elegir-los-másteres) · [NGC 281](#ngc-281) · [Resolver problemas](#resolver-problemas)

## Instalación

Necesitas DSPX con una licencia o un periodo de prueba activo que permita crear documentos. El script declara Python 3.9 o posterior y DSPX Python Library (DPL) 0.3 o posterior. En **Edición → Preferencias → Scripts**, comprueba que Python y NumPy estén preparados y mantén el modo seguro. DSPX proporciona el módulo `dspx`. Consulta la [configuración de Python](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#setting-up-python).

1. Descarga **DBXtract-DSPX-1.7-beta.1.zip** y **SHA256SUMS.txt** desde los archivos adjuntos de la versión. Los archivos automáticos de código fuente de GitHub contienen la documentación del proyecto. Elige el ZIP de DSPX incluso si ya tienes el script de Siril con el mismo nombre.
2. En Windows abre PowerShell en la carpeta de descarga y ejecuta `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.1.zip`. Compara la huella con la descargada. Si difieren, detente y obtén una copia nueva.
3. Extrae el ZIP completo en una carpeta nueva bajo tu control. Conserva el README, las fuentes, la licencia y los avisos.
4. En **Scripts → Scripts… → Añadir carpeta**, elige **solo la carpeta Script** que acabas de extraer. [DSPX confía en esa carpeta](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#our-own-script-folders), sus subcarpetas y los cambios futuros. Deja fuera las descargas, versiones anteriores y otros scripts.
5. Actualiza el panel y abre **Mis scripts → Script → Narrowband → DBXtract 1.7**. Deja los argumentos vacíos. Para probarlo sin registrar la carpeta, usa **Scripts → Ejecutar archivo de script…** y selecciona `Script/DBXtract.py`. Comprueba el archivo antes de aprobarlo.

## Elegir los másteres

Abre másteres **RGB lineales con el mosaico de Bayer ya interpolado**, todos del mismo sensor. Dales nombres distintos. Si usas varios, regístralos antes sobre la misma cuadrícula de píxeles, también para HO + SH. El mismo tamaño no garantiza el registro.

![Másteres de NGC 281 en DSPX, de izquierda a derecha, HO, SO y SH](../assets/dspx/masters.webp)

*De izquierda a derecha, HO, SO y SH. Asigna cada vista según el filtro empleado.*

| Campo | Filtro | Señal que aporta |
| --- | --- | --- |
| HO | Hα + OIII | Hα y una estimación de OIII |
| SO | SII + OIII | Estimaciones de SII y OIII |
| SH | SII + Hβ | Una estimación de SII y Hβ |

Usa el **formulario normal**, revisa los tres nombres y deja en «Ninguna» los campos que no utilices. Recientes puede omitir el formulario. Una vista nueva podría reutilizar un nombre anterior y una vista ausente podría aparecer como campo vacío. Si tienes dudas, restablece los valores y vuelve a seleccionar los másteres.

### Sensor

**Comprueba siempre Sensor (factory profile).** El perfil inicial es IMX 571. DSPX puede recordar otra elección. Si falta información de la cámara, una selección equivocada podría pasar inadvertida.

Los 17 perfiles de fábrica son IMX 571, IMX 533, IMX 585, IMX 294, IMX 183, IMX 071, IMX 410, IMX 178, IMX 455, IMX 094, IMX 462, IMX 662, IMX 678, IMX 676, IMX 366, IMX 193 y KAF 8300.

Los coeficientes del sensor se calcularon a partir de las curvas de eficiencia cuántica de los fabricantes. La edición manual queda pendiente.

### Integración de líneas compartidas

HO + SO combina OIII. SO + SH combina SII. Con los tres másteres se integran ambas parejas de forma independiente, con el mismo método y referencia SO. Con un solo máster o con HO + SH no hay líneas compartidas.

| Shared line method | Cuándo utilizarlo |
| --- | --- |
| **Adaptive with scaling** | Método inicial. Pruébalo si difieren los niveles o la dispersión de ambas estimaciones. Revisa el fondo y las estrellas. |
| **Weighted by mean** | Da mayor peso a la media más alta. Un fondo brillante puede influir en el resultado. |
| **Average** | Da el mismo peso a las dos estimaciones. Es útil para escalas parecidas. |

## Interpretar los resultados

Revisa la selección y pulsa **Ejecutar** una vez. El mensaje indica las líneas, su procedencia y sus referencias. Lee las advertencias. **Opening pending** indica que las solicitudes ya se enviaron. Cierra el mensaje para que DSPX abra los documentos.

Busca las vistas `DBXtract_HA`, `DBXtract_OIII`, `DBXtract_SII` y `DBXtract_HB` que correspondan. DSPX puede añadir sufijos para evitar nombres duplicados. Usa el estirado de pantalla para examinar los detalles débiles sin alterar los datos lineales. Guarda los resultados que quieras conservar antes de cerrar las vistas. No hay guardado automático ni carpeta intermedia obligatoria. La referencia indica la procedencia de la línea. Las salidas no heredan la solución astrométrica (WCS).

## NGC 281

![Resultados de NGC 281 con IMX 533 y referencia SO para OIII y SII](../assets/dspx/results.png)

*La nebulosa Pacman en DSPX Beta 52. HO carecía de identificación de cámara y SO y SH conservaban etiquetas Bayer después de la interpolación. Al cerrar el mensaje se abrieron las cuatro vistas.*

Se utilizaron tres másteres registrados de **2759 × 2712**, el perfil de fábrica **IMX 533** y **Adaptive with scaling**.

| Línea | Másteres | Referencia | Valores Float32 idénticos |
| --- | --- | --- | ---: |
| Hα | HO | HO | 7 482 408 |
| OIII | HO + SO | SO | 7 482 408 |
| SII | SO + SH | SO | 7 482 408 |
| Hβ | SH | SH | 7 482 408 |

**Los 29 929 632 valores coincidieron bit a bit con Siril Beta 3.** Cero diferencias y cero valores no finitos. Se compararon los planos lineales en el mismo orden de filas, sin tolerancia numérica. Las cabeceras FITS diferían.

![NGC 281 en DSPX con Hα y SII arriba y OIII y Hβ abajo](../assets/dspx/masters_results.webp)

*DSPX muestra Hα y SII en la fila superior y OIII y Hβ en la inferior. El estirado de pantalla permite apreciar las estructuras débiles. La comparación se hizo con los valores lineales originales.*

La coincidencia acredita que ambas implementaciones reprodujeron el mismo resultado para estas entradas y esta configuración. No mide la exactitud física ni establece equivalencia para otros objetos, sensores, métodos, versiones o sistemas operativos.

Se probó en Windows x64, DSPX 1.0.0 Beta 52, DPL 0.3, Python 3.12.15 y NumPy 2.5.4. El único cambio posterior en el script añadió la firma visible del autor. El paquete se comprobó en seco.

## Resolver problemas

| Situación | Comprobación |
| --- | --- |
| Falta una vista o se rechaza una entrada | Abre el formulario y elige másteres RGB UInt16 o Float32 distintos. Las muestras que recibe el script deben ser finitas y estar en [0, 1]. Revisa dimensiones y registro. |
| El sensor no coincide | Una discrepancia reconocida detiene el proceso. Revisa el perfil y la cámara. Si la cámara es desconocida o no consta, compruébala por separado. |
| Aparece información Bayer en RGB | Verifica que ya se interpoló el mosaico. Una etiqueta histórica puede persistir en RGB. No selecciones datos CFA sin interpolar. |
| Memoria insuficiente | Cierra imágenes innecesarias o usa un recorte común menor. La DPL probada permite hasta 64 imágenes propias con 4 GiB en total y 64 entregas con 4 GiB en total por ejecución. Las copias y matrices temporales también ocupan RAM. El pico real puede superar la estimación. |
| Falta una salida tras una interrupción | Cierra el mensaje, revisa el Registro, la licencia y las vistas abiertas antes de repetir. La entrega puede haber sido parcial. |
| Faltan coordenadas | Resuelve astrométricamente el resultado si necesitas WCS. |

## Actualización y retirada

Cierra el script. Para actualizar, verifica y extrae el ZIP nuevo por separado. Quita la carpeta dedicada anterior del panel, añade la nueva carpeta **Script** y actualiza la lista. Para retirar el script, omite la carpeta nueva. Los archivos permanecen en disco. Puedes conservarlos para volver a la versión anterior o eliminar tu copia.

El ZIP incluye fuentes editables, constructor, avisos y licencia GPL-3.0-or-later. Al comunicar un problema, indica versión de DSPX, sistema operativo, sensor, filtros, método y mensaje exacto. Retira las rutas personales y datos privados de las imágenes.
