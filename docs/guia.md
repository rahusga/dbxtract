[DBXtract](es.md) · [English](guide.md) · [Siril](siril.md) · [DSPX](dspx-es.md) · [Investigación](research.md)

# NGC 281 · De los filtros de doble banda a la paleta HSBO

**DBXtract 1.7 · Raúl Hussein · Astrocitas**

¿Qué cambia al usar Hα como luminancia? Alterna entre SBO y HSBO y fíjate en el borde superior y la franja oscura de NGC 281. En ambas imágenes Hβ ocupa el canal verde. Más abajo puedes comparar esa señal con una captura de cámara monocroma.

![NGC 281 en la paleta HSBO de Raúl Hussein](../assets/ngc281/hsbo.jpg)

*NGC 281 · Paleta HSBO. La captura original de PixInsight lleva el nombre HaSBO. La H representa Hα y la B representa Hβ.*

[Elegir filtros](#filtros) · [Preparar los datos](#preparación) · [Extraer](#extracción) · [Comprobar Hβ](#hβ) · [Comparar paletas](#hsbo)

## Filtros

Una cámara a color registra tres canales RGB. Por cada máster, el filtro de doble banda deja pasar dos regiones del espectro. Una misma línea puede contribuir a varios canales. Por eso usar el canal azul de la cámara como Hβ puede incorporar señal de otras fuentes. DBXtract estima cada línea a partir del máster y del perfil del sensor.

Los coeficientes de los sensores se calcularon a partir de las curvas de eficiencia cuántica (QE) publicadas por los fabricantes.

![Másteres HO, SO y SH de NGC 281, de izquierda a derecha](../assets/ngc281/masters.jpg)

*De izquierda a derecha, HO (Hα + OIII), SO (SII + OIII) y SH (SII + Hβ). En la guía anterior también aparece SHb. Aquí usamos SH para el mismo par.*

| Másteres disponibles | Imágenes monocromas | Línea con dos estimaciones |
| --- | --- | --- |
| HO | Hα, OIII | Ninguna |
| SO | SII, OIII | Ninguna |
| SH | SII, Hβ | Ninguna |
| HO + SO | Hα, SII, OIII | OIII |
| **HO + SH** | **Hα, SII, Hβ, OIII** | **Ninguna** |
| SO + SH | SII, Hβ, OIII | SII |
| HO + SO + SH | Hα, SII, Hβ, OIII | OIII y SII |

**Si ya tienes HO y quieres probar HSBO**, basta con añadir SH. El tercer máster, SO, aporta otra estimación de OIII y de SII. La decisión de incorporarlo depende de la calidad de esas dos señales.

![Vista conjunta de HO y SH en PixInsight](../assets/ngc281/ho-sh.jpg)

*Con esta pareja puedes comparar Hα con Hβ. Con SO + SH también puedes construir SBO, aunque te faltará Hα para la composición de cuatro líneas.*

## Preparación

1. Calibra, interpola el mosaico de Bayer e integra las tomas de cada filtro por separado. Conserva los másteres RGB lineales. Puedes aplicar un estirado de pantalla para inspeccionarlos.
2. Registra los másteres sobre la misma cuadrícula. Alterna dos imágenes ampliadas sobre las estrellas pequeñas del centro y de las esquinas. Si se desplazan, corrige el registro antes de continuar.
3. Comprueba orientación, recorte, dimensiones, unidades y sensor. Dos imágenes con idéntico tamaño pueden estar desplazadas.
4. Si necesitas ajustar el fondo, compara primero zonas equivalentes libres de nebulosidad. Evita recortar las sombras antes de extraer una línea débil.

## Extracción

### PixInsight 1.7.1

Abre las vistas RGB y selecciona **Camera Sensor**. Asigna cada vista al campo que identifica su filtro. Para repetir el recorrido de tres másteres selecciona HO, SO y SH. Deja vacías las entradas que no tengas.

Empieza con el perfil de fábrica. **Customize formula** permite modificar los valores del perfil. Para comparar paletas conserva los mismos valores durante toda la extracción y cambia la asignación de color después. Si hay líneas compartidas, selecciona **Integration Method** y pulsa **Extract**. Identifica las vistas monocromas antes de combinarlas.

### Siril 1.7

[DBXtract 1.7 para Siril](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7)

La versión 1.0.1 del repositorio de Siril tiene un flujo distinto. En la versión 1.7 guarda primero los másteres FITS o XISF. Cada sesión comienza en IMX 571. Selecciona la cámara real y carga los archivos. Si un máster declara otro sensor, corrige el perfil sin volver a elegir el archivo. Los coeficientes son de consulta.

Confirma linealidad y unidades, elige **Destination** y abre **Review extraction**. Cambiar solo el destino conserva la confirmación. Revisa las advertencias de registro y WCS. La salida se guarda en una carpeta numerada con un FITS Float32 por línea, sin heredar WCS. **Close** mantiene la vista actual. **Open in Siril** puede sustituirla tras pedir permiso.

### DSPX 1.7 · Beta 2

Abre en DSPX los másteres RGB ya registrados. Comprueba los nombres de las vistas y el sensor en el [formulario de DBXtract](dspx-es.md). Para NGC 281 usamos IMX 533, **Use custom coefficients** desmarcada, Adaptive with scaling y SO como referencia de ambas integraciones. Cierra el mensaje de resultados para abrir los documentos monocromos sin guardar. Consulta el [editor de coeficientes](dspx-es.md#editor-de-coeficientes) y la [comparación de los cuatro planos](dspx-es.md#ngc-281).

### Integración de líneas compartidas

| Método | Cuándo usarlo | Qué vigilar |
| --- | --- | --- |
| Adaptativo con escalado | Primera comparación si cambian el nivel y la dispersión de los dos másteres | Revisa que el fondo y las estrellas se comporten bien después del ajuste. |
| Ponderado por la media | Cuando la diferencia de medias representa una señal útil | Un fondo brillante puede aumentar el peso. La etiqueta SNR-weighted de PixInsight usa las medias como aproximación. |
| Promedio | Referencia sencilla cuando las dos imágenes están en escalas parecidas | Cada imagen aporta la mitad. |
| Mínimo y máximo · PixInsight | Explorar diferencias locales entre las dos estimaciones | Seleccionan el menor o mayor valor por píxel. También pueden favorecer ruido o defectos. |

Con tres másteres, el método elegido se aplica a OIII y SII. Hβ procede de SH y Hα de HO. Si al cambiar de método parece cambiar Hβ, compara las vistas monocromas con el mismo estirado antes de interpretar el color.

## Hβ

![Cuatro imágenes de NGC 281, arriba Hα y SII, abajo OIII y Hβ](../assets/ngc281/lines.jpg)

*Arriba, Hα y SII. Abajo, OIII y Hβ. Busca la silueta de la franja oscura y los pequeños nudos del interior en cada imagen. El brillo en pantalla depende también del estirado.*

### Hβ de cámara a color frente a Hβ de cámara monocroma

En las cinco capturas, **a la izquierda** se ve Hβ extraída por DBXtract del máster SII + Hβ de una cámara a color (vista _HB). **A la derecha** se ve Hβ captada con una cámara monocroma (Hbeta.xisf).

![Campo a escala 1:3. Hβ extraída de la cámara a color a la izquierda y monocroma a la derecha](../assets/ngc281/hb-check.jpg)

*Vista general a escala 1:3 en PixInsight. Compara la silueta de la nebulosa y excluye la esquina negra superior izquierda de la imagen derecha.*

### Cuatro detalles a escala 1:1

Abre cada captura a tamaño completo. Sigue la misma estructura a ambos lados, primero el borde de una zona oscura y después las regiones más débiles. Fíjate en el fondo y en los halos de las estrellas.

| Detalle 1 · OSC / mono | Detalle 2 · OSC / mono |
| --- | --- |
| ![Detalle 1](../assets/ngc281/hb-check-2.jpg) | ![Detalle 2](../assets/ngc281/hb-check-3.jpg) |
| ![Detalle 3](../assets/ngc281/hb-check-4.jpg) | ![Detalle 4](../assets/ngc281/hb-check-5.jpg) |

La comparación es visual. El estirado y la adquisición influyen en el brillo y el ruido aparentes. Para cuantificar diferencias de señal harían falta datos lineales en una escala común y conocer las condiciones de ambas capturas.

## HSBO

### Hα como luminancia sobre una base SBO

Raúl Hussein creó la composición HaSBO de NGC 281 en PixInsight con **LRGBCombination**. DBXtract proporciona las cuatro imágenes monocromas. La composición en color se hace después.

| Luminancia | Rojo | Verde | Azul |
| --- | --- | --- | --- |
| Hα | SII | Hβ | OIII |

1. Combina SII en rojo, Hβ en verde y OIII en azul para obtener la imagen RGB **SBO**.
2. Conserva una copia de SBO para poder comparar. Comprueba que Hα y SBO comparten encuadre y registro.
3. En **LRGBCombination**, activa solo la luminancia L y selecciona la vista Hα. Deja desactivados R, G y B para usar el color de la imagen de destino.
4. Aplica el proceso sobre la copia de SBO. Compara con la original el contraste de la banda oscura y el detalle del arco superior.

| SBO · base de color | HSBO · Hα como luminancia |
| --- | --- |
| ![SBO](../assets/ngc281/sbo.jpg) | ![HSBO](../assets/ngc281/hsbo.jpg) |

En HSBO, Hα aporta luminancia y Hβ sigue en el verde. La receta recoge la asignación original. El ajuste de luminancia, la saturación y el procesado final pueden cambiar el aspecto del resultado.

### Otras paletas

| SHO | HBO | SHB |
| --- | --- | --- |
| ![SHO](../assets/ngc281/sho.jpg) | ![HBO](../assets/ngc281/hbo.jpg) | ![SHB](../assets/ngc281/shb.jpg) |

Para aislar el efecto de Hβ en el color, parte de SHO y sustituye únicamente Hα por Hβ en el verde. Mantén SII en rojo, OIII en azul y el mismo estirado. Así obtendrás SBO antes de incorporar la luminancia.

## Para seguir

- [Referencia anterior de DBXtract para PixInsight](https://suite.astrocitas.com/DBXtract.html)
- [Vídeo de Astrocitas sobre DBXtract 1.5](https://youtu.be/BrcsTmowvdg)
- [DBXtract 1.7.1 para PixInsight](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1)

*Las imágenes son ejemplos históricos de NGC 281 en PixInsight. La descripción de controles corresponde a 1.7. No se han vuelto a extraer ni recoloreado las imágenes para esta guía.*
