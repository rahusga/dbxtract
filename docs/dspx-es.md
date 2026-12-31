[DBXtract](es.md) · [English](dspx.md) · [Guía ilustrada](guia.md) · [Investigación](research.md)

# DBXtract 1.7 para DSPX — Beta 2

**Desarrollado por Raúl Hussein · Astrocitas**

DBXtract estima la señal de cada línea de emisión a partir de imágenes tomadas con una cámara a color (OSC) y filtros de doble banda. Con un máster abierto puedes extraer dos líneas. Con tres puedes obtener Hα, OIII, SII y Hβ. DSPX abre cada línea en un documento monocromo Float32 independiente.

[Descargar Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Actualizar desde Beta 1](#actualizar-desde-beta-1) · [Editor de coeficientes](#editor-de-coeficientes) · [NGC 281](#ngc-281) · [Resolver problemas](#resolver-problemas)

**Novedades de Beta 2.** El formulario nativo de DPL 0.4 permite consultar y editar la respuesta espectral de los 17 sensores. Puedes revisar los cambios antes de extraer las líneas y comprobar en los resultados cuáles se aplicaron. Se conservan las fórmulas de extracción, los perfiles y las escalas de fábrica.

**Para el uso habitual, deja desmarcada la casilla Use custom coefficients.** Comprueba los nombres de los másteres, el sensor y la casilla cada vez que abras el formulario. DSPX puede recordar ediciones anteriores.

## Instalación

- **DSPX 1.0.0 Beta 59** es la primera versión documentada con la tabla y los preajustes necesarios. Utiliza una versión con DSPX Python Library (DPL) 0.4 o posterior y licencia o periodo de prueba activo que permita crear documentos. Si tienes DPL 0.3, utiliza [Beta 1](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) con su [guía original](https://github.com/rahusga/dbxtract/blob/2bd1ed1073e05cefb0f5a8c9065d91b61b087c84/docs/dspx-es.md).
- El script requiere Python 3.9 o posterior y NumPy. Comprueba **Edición → Preferencias → Scripts** y mantén activado el modo seguro. DSPX proporciona el módulo `dspx`. Consulta la [configuración de Python](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#setting-up-python). No necesitas instalar Siril, conectar un asistente de IA ni compilar el script.

1. Descarga **DBXtract-DSPX-1.7-beta.2.zip** y **SHA256SUMS.txt** desde los archivos adjuntos de la versión. Los archivos automáticos de código fuente de GitHub contienen la documentación del proyecto. Elige el ZIP de DSPX incluso si ya tienes el script de Siril con el mismo nombre.
2. En Windows abre PowerShell en la carpeta de descarga y ejecuta `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.2.zip`. Compara la huella con la descargada. Si difieren, detente y obtén una copia nueva.
3. Extrae el ZIP completo en una carpeta nueva bajo tu control. Conserva el README, las fuentes, la licencia y los avisos.
4. En **Scripts → Scripts… → Añadir carpeta**, elige **solo la carpeta Script** que acabas de extraer. [DSPX confía en esa carpeta](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#our-own-script-folders), sus subcarpetas y los cambios futuros. Deja fuera las descargas, versiones anteriores y otros scripts.
5. Actualiza el panel y abre **Mis scripts → Script → Narrowband → DBXtract 1.7 Beta 2**. Deja los argumentos vacíos. Para probarlo sin registrar la carpeta, usa **Scripts → Ejecutar archivo de script…** y selecciona `Script/DBXtract.py`. Comprueba el archivo antes de aprobarlo.

SHA-256 esperado de `Script/DBXtract.py`

`254cc39cc7a2b414332e28b3d6f1571d04080c5b95a8816a5ddfdd5b33e585bf`

### Actualizar desde Beta 1

Cierra el script. Verifica Beta 2 y extrae el ZIP **fuera de la carpeta de confianza anterior**. Conserva la copia de Beta 1 para poder volver a ella. En el panel de scripts, selecciona la carpeta dedicada anterior y quítala con **Remove Folder**. Añade la nueva carpeta **Script**, actualiza la lista y comprueba que el título sea **DBXtract 1.7 Beta 2**. Si ejecutas el archivo directamente, basta con elegir el nuevo. Evita Recientes al cambiar de versión.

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

**Selecciona el sensor antes de editar.** El perfil inicial es IMX 571. DSPX puede recordar otra elección. Si falta información de la cámara, una selección equivocada podría pasar inadvertida.

Los 17 perfiles de fábrica son IMX 571, IMX 533, IMX 585, IMX 294, IMX 183, IMX 071, IMX 410, IMX 178, IMX 455, IMX 094, IMX 462, IMX 662, IMX 678, IMX 676, IMX 366, IMX 193 y KAF 8300.

Los coeficientes del sensor se calcularon a partir de las curvas de eficiencia cuántica de los fabricantes.

### Editor de coeficientes

Despliega **Sensor coefficients** para ver la tabla de 3 × 4. Las filas corresponden a los canales de color y las columnas a las líneas de emisión. Estos son los valores de fábrica de IMX 533.

| Canal | OIII | Hα | SII | Hβ |
| --- | ---: | ---: | ---: | ---: |
| R | 0,04 | **0,80** | 0,71 | 0,04 |
| G | 0,92 | 0,12 | 0,13 | 0,82 |
| B | 0,50 | 0,04 | 0,06 | 0,67 |

**Edita solo si tienes una justificación técnica.** Cambiar una respuesta puede modificar la separación de dos líneas. Por ejemplo, en un máster HO, R/Hα influye tanto en Hα como en OIII. Un número admitido por el formulario puede producir resultados físicamente engañosos. Anota los ajustes que utilices.

1. Elige el sensor. Marca **Use custom coefficients**. Introduce un valor de 0 a 1 con dos decimales como máximo. Utiliza el separador decimal que muestre DSPX y pulsa Tab para salir de la celda.
2. Comprueba qué valores intervienen. HO utiliza las columnas OIII y Hα. SO utiliza OIII y SII. SH utiliza G/OIII, B/OIII y R/Hβ. G/Hβ y B/Hβ son informativos. El resumen indica por separado los cambios que se descartaron por no intervenir en el cálculo.
3. Pulsa **Ejecutar** una vez. Si hay cambios aplicables, comprueba los nombres de las imágenes, el sensor y cada valor anterior y nuevo. Pulsa **Use changes** solo si todo coincide. Cancelar en ese momento detiene la operación antes de leer los píxeles.

**Para usar los valores de fábrica en una ejecución**, desmarca la casilla. La tabla desactivada puede seguir mostrando las ediciones. **Para descartar los cambios**, cambia de sensor y vuelve al tuyo. DPL también documenta que volver a elegir el mismo sensor recarga su perfil. Se restauran las doce celdas y se desactiva la edición. **Restablecer valores predeterminados** reinicia todo el formulario, incluido el sensor inicial IMX 571.

Al reabrir el formulario, DSPX puede recordar el sensor, la casilla y la tabla editada. Si necesitas repetir los ajustes después de reiniciar el programa, guárdalos también por tu cuenta.

### Integración de líneas compartidas

HO + SO combina OIII. SO + SH combina SII. Con los tres másteres se integran ambas parejas de forma independiente, con el mismo método y referencia SO. Con un solo máster o con HO + SH no hay líneas compartidas.

| Shared line method | Cuándo utilizarlo |
| --- | --- |
| **Adaptive with scaling** | Método inicial. Pruébalo si difieren los niveles o la dispersión de ambas estimaciones. Revisa el fondo y las estrellas. |
| **Weighted by mean** | Da mayor peso a la media más alta. Un fondo brillante puede influir en el resultado. |
| **Average** | Da el mismo peso a las dos estimaciones. Es útil para escalas parecidas. |

## Interpretar los resultados

El mensaje indica las líneas, su procedencia y sus referencias. Lee las advertencias. **Opening pending** indica que las solicitudes ya se enviaron. Cierra el mensaje para que DSPX abra los documentos.

Busca las vistas `DBXtract_HA`, `DBXtract_OIII`, `DBXtract_SII` y `DBXtract_HB` que correspondan. DSPX puede añadir sufijos para evitar nombres duplicados. Usa el estirado de pantalla para examinar los detalles débiles sin alterar los datos lineales. Guarda los resultados que quieras conservar antes de cerrar las vistas. No hay guardado automático ni carpeta intermedia obligatoria. La referencia indica la procedencia de la línea. Las salidas no heredan la solución astrométrica (WCS).

![Beta 2 indica el cambio de R/Hα para un único máster HO](../assets/dspx/custom-results.png)

*Ejemplo de lectura del resumen. El cambio de 0,80 a 0,78 ilustra cómo comprobar el valor aplicado. El aviso indica que faltan datos de la cámara.*

Cada salida recoge los cambios aplicados en el conjunto de la ejecución en los metadatos FITS `HISTORY`. Por ejemplo, `r2=0.78` identifica el canal rojo y la columna 2 (Hα). Las columnas se numeran del 1 al 4 en el orden de la tabla. Este registro es independiente del historial de deshacer de la vista.

## NGC 281

![Resultados de NGC 281 con IMX 533 y referencia SO para OIII y SII](../assets/dspx/results.png)

*Ejecución anterior de fábrica en DSPX Beta 52. HO carecía de identificación de cámara y SO y SH conservaban etiquetas Bayer después de la interpolación. Al cerrar el mensaje se abrieron las cuatro vistas.*

Se utilizaron tres másteres registrados de **2759 × 2712**, el perfil de fábrica **IMX 533** y **Adaptive with scaling**.

| Línea | Másteres | Referencia | Valores Float32 idénticos |
| --- | --- | --- | ---: |
| Hα | HO | HO | 7 482 408 |
| OIII | HO + SO | SO | 7 482 408 |
| SII | SO + SH | SO | 7 482 408 |
| Hβ | SH | SH | 7 482 408 |

**Los 29 929 632 valores Float32 coincidieron bit a bit con los resultados anteriores de DSPX.** Esos planos ya habían coincidido con Siril Beta 3. Todas las muestras eran finitas. Se compararon los planos lineales en el mismo orden de filas. Las cabeceras FITS pueden diferir.

![NGC 281 en DSPX con Hα y SII arriba y OIII y Hβ abajo](../assets/dspx/masters_results.webp)

*DSPX muestra Hα y SII en la fila superior y OIII y Hβ en la inferior. El estirado de pantalla permite apreciar las estructuras débiles. La comparación se hizo con los valores lineales originales.*

### Alcance de las pruebas

Beta 2 se probó en Windows con DSPX 1.0.0 Beta 59, DPL 0.4 y modo seguro. Además de la comparación de fábrica anterior, se comprobó que un único cambio de R/Hα con IMX 533 sobre un máster HO sintético produjo los valores previstos de Hα y OIII. Estas comprobaciones se limitan a esas configuraciones. No acreditan la exactitud física ni validan otros sensores, ediciones, combinaciones de entradas, métodos, versiones del anfitrión o sistemas operativos.

## Resolver problemas

| Situación | Comprobación |
| --- | --- |
| Nombre o edición inesperados | Cancela la confirmación. Abre el formulario normal y vuelve a elegir los másteres y el sensor. |
| Divisor no válido | Los valores elegidos son incompatibles. Recupera el perfil de fábrica y revisa los cambios. |
| Falta una vista o se rechaza una entrada | Abre el formulario y elige másteres RGB UInt16 o Float32 distintos. Las muestras que recibe el script deben ser finitas y estar en [0, 1]. Revisa dimensiones y registro. |
| El sensor no coincide | Una discrepancia reconocida detiene el proceso. Revisa el perfil y la cámara. Si la cámara es desconocida o no consta, compruébala por separado. |
| Aparece información Bayer en RGB | Verifica que ya se interpoló el mosaico. Una etiqueta histórica puede persistir en RGB. No selecciones datos CFA sin interpolar. |
| Memoria insuficiente | Cierra imágenes innecesarias o usa un recorte común menor. La DPL probada permite hasta 64 imágenes propias con 4 GiB en total y 64 entregas con 4 GiB en total por ejecución. Las copias y matrices temporales también ocupan RAM. El pico real puede superar la estimación. |
| Falta una salida tras una interrupción | Cierra el mensaje, revisa el Registro, la licencia y las vistas abiertas antes de repetir. La entrega puede haber sido parcial. |
| Faltan coordenadas | Resuelve astrométricamente el resultado si necesitas WCS. |

## Volver a Beta 1 o retirar el script

Cierra el script. Quita la carpeta dedicada del panel y actualiza la lista. Los archivos permanecen en disco. Para volver a Beta 1, añade su carpeta **Script** y actualiza la lista. Una ejecución directa no requiere quitar carpetas. Pueden conservarse entradas de Recientes y aprobaciones.

El ZIP incluye fuentes editables, constructor, avisos y licencia GPL-3.0-or-later. Al comunicar un problema, indica versión de DSPX, sistema operativo, sensor, celdas editadas, filtros, método y mensaje exacto. Retira las rutas personales y datos privados de las imágenes.
