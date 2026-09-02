<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Labo1ED — Matriz binaria de 100.000 × 100.000</h1><p>Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas × 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.</p><h2>Contenido de la Wiki</h2><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo">Formato del archivo</a></p><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#11-por-qu%C3%A9-este-dise%C3%B1o">Por qué este diseño</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#12-estructura-completa">Estructura completa</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#13-empaquetado-de-bits">Empaquetado de bits</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#14-tama%C3%B1o-esperado">Tamaño esperado</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#15-c%C3%A1lculo-de-posiciones">Cálculo de posiciones</a></p></li></ol></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#2-generador-labo1edjava">Generador</a></p><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#21-qu%C3%A9-hace">Qué hace</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#22-constantes">Constantes</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#23-salida-esperada">Salida esperada</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#24-por-qu%C3%A9-se-reutiliza-el-mismo-bloque-de-datos">Por qué se reutiliza el mismo bloque de datos</a></p></li></ol></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java">Lector</a></p><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#31-men%C3%BA-de-opciones">Menú de opciones</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#32-nota-sobre-rendimiento">Nota sobre rendimiento</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#33-archivos-que-genera-en-cada-consulta">Archivos que genera en cada consulta</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#34-m%C3%A9todo-central-leerbitsdefila">Método central: <code inline="">leerBitsDeFila</code></a></p></li></ol></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava">Diagnóstico</a></p><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#41-qu%C3%A9-revisa">Qué revisa</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#42-ejemplo-de-salida-esperada">Ejemplo de salida esperada</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#43-por-qu%C3%A9-existe-esta-herramienta">Por qué existe esta herramienta</a></p></li></ol></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#5-pruebas">Pruebas</a></p><ol><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#51-crear-archivo-bin">Crear archivo <code inline="">.bin</code></a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#52-diagn%C3%B3stico">Diagnóstico</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#53-leer-archivo">Leer archivo</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#54-informaci%C3%B3n-cargada-info_cargatxt">Información cargada</a></p></li><li><p><a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#55-datos-cargados-datos_cargadostxt">Datos cargados</a></p></li></ol></li></ol><hr><h1>1. Formato del archivo (<code inline="">matriz_100k.bin</code>)</h1><h2>1.1. Por qué este diseño</h2><p>Cualquier archivo en disco es, a nivel físico, un vector lineal de bytes — no existe tal cosa como una "matriz" almacenada en 2D de forma nativa. Este formato le da esa estructura mediante una convención explícita: un encabezado con las dimensiones, y filas de longitud fija escritas una tras otra (orden <em>row-major</em>).</p><p>Los datos de la matriz solo pueden valer <strong>1</strong>. Esto permite usar el byte <strong>0x00 como separador de fila</strong> sin ninguna ambigüedad: como ningún dato real puede ser 0, cualquier 0x00 en el archivo es, por definición, un separador — nunca se puede confundir con un dato.</p><h2>1.2. Estructura completa</h2><pre><code class="language-text">[HEADER: 16 bytes]
  rows (int64, little-endian) — 8 bytes
  cols (int64, little-endian) — 8 bytes

[FILA 0]
  datos empacados en bits: ceil(cols / 8) bytes, cada byte = 0xFF (11111111)
  separador: 1 byte = 0x00

[FILA 1]
  datos empacados en bits: ceil(cols / 8) bytes, todos 0xFF
  separador: 1 byte = 0x00

