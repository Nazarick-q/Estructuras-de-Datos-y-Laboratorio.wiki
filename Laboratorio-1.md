<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Laboratorio 1 — Matriz binaria de 100.000 x 100.000</h1>
<p>Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas x 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.</p>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#1-resumen-del-proyecto">1. Resumen del proyecto</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#11-componentes">1.1 Componentes</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#12-idea-central">1.2 Idea central</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#2-formato-del-archivo-matriz_100kbin">2. Formato del archivo (<code>matriz_100k.bin</code>)</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#21-por-qu%C3%A9-este-dise%C3%B1o">2.1 Por qué este diseño</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#22-estructura-completa">2.2 Estructura completa</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#23-empaquetado-de-bits">2.3 Empaquetado de bits</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#24-tama%C3%B1o-esperado">2.4 Tamaño esperado</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#25-c%C3%A1lculo-de-posiciones-acceso-aleatorio">2.5 Cálculo de posiciones (acceso aleatorio)</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#3-generador-labo1edjava">3. Generador (<code>Labo1ED.java</code>)</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#31-qu%C3%A9-hace">3.1 Qué hace</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#32-constantes">3.2 Constantes</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#33-por-qu%C3%A9-se-reutiliza-el-mismo-bloque-de-datos">3.3 Por qué se reutiliza el mismo bloque de datos</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#4-lector-labo1_2java">4. Lector (<code>Labo1_2.java</code>)</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#41-men%C3%BA-de-opciones">4.1 Menú de opciones</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#42-nota-sobre-rendimiento">4.2 Nota sobre rendimiento</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#43-archivos-que-genera-en-cada-consulta">4.3 Archivos que genera en cada consulta</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#44-m%C3%A9todo-central-leerbitsdefila">4.4 Método central: <code>leerBitsDeFila</code></a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#5-diagn%C3%B3stico-diagnosticojava">5. Diagnóstico (<code>Diagnostico.java</code>)</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#51-qu%C3%A9-revisa">5.1 Qué revisa</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#52-ejemplo-de-salida-esperada">5.2 Ejemplo de salida esperada</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#53-por-qu%C3%A9-existe-esta-herramienta">5.3 Por qué existe esta herramienta</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#6-pruebas">6. Pruebas</a>
<ul>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#61-crear-bin">6.1 Crear .bin</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#62-diagn%C3%B3stico">6.2 Diagnóstico</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#63-leer-archivo">6.3 Leer archivo</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#64-informaci%C3%B3n-cargada-txt">6.4 Información cargada (.txt)</a></li>
<li><a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#65-datos-cargados-txt">6.5 Datos cargados (.txt)</a></li>
</ul>
</li>
</ul>
<hr>
<h2>1. Resumen del proyecto</h2>
<h3>1.1 Componentes</h3>

Componente | Rol
-- | --
Labo1ED.java | Genera matriz_100k.bin
Labo1_2.java | Lee y consulta la matriz de distintas formas
Diagnostico.java | Verifica que el .bin tenga el formato correcto
info_carga.txt | Se regenera en cada consulta: resumen de qué se cargó en RAM
datos_cargados.txt | Se regenera en cada consulta: los valores cargados


