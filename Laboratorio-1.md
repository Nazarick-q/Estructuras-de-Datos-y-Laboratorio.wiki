<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Labo1ED — Matriz binaria de 100.000 x 100.000</h1>
<p>Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas x 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.</p>
<h2>Contenido de la wiki</h2>
<ul>
<li><strong>[[Formato del archivo|Formato-del-archivo]]</strong> — cómo está estructurado <code>matriz_100k.bin</code> a nivel de bytes.</li>
<li><strong>[[Generador (Labo1ED)|Generador-Labo1ED]]</strong> — cómo se crea la matriz.</li>
<li><strong>[[Lector (Labo1_2)|Lector-Labo1_2]]</strong> — cómo se consulta la matriz (menú interactivo).</li>
<li><strong>[[Diagnóstico]]</strong> — herramienta para verificar que el archivo binario esté bien formado.</li>
</ul>
<h2>Resumen rápido</h2>

Componente | Rol
-- | --
Labo1ED.java | Genera matriz_100k.bin
Labo1_2.java | Lee y consulta la matriz de distintas formas
Diagnostico.java | Verifica que el .bin tenga el formato correcto
info_carga.txt | Se regenera en cada consulta: resumen de qué se cargó en RAM
datos_cargados.txt | Se regenera en cada consulta: los valores cargados


<h2>Idea central del proyecto</h2>
<p>Un archivo en disco es, físicamente, siempre una secuencia lineal de bytes — no existe una "matriz real" almacenada como tal. Este proyecto construye la estructura de matriz mediante convención: un encabezado con las dimensiones, seguido de filas empacadas en bits en orden <em>row-major</em>, cada una delimitada por un byte separador reconocible sin ambigüedad.</p>

---

# Formato del archivo (`matriz_100k.bin`)

## Por qué este diseño

Cualquier archivo en disco es, a nivel físico, un vector lineal de bytes — no existe tal cosa como una "matriz" almacenada en 2D de forma nativa. Este formato le da esa estructura mediante una convención explícita: un encabezado con las dimensiones, y filas de longitud fija escritas una tras otra (orden *row-major*).

Los datos de la matriz solo pueden valer **1**. Esto permite usar el byte **0x00 como separador de fila** sin ninguna ambigüedad: como ningún dato real puede ser 0, cualquier 0x00 en el archivo es, por definición, un separador — nunca se puede confundir con un dato.

## Estructura completa

