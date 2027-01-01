[DBXtract](es.md) · [English](dspx.md) · [Guía ilustrada](guia.md) · [Investigación](research.md)

# DBXtract 1.7 para DSPX — Beta 3

**Desarrollado por Raúl Hussein · Astrocitas**

Extrae hasta cuatro líneas de emisión a partir de uno, dos o tres másteres de doble banda tomados con una cámara a color (OSC). DSPX abre un documento monocromo Float32 por línea. **Guarda las imágenes que quieras conservar.**

[Instalación](#instalación) · [Actualizar desde Beta 2](#actualizar-desde-beta-2) · [Reutilizar ajustes](#reutilizar-ajustes) · [Editor de coeficientes](#editor-de-coeficientes) · [Astrometría](#astrometría) · [NGC 281](#ngc-281)

[Descargar Beta 3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.3) · [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Guía de Beta 2](https://github.com/rahusga/dbxtract/blob/dspx-v1.7-beta.2/docs/dspx-es.md) · [Beta 1 · DPL 0.3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1)

## Novedades de Beta 3

DBXtract incorpora ayuda en el formulario, mensajes de ejecución en español e inglés, un resumen breve y un Registro técnico más compacto. Una discrepancia simple de cámara permite continuar con el perfil elegido. Cada línea puede heredar una solución astrométrica si supera los controles. **Se conservan el algoritmo de extracción, los 17 perfiles y las escalas de fábrica de Beta 2.**

## Instalación

**Versión probada y recomendada** — DSPX 1.0.0 Beta 61 en Windows, DPL 0.5 y modo seguro. El script declara Python ≥ 3.9 y DSPX Python Library (DPL) ≥ 0.4. Requiere NumPy y licencia o prueba activa que permita crear documentos. Beta 3 no se ha ensayado en DPL 0.4. La validación de la selección mínima en el formulario y la copia de la solución requieren funciones de DPL 0.5.

1. Descarga **DBXtract-DSPX-1.7-beta.3.zip** y **SHA256SUMS.txt** desde los adjuntos de la versión. Los archivos automáticos «Source code» contienen el sitio de documentación.
2. En la carpeta de descarga, ejecuta `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.3.zip` en PowerShell. Compara los 64 caracteres con el fichero de sumas. Si difieren, detente.
3. Extrae el ZIP completo en una carpeta nueva fuera de las carpetas de confianza. En **Edición → Preferencias → Scripts**, comprueba Python y NumPy. Mantén activado el modo seguro.
4. Abre **Scripts → Ejecutar archivo de script…** y elige `Script/DBXtract.py` sin argumentos. Comprueba el título **DBXtract 1.7 Beta 3**. Si DSPX pide aprobación, verifica la huella SHA-256 del script antes de aceptarla.

`8bc58731fea23543421b1d5dfca9af8883b24ecc5d0c62c0b86d0feeb3bd4de1`

### Actualizar desde Beta 2

Cierra Beta 2 y sigue los pasos de instalación sin sobrescribirla. Si abres el archivo directamente, selecciona el nuevo. Evita **Scripts recientes** al cambiar de versión o revisar parámetros. Puede repetir una ejecución sin mostrar el formulario.

Si registraste una carpeta dedicada, quita su entrada del panel **Scripts → Scripts…**, añade únicamente la carpeta **Script** nueva y actualiza la lista. DSPX confía también en sus subcarpetas y cambios futuros. Para volver a [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2), intercambia las carpetas o abre el archivo anterior directamente.

## Primera extracción

Abre vistas RGB lineales, ya desmatriciadas, UInt16 o Float32, del mismo sensor. Comprueba que las muestras sean finitas y estén entre 0 y 1 al llegar al script. **Registra los másteres en la misma cuadrícula de píxeles** antes de combinarlos. Igual tamaño no garantiza alineación. Usa nombres cortos y distintos.

| Selector | Filtro | Líneas |
| --- | --- | --- |
| HO | Hα + OIII | Hα y OIII |
| SO | SII + OIII | SII y OIII |
| SH | SII + Hβ | SII y Hβ |

![Másteres de NGC 281 en DSPX, de izquierda a derecha, HO, SO y SH](../assets/dspx/masters.webp)

1. Asigna cada máster a su filtro. Deja en **Ninguna** los campos sin usar. Con HO solo obtendrás Hα y OIII.
2. Revisa **Sensor**. El valor inicial es IMX 571. Para usar valores de fábrica, deja **Use custom coefficients** desmarcada.
3. En **Shared line method**, empieza con **Adaptive with scaling**. **Weighted by mean** da más peso a la media más alta y **Average** da el mismo peso a ambas estimaciones.
4. Pulsa **Ejecutar**. Lee el resumen y ciérralo para que DSPX abra los resultados. Guarda cada vista que necesites. DSPX puede añadir sufijos a los nombres.

HO + SO integra OIII. SO + SH integra SII. Con los tres másteres, ambas integraciones usan SO como referencia. HO + SH da las cuatro líneas sin integración.

## Sensor y cámara

Si tu sensor no figura en la lista, puedes elegir un perfil aproximado. La separación puede perder precisión. Comprueba el sensor antes de ejecutar. El formulario de Beta 61 no muestra un aviso dinámico de discrepancia.

- Si SO y SH indican IMX 533 y eliges IMX 571, sin otros sensores reconocidos, DBXtract avisa en el Registro antes de leer los píxeles y aplica IMX 571 sin pedir otra confirmación. El resumen identifica ambos perfiles.
- Si faltan datos o la cámara es desconocida, comprueba el equipo de captura. Si hay una etiqueta Bayer en RGB, confirma que el mosaico ya se interpoló.
- Si aparecen sensores reconocidos distintos entre másteres o etiquetas contradictorias en uno, la ejecución se detiene. Revisa las imágenes y sus metadatos.

### Editor de coeficientes

Elige el sensor antes de editar. Despliega **Sensor coefficients**. Las tres filas son R, G y B. Las columnas son OIII, Hα, SII y Hβ. Modifica la respuesta solo si tienes una justificación técnica. Una celda puede afectar a dos líneas.

- Activa **Use custom coefficients**, introduce valores entre 0 y 1 con hasta dos decimales y pulsa Tab. Al ejecutar, revisa las vistas y los cambios efectivos. G/Hβ y B/Hβ son informativos. **Cancelar** en la confirmación evita la lectura de píxeles.
- Desmarcar la casilla aplica los valores de fábrica aunque veas ediciones atenuadas. En IMX 533, un 0,78 atenuado en R/Hα deja activo el 0,80 de fábrica.
- Cambiar de sensor restablece las doce celdas y desactiva la edición. Si DSPX pregunta, confirma la sustitución solo si quieres descartar los cambios. **Restablecer valores predeterminados** reinicia todo el formulario.

## Reutilizar ajustes

DSPX Beta 61 gestiona los ajustes en **Archivo** dentro del formulario. Usa **Guardar ajustes como…** para crear un fichero `.dspxscript`. Para recuperar ajustes compatibles de Beta 2, abre primero Beta 3 y elige **Abrir ajustes…**. También puedes usar **Conservar en el espacio de trabajo** y abrir el icono con doble clic. Guarda un fichero para trasladar los valores o conservarlos entre sesiones.

**Vuelve a elegir las imágenes.** Las listas se recuperan vacías. Comprueba el archivo de script, el sensor, el método, la casilla y las doce celdas. Un nombre de icono numerado por DSPX puede confundirse con una versión.

## Resultados y Registro

El formulario conserva etiquetas en inglés. DBXtract usa el idioma de DSPX para sus mensajes de ejecución en español o inglés. Si no reconoce el idioma, usa inglés. DSPX aporta los controles, el Registro y la reproducción automática de los diálogos.

- **Información** — Se enviaron las líneas. Consulta en el Registro las entradas, los parámetros, la procedencia y la entrega.
- **Advertencia** — Revisa los avisos de perfil, alineación o solución antes de utilizar las imágenes.
- **Error** — Comprueba el motivo y las vistas abiertas. Si se interrumpió el envío, puede haber resultados parciales. Revísalos antes de repetir.

Las tarjetas FITS `HISTORY` identifican perfil, fuentes, referencia y método de integración cuando corresponde. También recogen cambios efectivos de la ejecución y discrepancias de perfil. Por ejemplo, `r2=0.78` indica R/Hα. El Historial de deshacer de DSPX es independiente.

## Astrometría

Una solución WCS relaciona los píxeles con el cielo. Puede quedar obsoleta al alinear, recortar, girar o remuestrear. Comprueba las soluciones después de transformar las imágenes. DBXtract no alinea ni resuelve los másteres.

Una línea directa puede heredar la solución de su máster. Para una línea integrada, DBXtract solicita copiar la de SO solo si las dos soluciones pasan los controles y concuerdan. Una solución ausente o rechazada, un registro sin verificar o una copia fallida pueden dejar la línea sin WCS. Revisa la alineación si las soluciones discrepan. La concordancia no garantiza precisión absoluta.

**Prefiere XISF para conservar las distorsiones.** En una prueba con una compilación anterior de Beta 3 y un máster HO en DSPX Beta 61, Hα y OIII conservaron el modelo completo al reabrir XISF. En FITS solo se conservó la componente lineal TAN. Comprueba la solución al abrir el resultado y al volver a abrir el fichero guardado.

## NGC 281

En una compilación anterior de Beta 3, con tres másteres registrados de 2759 × 2712, IMX 533 de fábrica y Adaptive with scaling, las cuatro líneas coincidieron con la referencia anterior en las 29.929.632 muestras Float32. Con esta versión, los mismos másteres y el perfil IMX 571 elegido deliberadamente, las cuatro líneas coincidieron con la referencia para ese perfil. El ejemplo comprueba la selección de perfil, sin recomendar IMX 571 para una cámara IMX 533. Estas comprobaciones se limitan a los casos ensayados.

![NGC 281 en DSPX con Hα y SII arriba y OIII y Hβ abajo](../assets/dspx/masters_results.webp)

El ZIP contiene las fuentes, el constructor, los avisos y la licencia GPL-3.0-or-later.