<p>Todas las entradas se validan contra los límites reales de la matriz (0 a <code>rows-1</code> / <code>cols-1</code>).</p>
<h3>4.2 Nota sobre rendimiento</h3>
<p>Los datos están ordenados por filas (<em>row-major</em>). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna. El programa avisa esto en consola cuando corresponde.</p>
<h3>4.3 Archivos que genera en cada consulta</h3>
<p>Cada vez que se elige una opción del menú, el lector <strong>sobrescribe</strong> dos archivos con la información de esa consulta:</p>
<p><strong><code>info_carga.txt</code></strong>
Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.</p>
<p><strong><code>datos_cargados.txt</code></strong>
El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio. Con los datos actuales (todo 1, separador 0), este archivo debería contener <strong>exclusivamente el valor <code>1</code></strong>.</p>
<h3>4.4 Método central: <code>leerBitsDeFila</code></h3>
<p>Toda la lógica de lectura pasa por un único método que, dado un rango de columnas <code>[c1, c2]</code> de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta. Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.</p>
<hr>
<h2>5. Diagnóstico (<code>Diagnostico.java</code>)</h2>
<p>Herramienta pequeña e independiente para verificar, sin pasar por el menú del <a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#4-lector-labo1_2java">4. Lector</a>, que <code>matriz_100k.bin</code> tiene el formato correcto descrito en <a href="https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#2-formato-del-archivo-matriz_100kbin">2. Formato del archivo</a>.</p>
<h3>5.1 Qué revisa</h3>
<ol>
<li><strong>Tamaño exacto del archivo</strong> — debe ser <code>1250100016</code> bytes. Cualquier otro número indica que el archivo fue generado con otra versión del formato (por ejemplo, una versión anterior con prefijos de longitud, o con datos aleatorios).</li>
<li><strong>Dimensiones guardadas en el header</strong> — <code>rows</code> y <code>cols</code>, deben ser 100.000 cada una.</li>
<li><strong>Primeros 20 bytes de datos</strong> — deberían ser todos <code>FF</code> (ya que cada byte empacado de puros 1s da <code>11111111</code>).</li>
<li><strong>Byte separador tras la fila 0</strong> — debe ser <code>00</code>.</li>
<li><strong>Primeros bytes de la fila 1</strong> — deben volver a ser <code>FF</code>, confirmando que el separador no rompió la alineación de las filas siguientes.</li>
</ol>
<h3>5.2 Ejemplo de salida esperada</h3>
<p>Archivo correcto:</p>
<pre><code>Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
</code></pre>
<h3>5.3 Por qué existe esta herramienta</h3>
<p>Un error de desalineación en el lector (por ejemplo, asumir un separador donde en realidad el archivo tiene un prefijo de longitud de una versión anterior) produce un patrón de bits que parece aleatorio, aunque los datos reales sean puro 1. Este diagnóstico aísla el problema: revisa el archivo directamente, byte por byte, sin pasar por ninguna lógica de desempaquetado que pueda tener un bug — así se puede confirmar si el problema está en el <code>.bin</code> generado o en el código que lo lee, principalmente creado para verificar un error durante el refinamiento de Labo1ED.java.</p>
<hr>
<h2>6. Pruebas</h2>
<p>A continuación se adjuntan imágenes de consola y .txt generados en los diferentes escenarios.</p>
<h3>6.1 Crear .bin</h3>
&lt;img width="673" height="557" alt="image" src="https://github.com/user-attachments/assets/2eb1a276-b165-4b43-bda8-d0816979f4bb" /&gt;
<h3>6.2 Diagnóstico</h3>
&lt;img width="836" height="242" alt="image" src="https://github.com/user-attachments/assets/d9409eb3-f85c-4a70-a050-d2dd3e8c58be" /&gt;
<h3>6.3 Leer archivo</h3>
&lt;img width="464" height="387" alt="image" src="https://github.com/user-attachments/assets/298c30b5-9903-497a-b7d5-a61cddd220dd" /&gt;
<h3>6.4 Información cargada (.txt)</h3>
&lt;img width="369" height="151" alt="image" src="https://github.com/user-attachments/assets/57183a04-dc30-465b-8260-e11c4e0a5bee" /&gt;
<h3>6.5 Datos cargados (.txt)</h3>
&lt;img width="203" height="232" alt="image" src="https://github.com/user-attachments/assets/0ba6aa84-3d6e-45ff-9b14-408fbc7b940a" /&gt;</body></html><!--EndFragment-->
</body>
</html># Laboratorio 1 — Matriz binaria de 100.000 x 100.000

Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas x 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.

## Índice