```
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

## Empaquetado de bits

Cada byte de datos representa 8 valores de la matriz (bit-order `'big'`, el mismo que usa `np.packbits`/`np.unpackbits` de NumPy por defecto): el bit más significativo corresponde a la primera columna del byte, el menos significativo a la última.

Como todo dato vale 1, cada byte de datos completo siempre es `11111111` (0xFF) — nunca puede coincidir con el separador (`0x00`).

## Tamaño esperado

Para 100.000 x 100.000:

- `bytesPorFila` = 100.000 / 8 = 12.500 bytes de datos por fila
- `rowStride` = 12.500 + 1 (separador) = 12.501 bytes por fila
- Tamaño total = 16 (header) + 100.000 x 12.501 = **1.250.100.016 bytes** (~1.25 GB)

Si el tamaño real del archivo no coincide exactamente con este número, el archivo podría estar generando un error (ver página [[Diagnóstico|Diagnóstico]]).

## Cálculo de posiciones (acceso aleatorio)

Para llegar directo al dato de la fila `f`, columna `c`, sin leer el archivo completo:

```
byteDentroDeLaFila = c / 8
bitDentroDelByte   = 7 - (c % 8)
offsetEnElArchivo  = 16 + f * rowStride + byteDentroDeLaFila
```

Esto es lo que permite que el [[Lector (Labo1_2)|Lector-Labo1_2]] use `RandomAccessFile.seek()` para ir directo a cualquier fila, columna, o rango, sin cargar la matriz completa en memoria.

---

# <html>
<body>
<!--StartFragment--><html><head></head><body><h1>Generador (<code>Labo1ED.java</code>)</h1>
<p>Genera <code>matriz_100k.bin</code> siguiendo el formato descrito en [[Formato del archivo|Formato-del-archivo]].</p>
<h2>Qué hace</h2>
<ol>
<li>Escribe el header (16 bytes: <code>rows</code>, <code>cols</code> como <code>int64</code> little-endian).</li>
<li>Como <strong>todo dato vale 1</strong>, arma una sola vez un arreglo de <code>bytesPorFila</code> bytes lleno de <code>0xFF</code> (equivalente a 8 datos en 1 dentro de cada byte) y lo reutiliza para las 100.000 filas.</li>
<li>Por cada fila: escribe ese bloque de datos, seguido de 1 byte separador (<code>0x00</code>).</li>
<li>Imprime progreso cada 5.000 filas, y al final el tiempo total y el tamaño en disco.</li>
</ol>
<h2>Constantes</h2>

Constante | Valor | Descripción
-- | -- | --
ROWS | 100.000 | Número de filas
COLS | 100.000 | Número de columnas
ARCHIVO | matriz_100k.bin | Nombre del archivo de salida
VALOR_SEPARADOR | 0 | Byte reservado exclusivamente como separador
HEADER_SIZE | 16 | Tamaño del encabezado en bytes

<p>Al correr el programa debe imprimir algo como:</p>
<pre><code>Listo en X.X s
Tamano en disco: 1.25 GB
</code></pre>
<p>Si el tamaño impreso no es ~1.25 GB, algo salió mal — revisa la página [[Diagnóstico|Diagnóstico]].</p>
<h2>Por qué se reutiliza el mismo bloque de datos</h2>
<p>Como cada dato de la matriz vale siempre 1, cada byte de datos empacado da siempre el mismo resultado (<code>0xFF</code>). No hay necesidad de generar cada fila por separado ni de usar aleatoriedad — se arma el bloque una vez y se escribe 100.000 veces, lo que además hace la generación mucho más rápida.</p></body></html><!--EndFragment-->
</body>
</html>

---

<html>
<body>
<!--StartFragment--><html><head></head><body><p><a href="https://claude.ai/chat/Labo1-Matriz-Binaria">← Volver a Labo 1 — Matriz binaria</a></p>
<h1>Lector (<code>Labo1_2.java</code>)</h1>
<p>Consulta <code>matriz_100k.bin</code> de distintas formas sin cargarlo completo en memoria, usando <code>RandomAccessFile.seek()</code> para saltar directo a la posición exacta de cualquier dato (ver el cálculo en [[Formato del archivo|Formato-del-archivo]]).</p>
<h2>Menú de opciones</h2>
<p>Al ejecutarlo, se muestra un menú interactivo:</p>

Opción | Qué hace
-- | --
1. Leer una fila completa | Todos los valores de una fila específica
2. Leer una columna completa | Todos los valores de una columna, recorriendo todas las filas
3. Leer un intervalo de filas | Varias filas completas, en un rango [f1, f2]
4. Leer un intervalo de columnas | Varias columnas, en un rango [c1, c2], para todas las filas
5. Leer un dato específico | Un solo valor, dado (fila, columna)
6. Leer un chunk | Submatriz: intervalo de filas y de columnas al mismo tiempo


<p>Todas las entradas se validan contra los límites reales de la matriz (0 a <code>rows-1</code> / <code>cols-1</code>).</p>
<h2>Nota sobre rendimiento</h2>
<p>Los datos están ordenados por filas (<em>row-major</em>). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna. El programa avisa esto en consola cuando corresponde.</p>
<h2>Archivos que genera en cada consulta</h2>
<p>Cada vez que se elige una opción del menú, el lector <strong>sobrescribe</strong> dos archivos con la información de esa consulta:</p>
<h3><code>info_carga.txt</code></h3>
<p>Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.</p>
<h3><code>datos_cargados.txt</code></h3>
<p>El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio. Con los datos actuales (todo 1, separador 0), este archivo debería contener <strong>exclusivamente el valor <code>1</code></strong>.</p>
<blockquote>
<p>Si <code>datos_cargados.txt</code> muestra 0s y 1s mezclados de forma aparentemente aleatoria, el <code>.bin</code> no fue generado con la versión actual del formato — ver [[Diagnóstico|Diagnóstico]] para confirmarlo.</p>
</blockquote>
<h2>Método central: <code>leerBitsDeFila</code></h2>
<p>Toda la lógica de lectura pasa por un único método que, dado un rango de columnas <code>[c1, c2]</code> de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta. Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.</p></body></html><!--EndFragment-->
</body>
</html>[[← Volver a Labo 1 — Matriz binaria](https://claude.ai/chat/Labo1-Matriz-Binaria)](Labo1-Matriz-Binaria)

# Lector (`Labo1_2.java`)

Consulta `matriz_100k.bin` de distintas formas sin cargarlo completo en memoria, usando `RandomAccessFile.seek()` para saltar directo a la posición exacta de cualquier dato (ver el cálculo en [[Formato del archivo|Formato-del-archivo]]).

## Menú de opciones

Al ejecutarlo, se muestra un menú interactivo:

| Opción | Qué hace |
|---|---|
| 1. Leer una fila completa | Todos los valores de una fila específica |
| 2. Leer una columna completa | Todos los valores de una columna, recorriendo todas las filas |
| 3. Leer un intervalo de filas | Varias filas completas, en un rango `[f1, f2]` |
| 4. Leer un intervalo de columnas | Varias columnas, en un rango `[c1, c2]`, para todas las filas |
| 5. Leer un dato específico | Un solo valor, dado `(fila, columna)` |
| 6. Leer un chunk | Submatriz: intervalo de filas **y** de columnas al mismo tiempo |

Todas las entradas se validan contra los límites reales de la matriz (0 a `rows-1` / `cols-1`).

## Nota sobre rendimiento

Los datos están ordenados por filas (*row-major*). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna. El programa avisa esto en consola cuando corresponde.

## Archivos que genera en cada consulta

Cada vez que se elige una opción del menú, el lector **sobrescribe** dos archivos con la información de esa consulta:

### `info_carga.txt`
Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.

### `datos_cargados.txt`
El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio. Con los datos actuales (todo 1, separador 0), este archivo debería contener **exclusivamente el valor `1`**.

> Si `datos_cargados.txt` muestra 0s y 1s mezclados de forma aparentemente aleatoria, el `.bin` no fue generado con la versión actual del formato — ver [[Diagnóstico|Diagnóstico]] para confirmarlo.

## Método central: `leerBitsDeFila`

Toda la lógica de lectura pasa por un único método que, dado un rango de columnas `[c1, c2]` de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta. Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.

---

# Diagnóstico (`Diagnostico.java`)

Herramienta pequeña e independiente para verificar, sin pasar por el menú del [[Lector (Labo1_2)|Lector-Labo1_2]], que `matriz_100k.bin` tiene el formato correcto descrito en [[Formato del archivo|Formato-del-archivo]].

## Qué revisa

1. **Tamaño exacto del archivo** — debe ser `1250100016` bytes. Cualquier otro número indica que el archivo fue generado con otra versión del formato (por ejemplo, una versión anterior con prefijos de longitud, o con datos aleatorios).
2. **Dimensiones guardadas en el header** — `rows` y `cols`, deben ser 100.000 cada una.
3. **Primeros 20 bytes de datos** — deberían ser todos `FF` (ya que cada byte empacado de puros 1s da `11111111`).
4. **Byte separador tras la fila 0** — debe ser `00`.
5. **Primeros bytes de la fila 1** — deben volver a ser `FF`, confirmando que el separador no rompió la alineación de las filas siguientes.

## Cómo correrlo

```bash
javac Diagnostico.java
java Diagnostico
```

## Ejemplo de salida esperada (archivo correcto)

```
Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
```

## Por qué existe esta herramienta

Un error de desalineación en el lector (por ejemplo, asumir un separador donde en realidad el archivo tiene un prefijo de longitud de una versión anterior) produce un patrón de bits que parece aleatorio, aunque los datos reales sean puro 1. Este diagnóstico aísla el problema: revisa el archivo directamente, byte por byte, sin pasar por ninguna lógica de desempaquetado que pueda tener un bug — así se puede confirmar si el problema está en el `.bin` generado o en el código que lo lee.