... (se repite por cada fila)
</code></pre><h2>1.3. Empaquetado de bits</h2><p>Cada byte de datos representa 8 valores de la matriz (bit-order <code inline="">'big'</code>, el mismo que usa <code inline="">np.packbits</code>/<code inline="">np.unpackbits</code> de NumPy por defecto): el bit más significativo corresponde a la primera columna del byte, el menos significativo a la última.</p><p>Como todo dato vale 1, cada byte de datos completo siempre es <code inline="">11111111</code> (0xFF) — nunca puede coincidir con el separador (<code inline="">0x00</code>).</p><h2>1.4. Tamaño esperado</h2><p>Para 100.000 × 100.000:</p><ul><li><p><code inline="">bytesPorFila</code> = 100.000 / 8 = 12.500 bytes de datos por fila</p></li><li><p><code inline="">rowStride</code> = 12.500 + 1 (separador) = 12.501 bytes por fila</p></li><li><p>Tamaño total = 16 (header) + 100.000 × 12.501 = <strong>1.250.100.016 bytes</strong> (~1.25 GB)</p></li></ul><p>Si el tamaño real del archivo no coincide exactamente con este número, el archivo podría estar generando un error (ver <a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava">Diagnóstico</a>).</p><h2>1.5. Cálculo de posiciones (acceso aleatorio)</h2><p>Para llegar directo al dato de la fila <code inline="">f</code>, columna <code inline="">c</code>, sin leer el archivo completo:</p><pre><code class="language-text">byteDentroDeLaFila = c / 8
bitDentroDelByte   = 7 - (c % 8)
offsetEnElArchivo  = 16 + f * rowStride + byteDentroDeLaFila
</code></pre><p>Esto es lo que permite que el <a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java">Lector</a> use <code inline="">RandomAccessFile.seek()</code> para ir directo a cualquier fila, columna, o rango, sin cargar la matriz completa en memoria.</p><hr><h1>2. Generador (<code inline="">Labo1ED.java</code>)</h1><p>Genera <code inline="">matriz_100k.bin</code> siguiendo el formato descrito en <a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo">Formato del archivo</a>.</p><h2>2.1. Qué hace</h2><ol><li><p>Escribe el header (16 bytes: <code inline="">rows</code>, <code inline="">cols</code> como <code inline="">int64</code> little-endian).</p></li><li><p>Como <strong>todo dato vale 1</strong>, arma una sola vez un arreglo de <code inline="">bytesPorFila</code> bytes lleno de <code inline="">0xFF</code> (equivalente a 8 datos en 1 dentro de cada byte) y lo reutiliza para las 100.000 filas.</p></li><li><p>Por cada fila: escribe ese bloque de datos, seguido de 1 byte separador (<code inline="">0x00</code>).</p></li><li><p>Imprime progreso cada 5.000 filas, y al final el tiempo total y el tamaño en disco.</p></li></ol><h2>2.2. Constantes</h2>
Constante | Valor | Descripción
-- | -- | --
ROWS | 100.000 | Número de filas
COLS | 100.000 | Número de columnas
ARCHIVO | matriz_100k.bin | Nombre del archivo de salida
VALOR_SEPARADOR | 0 | Byte reservado exclusivamente como separador
HEADER_SIZE | 16 | Tamaño del encabezado en bytes

<p>Todas las entradas se validan contra los límites reales de la matriz (0 a <code inline="">rows-1</code> / <code inline="">cols-1</code>).</p><h2>3.2. Nota sobre rendimiento</h2><p>Los datos están ordenados por filas (<em>row-major</em>). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna.</p><p>El programa avisa esto en consola cuando corresponde.</p><h2>3.3. Archivos que genera en cada consulta</h2><p>Cada vez que se elige una opción del menú, el lector <strong>sobrescribe</strong> dos archivos con la información de esa consulta.</p><h3><code inline="">info_carga.txt</code></h3><p>Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.</p><h3><code inline="">datos_cargados.txt</code></h3><p>El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio.</p><p>Con los datos actuales (todo 1, separador 0), este archivo debería contener <strong>exclusivamente el valor <code inline="">1</code></strong>.</p><h2>3.4. Método central: <code inline="">leerBitsDeFila</code></h2><p>Toda la lógica de lectura pasa por un único método que, dado un rango de columnas <code inline="">[c1, c2]</code> de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta.</p><p>Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.</p><hr><h1>4. Diagnóstico (<code inline="">Diagnostico.java</code>)</h1><p>Herramienta pequeña e independiente para verificar, sin pasar por el menú del <a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java">Lector</a>, que <code inline="">matriz_100k.bin</code> tiene el formato correcto descrito en <a href="https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo">Formato del archivo</a>.</p><h2>4.1. Qué revisa</h2><ol><li><p><strong>Tamaño exacto del archivo</strong> — debe ser <code inline="">1250100016</code> bytes. Cualquier otro número indica que el archivo fue generado con otra versión del formato (por ejemplo, una versión anterior con prefijos de longitud, o con datos aleatorios).</p></li><li><p><strong>Dimensiones guardadas en el header</strong> — <code inline="">rows</code> y <code inline="">cols</code>, deben ser 100.000 cada una.</p></li><li><p><strong>Primeros 20 bytes de datos</strong> — deberían ser todos <code inline="">FF</code> (ya que cada byte empacado de puros 1s da <code inline="">11111111</code>).</p></li><li><p><strong>Byte separador tras la fila 0</strong> — debe ser <code inline="">00</code>.</p></li><li><p><strong>Primeros bytes de la fila 1</strong> — deben volver a ser <code inline="">FF</code>, confirmando que el separador no rompió la alineación de las filas siguientes.</p></li></ol><h2>4.2. Ejemplo de salida esperada</h2><pre><code class="language-text">Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
</code></pre><h2>4.3. Por qué existe esta herramienta</h2><p>Un error de desalineación en el lector (por ejemplo, asumir un separador donde en realidad el archivo tiene un prefijo de longitud de una versión anterior) produce un patrón de bits que parece aleatorio, aunque los datos reales sean puro 1.</p><p>Este diagnóstico aísla el problema: revisa el archivo directamente, byte por byte, sin pasar por ninguna lógica de desempaquetado que pueda tener un bug.</p><p>La herramienta fue creada principalmente para verificar un error durante el refinamiento de <code inline="">Labo1ED.java</code>.</p><hr><h1>5. Pruebas</h1><p>A continuación se adjuntan imágenes de consola y <code inline="">.txt</code> generados en los diferentes escenarios.</p><h2>5.1. Crear archivo <code inline="">.bin</code></h2><h2>5.2. Diagnóstico</h2><h2>5.3. Leer archivo</h2><h2>5.4. Información cargada (<code inline="">info_carga.txt</code>)</h2><h2>5.5. Datos cargados (<code inline="">datos_cargados.txt</code>)</h2></body></html><!--EndFragment-->
</body>
</html># Labo1ED — Matriz binaria de 100.000 × 100.000

Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas × 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.

## Contenido de la Wiki

1. [[Formato del archivo](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo)](#1-formato-del-archivo)

   1. [[Por qué este diseño](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#11-por-qu%C3%A9-este-dise%C3%B1o)](#11-por-qué-este-diseño)
   2. [[Estructura completa](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#12-estructura-completa)](#12-estructura-completa)
   3. [[Empaquetado de bits](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#13-empaquetado-de-bits)](#13-empaquetado-de-bits)
   4. [[Tamaño esperado](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#14-tama%C3%B1o-esperado)](#14-tamaño-esperado)
   5. [[Cálculo de posiciones](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#15-c%C3%A1lculo-de-posiciones)](#15-cálculo-de-posiciones)
2. [[Generador](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#2-generador-labo1edjava)](#2-generador-labo1edjava)

   1. [[Qué hace](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#21-qu%C3%A9-hace)](#21-qué-hace)
   2. [[Constantes](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#22-constantes)](#22-constantes)
   3. [[Salida esperada](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#23-salida-esperada)](#23-salida-esperada)
   4. [[Por qué se reutiliza el mismo bloque de datos](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#24-por-qu%C3%A9-se-reutiliza-el-mismo-bloque-de-datos)](#24-por-qué-se-reutiliza-el-mismo-bloque-de-datos)
3. [[Lector](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java)](#3-lector-labo1_2java)

   1. [[Menú de opciones](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#31-men%C3%BA-de-opciones)](#31-menú-de-opciones)
   2. [[Nota sobre rendimiento](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#32-nota-sobre-rendimiento)](#32-nota-sobre-rendimiento)
   3. [[Archivos que genera en cada consulta](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#33-archivos-que-genera-en-cada-consulta)](#33-archivos-que-genera-en-cada-consulta)
   4. [Método central: `leerBitsDeFila`](#34-método-central-leerbitsdefila)
4. [[Diagnóstico](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava)](#4-diagnóstico-diagnosticojava)

   1. [[Qué revisa](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#41-qu%C3%A9-revisa)](#41-qué-revisa)
   2. [[Ejemplo de salida esperada](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#42-ejemplo-de-salida-esperada)](#42-ejemplo-de-salida-esperada)
   3. [[Por qué existe esta herramienta](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#43-por-qu%C3%A9-existe-esta-herramienta)](#43-por-qué-existe-esta-herramienta)
5. [[Pruebas](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#5-pruebas)](#5-pruebas)

   1. [Crear archivo `.bin`](#51-crear-archivo-bin)
   2. [[Diagnóstico](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#52-diagn%C3%B3stico)](#52-diagnóstico)
   3. [[Leer archivo](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#53-leer-archivo)](#53-leer-archivo)
   4. [[Información cargada](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#54-informaci%C3%B3n-cargada-info_cargatxt)](#54-información-cargada-info_cargatxt)
   5. [[Datos cargados](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#55-datos-cargados-datos_cargadostxt)](#55-datos-cargados-datos_cargadostxt)

---

# 1. Formato del archivo (`matriz_100k.bin`)

## 1.1. Por qué este diseño

Cualquier archivo en disco es, a nivel físico, un vector lineal de bytes — no existe tal cosa como una "matriz" almacenada en 2D de forma nativa. Este formato le da esa estructura mediante una convención explícita: un encabezado con las dimensiones, y filas de longitud fija escritas una tras otra (orden *row-major*).

Los datos de la matriz solo pueden valer **1**. Esto permite usar el byte **0x00 como separador de fila** sin ninguna ambigüedad: como ningún dato real puede ser 0, cualquier 0x00 en el archivo es, por definición, un separador — nunca se puede confundir con un dato.

## 1.2. Estructura completa

```text
[HEADER: 16 bytes]
  rows (int64, little-endian) — 8 bytes
  cols (int64, little-endian) — 8 bytes

[FILA 0]
  datos empacados en bits: ceil(cols / 8) bytes, cada byte = 0xFF (11111111)
  separador: 1 byte = 0x00

[FILA 1]
  datos empacados en bits: ceil(cols / 8) bytes, todos 0xFF
  separador: 1 byte = 0x00

... (se repite por cada fila)
```

## 1.3. Empaquetado de bits

Cada byte de datos representa 8 valores de la matriz (bit-order `'big'`, el mismo que usa `np.packbits`/`np.unpackbits` de NumPy por defecto): el bit más significativo corresponde a la primera columna del byte, el menos significativo a la última.

Como todo dato vale 1, cada byte de datos completo siempre es `11111111` (0xFF) — nunca puede coincidir con el separador (`0x00`).

## 1.4. Tamaño esperado

Para 100.000 × 100.000:

* `bytesPorFila` = 100.000 / 8 = 12.500 bytes de datos por fila
* `rowStride` = 12.500 + 1 (separador) = 12.501 bytes por fila
* Tamaño total = 16 (header) + 100.000 × 12.501 = **1.250.100.016 bytes** (~1.25 GB)

Si el tamaño real del archivo no coincide exactamente con este número, el archivo podría estar generando un error (ver [[Diagnóstico](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava)](#4-diagnóstico-diagnosticojava)).

## 1.5. Cálculo de posiciones (acceso aleatorio)

Para llegar directo al dato de la fila `f`, columna `c`, sin leer el archivo completo:

```text
byteDentroDeLaFila = c / 8
bitDentroDelByte   = 7 - (c % 8)
offsetEnElArchivo  = 16 + f * rowStride + byteDentroDeLaFila
```

Esto es lo que permite que el [[Lector](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java)](#3-lector-labo1_2java) use `RandomAccessFile.seek()` para ir directo a cualquier fila, columna, o rango, sin cargar la matriz completa en memoria.

---

# 2. Generador (`Labo1ED.java`)

Genera `matriz_100k.bin` siguiendo el formato descrito en [[Formato del archivo](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo)](#1-formato-del-archivo).

## 2.1. Qué hace

1. Escribe el header (16 bytes: `rows`, `cols` como `int64` little-endian).
2. Como **todo dato vale 1**, arma una sola vez un arreglo de `bytesPorFila` bytes lleno de `0xFF` (equivalente a 8 datos en 1 dentro de cada byte) y lo reutiliza para las 100.000 filas.
3. Por cada fila: escribe ese bloque de datos, seguido de 1 byte separador (`0x00`).
4. Imprime progreso cada 5.000 filas, y al final el tiempo total y el tamaño en disco.

## 2.2. Constantes

| Constante         |             Valor | Descripción                                  |
| ----------------- | ----------------: | -------------------------------------------- |
| `ROWS`            |           100.000 | Número de filas                              |
| `COLS`            |           100.000 | Número de columnas                           |
| `ARCHIVO`         | `matriz_100k.bin` | Nombre del archivo de salida                 |
| `VALOR_SEPARADOR` |               `0` | Byte reservado exclusivamente como separador |
| `HEADER_SIZE`     |              `16` | Tamaño del encabezado en bytes               |

Al correr el programa debe imprimir algo como:

```text
Listo en X.X s
Tamano en disco: 1.25 GB
```

Si el tamaño impreso no es ~1.25 GB, algo salió mal — revisa la página de [[Diagnóstico](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava)](#4-diagnóstico-diagnosticojava).

## 2.3. Salida esperada

Al correr el programa debe imprimirse algo similar a:

```text
Listo en X.X s
Tamano en disco: 1.25 GB
```

Si el tamaño impreso no es aproximadamente 1.25 GB, se debe revisar la sección [[Diagnóstico](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#4-diagn%C3%B3stico-diagnosticojava)](#4-diagnóstico-diagnosticojava).

## 2.4. Por qué se reutiliza el mismo bloque de datos

Como cada dato de la matriz vale siempre 1, cada byte de datos empacado da siempre el mismo resultado (`0xFF`). No hay necesidad de generar cada fila por separado ni de usar aleatoriedad — se arma el bloque una vez y se escribe 100.000 veces, lo que además hace la generación mucho más rápida.

---

# 3. Lector (`Labo1_2.java`)

Consulta `matriz_100k.bin` de distintas formas sin cargarlo completo en memoria, usando `RandomAccessFile.seek()` para saltar directo a la posición exacta de cualquier dato (ver el cálculo en [[Formato del archivo](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo)](#1-formato-del-archivo)).

## 3.1. Menú de opciones

Al ejecutarlo, se muestra un menú interactivo:

| Opción                           | Qué hace                                                        |
| -------------------------------- | --------------------------------------------------------------- |
| 1. Leer una fila completa        | Todos los valores de una fila específica                        |
| 2. Leer una columna completa     | Todos los valores de una columna, recorriendo todas las filas   |
| 3. Leer un intervalo de filas    | Varias filas completas, en un rango `[f1, f2]`                  |
| 4. Leer un intervalo de columnas | Varias columnas, en un rango `[c1, c2]`, para todas las filas   |
| 5. Leer un dato específico       | Un solo valor, dado `(fila, columna)`                           |
| 6. Leer un chunk                 | Submatriz: intervalo de filas **y** de columnas al mismo tiempo |

Todas las entradas se validan contra los límites reales de la matriz (0 a `rows-1` / `cols-1`).

## 3.2. Nota sobre rendimiento

Los datos están ordenados por filas (*row-major*). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna.

El programa avisa esto en consola cuando corresponde.

## 3.3. Archivos que genera en cada consulta

Cada vez que se elige una opción del menú, el lector **sobrescribe** dos archivos con la información de esa consulta.

### `info_carga.txt`

Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.

### `datos_cargados.txt`

El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio.

Con los datos actuales (todo 1, separador 0), este archivo debería contener **exclusivamente el valor `1`**.

## 3.4. Método central: `leerBitsDeFila`

Toda la lógica de lectura pasa por un único método que, dado un rango de columnas `[c1, c2]` de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta.

Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.

---

# 4. Diagnóstico (`Diagnostico.java`)

Herramienta pequeña e independiente para verificar, sin pasar por el menú del [[Lector](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#3-lector-labo1_2java)](#3-lector-labo1_2java), que `matriz_100k.bin` tiene el formato correcto descrito en [[Formato del archivo](https://chatgpt.com/c/6a980a0b-c318-83e9-8958-6bad71cf3031#1-formato-del-archivo)](#1-formato-del-archivo).

## 4.1. Qué revisa

1. **Tamaño exacto del archivo** — debe ser `1250100016` bytes. Cualquier otro número indica que el archivo fue generado con otra versión del formato (por ejemplo, una versión anterior con prefijos de longitud, o con datos aleatorios).

2. **Dimensiones guardadas en el header** — `rows` y `cols`, deben ser 100.000 cada una.

3. **Primeros 20 bytes de datos** — deberían ser todos `FF` (ya que cada byte empacado de puros 1s da `11111111`).

4. **Byte separador tras la fila 0** — debe ser `00`.

5. **Primeros bytes de la fila 1** — deben volver a ser `FF`, confirmando que el separador no rompió la alineación de las filas siguientes.

## 4.2. Ejemplo de salida esperada

```text
Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
```

## 4.3. Por qué existe esta herramienta

Un error de desalineación en el lector (por ejemplo, asumir un separador donde en realidad el archivo tiene un prefijo de longitud de una versión anterior) produce un patrón de bits que parece aleatorio, aunque los datos reales sean puro 1.

Este diagnóstico aísla el problema: revisa el archivo directamente, byte por byte, sin pasar por ninguna lógica de desempaquetado que pueda tener un bug.

La herramienta fue creada principalmente para verificar un error durante el refinamiento de `Labo1ED.java`.

---

# 5. Pruebas

A continuación se adjuntan imágenes de consola y `.txt` generados en los diferentes escenarios.

## 5.1. Crear archivo `.bin`

<img width="673" height="557" alt="Creación del archivo binario" src="https://github.com/user-attachments/assets/2eb1a276-b165-4b43-bda8-d0816979f4bb" />

## 5.2. Diagnóstico

<img width="836" height="242" alt="Diagnóstico" src="https://github.com/user-attachments/assets/d9409eb3-f85c-4a70-a050-d2dd3e8c58be" />

## 5.3. Leer archivo

<img width="464" height="387" alt="Lectura del archivo" src="https://github.com/user-attachments/assets/298c30b5-9903-497a-b7d5-a61cddd220dd" />

## 5.4. Información cargada (`info_carga.txt`)

<img width="369" height="151" alt="Información cargada" src="https://github.com/user-attachments/assets/57183a04-dc30-465b-8260-e11c4e0a5bee" />

## 5.5. Datos cargados (`datos_cargados.txt`)

<img width="203" height="232" alt="Datos cargados" src="https://github.com/user-attachments/assets/0ba6aa84-3d6e-45ff-9b14-408fbc7b940a" />