- [[1. Resumen del proyecto](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#1-resumen-del-proyecto)](#1-resumen-del-proyecto)
  - [[1.1 Componentes](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#11-componentes)](#11-componentes)
  - [[1.2 Idea central](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#12-idea-central)](#12-idea-central)
- [2. Formato del archivo (`matriz_100k.bin`)](#2-formato-del-archivo-matriz_100kbin)
  - [[2.1 Por qué este diseño](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#21-por-qu%C3%A9-este-dise%C3%B1o)](#21-por-qué-este-diseño)
  - [[2.2 Estructura completa](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#22-estructura-completa)](#22-estructura-completa)
  - [[2.3 Empaquetado de bits](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#23-empaquetado-de-bits)](#23-empaquetado-de-bits)
  - [[2.4 Tamaño esperado](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#24-tama%C3%B1o-esperado)](#24-tamaño-esperado)
  - [[2.5 Cálculo de posiciones (acceso aleatorio)](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#25-c%C3%A1lculo-de-posiciones-acceso-aleatorio)](#25-cálculo-de-posiciones-acceso-aleatorio)
- [3. Generador (`Labo1ED.java`)](#3-generador-labo1edjava)
  - [[3.1 Qué hace](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#31-qu%C3%A9-hace)](#31-qué-hace)
  - [[3.2 Constantes](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#32-constantes)](#32-constantes)
  - [[3.3 Por qué se reutiliza el mismo bloque de datos](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#33-por-qu%C3%A9-se-reutiliza-el-mismo-bloque-de-datos)](#33-por-qué-se-reutiliza-el-mismo-bloque-de-datos)
- [4. Lector (`Labo1_2.java`)](#4-lector-labo1_2java)
  - [[4.1 Menú de opciones](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#41-men%C3%BA-de-opciones)](#41-menú-de-opciones)
  - [[4.2 Nota sobre rendimiento](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#42-nota-sobre-rendimiento)](#42-nota-sobre-rendimiento)
  - [[4.3 Archivos que genera en cada consulta](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#43-archivos-que-genera-en-cada-consulta)](#43-archivos-que-genera-en-cada-consulta)
  - [4.4 Método central: `leerBitsDeFila`](#44-método-central-leerbitsdefila)
- [5. Diagnóstico (`Diagnostico.java`)](#5-diagnóstico-diagnosticojava)
  - [[5.1 Qué revisa](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#51-qu%C3%A9-revisa)](#51-qué-revisa)
  - [[5.2 Ejemplo de salida esperada](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#52-ejemplo-de-salida-esperada)](#52-ejemplo-de-salida-esperada)
  - [[5.3 Por qué existe esta herramienta](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#53-por-qu%C3%A9-existe-esta-herramienta)](#53-por-qué-existe-esta-herramienta)
- [[6. Pruebas](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#6-pruebas)](#6-pruebas)
  - [[6.1 Crear .bin](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#61-crear-bin)](#61-crear-bin)
  - [[6.2 Diagnóstico](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#62-diagn%C3%B3stico)](#62-diagnóstico)
  - [[6.3 Leer archivo](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#63-leer-archivo)](#63-leer-archivo)
  - [[6.4 Información cargada (.txt)](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#64-informaci%C3%B3n-cargada-txt)](#64-información-cargada-txt)
  - [[6.5 Datos cargados (.txt)](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#65-datos-cargados-txt)](#65-datos-cargados-txt)

---

## 1. Resumen del proyecto

### 1.1 Componentes

| Componente | Rol |
|---|---|
| Labo1ED.java | Genera matriz_100k.bin |
| Labo1_2.java | Lee y consulta la matriz de distintas formas |
| Diagnostico.java | Verifica que el .bin tenga el formato correcto |
| info_carga.txt | Se regenera en cada consulta: resumen de qué se cargó en RAM |
| datos_cargados.txt | Se regenera en cada consulta: los valores cargados |

### 1.2 Idea central

Un archivo en disco es, físicamente, siempre una secuencia lineal de bytes — no existe una "matriz real" almacenada como tal. Este proyecto construye la estructura de matriz mediante convención: un encabezado con las dimensiones, seguido de filas empacadas en bits en orden *row-major*, cada una delimitada por un byte separador reconocible sin ambigüedad.

---

## 2. Formato del archivo (`matriz_100k.bin`)

### 2.1 Por qué este diseño

Cualquier archivo en disco es, a nivel físico, un vector lineal de bytes — no existe tal cosa como una "matriz" almacenada en 2D de forma nativa. Este formato le da esa estructura mediante una convención explícita: un encabezado con las dimensiones, y filas de longitud fija escritas una tras otra (orden *row-major*).

Los datos de la matriz solo pueden valer **1**. Esto permite usar el byte **0x00 como separador de fila** sin ninguna ambigüedad: como ningún dato real puede ser 0, cualquier 0x00 en el archivo es, por definición, un separador — nunca se puede confundir con un dato.

### 2.2 Estructura completa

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

### 2.3 Empaquetado de bits

Cada byte de datos representa 8 valores de la matriz (bit-order `'big'`, el mismo que usa `np.packbits`/`np.unpackbits` de NumPy por defecto): el bit más significativo corresponde a la primera columna del byte, el menos significativo a la última.

Como todo dato vale 1, cada byte de datos completo siempre es `11111111` (0xFF) — nunca puede coincidir con el separador (`0x00`).

### 2.4 Tamaño esperado

Para 100.000 x 100.000:

- `bytesPorFila` = 100.000 / 8 = 12.500 bytes de datos por fila
- `rowStride` = 12.500 + 1 (separador) = 12.501 bytes por fila
- Tamaño total = 16 (header) + 100.000 x 12.501 = **1.250.100.016 bytes** (~1.25 GB)

Si el tamaño real del archivo no coincide exactamente con este número, el archivo podría estar generando un error (ver [[5. Diagnóstico](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#5-diagn%C3%B3stico-diagnosticojava)](#5-diagnóstico-diagnosticojava)).

### 2.5 Cálculo de posiciones (acceso aleatorio)

Para llegar directo al dato de la fila `f`, columna `c`, sin leer el archivo completo:

```
byteDentroDeLaFila = c / 8
bitDentroDelByte   = 7 - (c % 8)
offsetEnElArchivo  = 16 + f * rowStride + byteDentroDeLaFila
```

Esto es lo que permite que el [[4. Lector](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#4-lector-labo1_2java)](#4-lector-labo1_2java) use `RandomAccessFile.seek()` para ir directo a cualquier fila, columna, o rango, sin cargar la matriz completa en memoria.

---

## 3. Generador (`Labo1ED.java`)

Genera `matriz_100k.bin` siguiendo el formato descrito en [[2. Formato del archivo](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#2-formato-del-archivo-matriz_100kbin)](#2-formato-del-archivo-matriz_100kbin).

### 3.1 Qué hace

1. Escribe el header (16 bytes: `rows`, `cols` como `int64` little-endian).
2. Como **todo dato vale 1**, arma una sola vez un arreglo de `bytesPorFila` bytes lleno de `0xFF` (equivalente a 8 datos en 1 dentro de cada byte) y lo reutiliza para las 100.000 filas.
3. Por cada fila: escribe ese bloque de datos, seguido de 1 byte separador (`0x00`).
4. Imprime progreso cada 5.000 filas, y al final el tiempo total y el tamaño en disco.

### 3.2 Constantes

| Constante | Valor | Descripción |
|---|---|---|
| ROWS | 100.000 | Número de filas |
| COLS | 100.000 | Número de columnas |
| ARCHIVO | matriz_100k.bin | Nombre del archivo de salida |
| VALOR_SEPARADOR | 0 | Byte reservado exclusivamente como separador |
| HEADER_SIZE | 16 | Tamaño del encabezado en bytes |

Al correr el programa debe imprimir algo como:

```
Listo en X.X s
Tamano en disco: 1.25 GB
```

Si el tamaño impreso no es ~1.25 GB, algo salió mal — revisa la sección [[5. Diagnóstico](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#5-diagn%C3%B3stico-diagnosticojava)](#5-diagnóstico-diagnosticojava).

### 3.3 Por qué se reutiliza el mismo bloque de datos

Como cada dato de la matriz vale siempre 1, cada byte de datos empacado da siempre el mismo resultado (`0xFF`). No hay necesidad de generar cada fila por separado ni de usar aleatoriedad — se arma el bloque una vez y se escribe 100.000 veces, lo que además hace la generación mucho más rápida.

---

## 4. Lector (`Labo1_2.java`)

Consulta `matriz_100k.bin` de distintas formas sin cargarlo completo en memoria, usando `RandomAccessFile.seek()` para saltar directo a la posición exacta de cualquier dato (ver el cálculo en [[2.5 Cálculo de posiciones](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#25-c%C3%A1lculo-de-posiciones-acceso-aleatorio)](#25-cálculo-de-posiciones-acceso-aleatorio)).

### 4.1 Menú de opciones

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

### 4.2 Nota sobre rendimiento

Los datos están ordenados por filas (*row-major*). Leer una fila completa es 1 sola lectura secuencial; leer una columna completa requiere 1 lectura por cada fila (100.000 lecturas) porque hay que "saltar" entre filas para juntar los valores de esa columna. El programa avisa esto en consola cuando corresponde.

### 4.3 Archivos que genera en cada consulta

Cada vez que se elige una opción del menú, el lector **sobrescribe** dos archivos con la información de esa consulta:

**`info_carga.txt`**
Resumen de lo cargado en RAM: qué operación se hizo, cuántas filas y cuáles (rango de índices), cuántas columnas y cuáles, y el total de valores.

**`datos_cargados.txt`**
El contenido completo cargado en esa consulta — una fila por línea, valores separados por espacio. Con los datos actuales (todo 1, separador 0), este archivo debería contener **exclusivamente el valor `1`**.

### 4.4 Método central: `leerBitsDeFila`

Toda la lógica de lectura pasa por un único método que, dado un rango de columnas `[c1, c2]` de una fila, calcula qué bytes empacados hay que traer del disco y desempaqueta solo esos bits — sin leer nunca la fila completa si no hace falta. Las 6 operaciones del menú son, en el fondo, distintas formas de llamar a este mismo método.

---

## 5. Diagnóstico (`Diagnostico.java`)

Herramienta pequeña e independiente para verificar, sin pasar por el menú del [[4. Lector](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#4-lector-labo1_2java)](#4-lector-labo1_2java), que `matriz_100k.bin` tiene el formato correcto descrito en [[2. Formato del archivo](https://claude.ai/chat/84ef1980-8882-4351-ab3c-4f75d62dcf5f#2-formato-del-archivo-matriz_100kbin)](#2-formato-del-archivo-matriz_100kbin).

### 5.1 Qué revisa

1. **Tamaño exacto del archivo** — debe ser `1250100016` bytes. Cualquier otro número indica que el archivo fue generado con otra versión del formato (por ejemplo, una versión anterior con prefijos de longitud, o con datos aleatorios).
2. **Dimensiones guardadas en el header** — `rows` y `cols`, deben ser 100.000 cada una.
3. **Primeros 20 bytes de datos** — deberían ser todos `FF` (ya que cada byte empacado de puros 1s da `11111111`).
4. **Byte separador tras la fila 0** — debe ser `00`.
5. **Primeros bytes de la fila 1** — deben volver a ser `FF`, confirmando que el separador no rompió la alineación de las filas siguientes.

### 5.2 Ejemplo de salida esperada

Archivo correcto:

```
Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
```

### 5.3 Por qué existe esta herramienta

Un error de desalineación en el lector (por ejemplo, asumir un separador donde en realidad el archivo tiene un prefijo de longitud de una versión anterior) produce un patrón de bits que parece aleatorio, aunque los datos reales sean puro 1. Este diagnóstico aísla el problema: revisa el archivo directamente, byte por byte, sin pasar por ninguna lógica de desempaquetado que pueda tener un bug — así se puede confirmar si el problema está en el `.bin` generado o en el código que lo lee, principalmente creado para verificar un error durante el refinamiento de Labo1ED.java.

---

## 6. Pruebas

A continuación se adjuntan imágenes de consola y .txt generados en los diferentes escenarios.

### 6.1 Crear .bin

<img width="673" height="557" alt="image" src="https://github.com/user-attachments/assets/2eb1a276-b165-4b43-bda8-d0816979f4bb" />

### 6.2 Diagnóstico

<img width="836" height="242" alt="image" src="https://github.com/user-attachments/assets/d9409eb3-f85c-4a70-a050-d2dd3e8c58be" />

### 6.3 Leer archivo

<img width="464" height="387" alt="image" src="https://github.com/user-attachments/assets/298c30b5-9903-497a-b7d5-a61cddd220dd" />

### 6.4 Información cargada (.txt)

<img width="369" height="151" alt="image" src="https://github.com/user-attachments/assets/57183a04-dc30-465b-8260-e11c4e0a5bee" />

### 6.5 Datos cargados (.txt)

<img width="203" height="232" alt="image" src="https://github.com/user-attachments/assets/0ba6aa84-3d6e-45ff-9b14-408fbc7b940a" />