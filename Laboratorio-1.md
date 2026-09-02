<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Labo1ED — Matriz binaria de 100.000 x 100.000</h1><p>Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas x 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.</p><h2>Contenido de la wiki</h2><ul><li><p><strong>[[Formato del archivo|Formato-del-archivo]]</strong> — cómo está estructurado <code inline="">matriz_100k.bin</code> a nivel de bytes.</p></li><li><p><strong>[[Generador (Labo1ED)|Generador-Labo1ED]]</strong> — cómo se crea la matriz.</p></li><li><p><strong>[[Lector (Labo1_2)|Lector-Labo1_2]]</strong> — cómo se consulta la matriz (menú interactivo).</p></li><li><p><strong>[[Diagnóstico]]</strong> — herramienta para verificar que el archivo binario esté bien formado.</p></li></ul><h2>Resumen rápido</h2>
Componente | Rol
-- | --
Labo1ED.java | Genera matriz_100k.bin
Labo1_2.java | Lee y consulta la matriz de distintas formas
Diagnostico.java | Verifica que el .bin tenga el formato correcto
info_carga.txt | Se regenera en cada consulta: resumen de qué se cargó en RAM
datos_cargados.txt | Se regenera en cada consulta: valores cargados

<p>Las entradas se validan contra los límites de la matriz:</p><pre><code class="language-text">Filas:    0 a rows - 1
Columnas: 0 a cols - 1
</code></pre><h2>Nota sobre rendimiento</h2><p>El archivo está organizado por filas (<em>row-major</em>).</p><p>Leer una fila completa permite realizar una lectura prácticamente secuencial. En cambio, leer una columna requiere saltar entre las diferentes filas del archivo.</p><h2>Archivos generados</h2><p>Cada consulta sobrescribe los siguientes archivos:</p><h3><code inline="">info_carga.txt</code></h3><p>Contiene información sobre la consulta realizada, incluyendo:</p><ul><li><p>operación utilizada</p></li><li><p>filas consultadas</p></li><li><p>columnas consultadas</p></li><li><p>cantidad total de valores</p></li></ul><h3><code inline="">datos_cargados.txt</code></h3><p>Contiene los valores obtenidos durante la consulta.</p><p>Debido a que actualmente todos los valores de la matriz son <code inline="">1</code>, los datos consultados corresponden a valores <code inline="">1</code>.</p><h2>Método <code inline="">leerBitsDeFila</code></h2><p>Este método se encarga de obtener los bits correspondientes a un rango de columnas de una fila.</p><p>Las diferentes operaciones del menú utilizan esta lógica para acceder únicamente a los datos necesarios.</p><hr><h1>4. Diagnóstico (<code inline="">Diagnostico.java</code>)</h1><p>Herramienta independiente para comprobar que <code inline="">matriz_100k.bin</code> tenga el formato esperado.</p><h2>Qué revisa</h2><ol><li><p>Tamaño exacto del archivo.</p></li><li><p>Dimensiones almacenadas en el encabezado.</p></li><li><p>Primeros bytes de datos.</p></li><li><p>Byte separador después de la primera fila.</p></li><li><p>Primeros bytes de la segunda fila.</p></li></ol><h2>Ejemplo de salida esperada</h2><pre><code class="language-text">Tamano exacto: 1250100016 bytes
Esperado:      1250100016 bytes
rows (header): 100000
cols (header): 100000
Primeros 20 bytes de datos (deberian ser FF FF FF...): FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
Byte separador tras fila 0 (deberia ser 00): 00
Primeros 10 bytes de la fila 1 (deberian ser FF): FF FF FF FF FF FF FF FF FF FF
</code></pre><hr><h1>5. Pruebas</h1><p>A continuación se muestran imágenes de las pruebas realizadas en los diferentes escenarios.</p><h2>Crear .Bin</h2><h2>Diagnóstico</h2><h2>Leer archivo</h2><h2>Información cargada (.txt)</h2><h2>Datos cargados (.txt)</h2></body></html><!--EndFragment-->
</body>
</html>