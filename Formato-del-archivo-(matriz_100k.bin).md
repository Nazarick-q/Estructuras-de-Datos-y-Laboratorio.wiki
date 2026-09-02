Por qué este diseño

Cualquier archivo en disco es, a nivel físico, un vector lineal de bytes — no existe tal cosa como una "matriz" almacenada en 2D de forma nativa. Este formato le da esa estructura mediante una convención explícita: un encabezado con las dimensiones, y filas de longitud fija escritas una tras otra (orden row-major).

Los datos de la matriz solo pueden valer 1. Esto permite usar el byte 0x00 como separador de fila sin ninguna ambigüedad: como ningún dato real puede ser 0, cualquier 0x00 en el archivo es, por definición, un separador — nunca se puede confundir con un dato.

Estructura completa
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
Empaquetado de bits

Cada byte de datos representa 8 valores de la matriz (bit-order 'big', el mismo que usa np.packbits/np.unpackbits de NumPy por defecto): el bit más significativo corresponde a la primera columna del byte, el menos significativo a la última.

Como todo dato vale 1, cada byte de datos completo siempre es 11111111 (0xFF) — nunca puede coincidir con el separador (0x00).

Tamaño esperado

Para 100.000 x 100.000:

bytesPorFila = 100.000 / 8 = 12.500 bytes de datos por fila
rowStride = 12.500 + 1 (separador) = 12.501 bytes por fila
Tamaño total = 16 (header) + 100.000 x 12.501 = 1.250.100.016 bytes (~1.25 GB)

Si el tamaño real del archivo no coincide exactamente con este número, el archivo no fue generado con esta versión del formato (ver página [[Diagnóstico|Diagnóstico]]).

Cálculo de posiciones (acceso aleatorio)

Para llegar directo al dato de la fila f, columna c, sin leer el archivo completo:

byteDentroDeLaFila = c / 8
bitDentroDelByte   = 7 - (c % 8)
offsetEnElArchivo  = 16 + f * rowStride + byteDentroDeLaFila

Esto es lo que permite que el [[Lector (Labo1_2)|Lector-Labo1_2]] use RandomAccessFile.seek() para ir directo a cualquier fila, columna, o rango, sin cargar la matriz completa en memoria.