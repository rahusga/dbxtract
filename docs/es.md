![DBXtract · Astrocitas](../assets/dbxtract.svg)

[English](../README.md) · [Desarrollo e investigación](research.md) · [Versiones](https://github.com/rahusga/dbxtract/releases)

# DBXtract

DBXtract estima la señal de cada línea de emisión a partir de imágenes tomadas con una cámara a color (OSC) y filtros de doble banda. Puedes procesar cada imagen monocroma por separado o combinarlas en una paleta de color.

**[Guía ilustrada · NGC 281](guia.md)** · [Galería Hβ y HSBO](guia.md#hsbo) · [English guide](guide.md)

| SHO | SBO | HSBO · L = Hα |
| --- | --- | --- |
| ![NGC 281 · SHO](../assets/ngc281/sho.jpg) | ![NGC 281 · SBO](../assets/ngc281/sbo.jpg) | ![NGC 281 · HSBO](../assets/ngc281/hsbo.jpg) |

[NGC 281 · Comparar cinco paletas](guia.md#hsbo)

## Elige tu plataforma

| Plataforma | Estado | Primeros pasos |
| --- | --- | --- |
| **PixInsight** | [1.7.1](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1) | [Descarga e instalación](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1) · [Referencia de PixInsight](https://suite.astrocitas.com/DBXtract.html) |
| **Siril** | [1.7](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7) | [Descarga directa](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7) · [Diferencias con 1.0.1 del catálogo](siril.md) |
| **DSPX** | [1.7 · Beta 3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.3) · Probada con Beta 61 / DPL 0.5 | [Instalar o actualizar](dspx-es.md) · [Reutilizar ajustes](dspx-es.md#reutilizar-ajustes) · [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Beta 1 · DPL 0.3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) |
| **Aplicación independiente** | Prevista | Aún sin descarga |

Las versiones de cada plataforma se publican por separado.

## ¿Qué señales puedo extraer?

Con los filtros **Hα + OIII** y **SII + OIII** puedes obtener los tres canales de una imagen SHO. Ambos filtros registran OIII. La versión 1.7 permite combinar las dos estimaciones de OIII en una sola imagen.

| Filtro | Líneas disponibles en 1.7 |
| --- | --- |
| HO | Hα y OIII |
| SO | SII y OIII |
| SH | SII y Hβ |

Utiliza másteres RGB lineales con el mosaico de Bayer ya interpolado. Si combinas filtros, registra primero las imágenes sobre la misma cuadrícula de píxeles. Selecciona el sensor de la cámara utilizada.

Los coeficientes de los sensores se calcularon a partir de las curvas de eficiencia cuántica (QE) publicadas por los fabricantes.

## Soporte

Autor y responsable de mantenimiento — **Raúl Hussein · [Astrocitas](https://www.youtube.com/@astrocitas)**. Para comunicar una incidencia, indica la plataforma, el sistema operativo, las versiones, el sensor y los filtros. Omite las rutas personales de los registros.

Consulta la licencia y los avisos que acompañan a cada edición.
