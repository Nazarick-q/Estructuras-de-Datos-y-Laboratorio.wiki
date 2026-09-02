<html>
<body>
<!--StartFragment--><h1 dir="ltr">Labo1ED — Matriz binaria de 100.000 x 100.000</h1>

<p dir="ltr">Este proyecto genera, almacena y consulta una matriz binaria masiva (100.000 filas x 100.000 columnas) usando un formato de archivo compacto y de acceso aleatorio eficiente, sin necesidad de cargar la matriz completa en memoria.</p>

<h2 dir="ltr">Contenido de la wiki</h2>

<ul dir="ltr">
<li><strong>[[Formato del archivo|Formato-del-archivo]]</strong> — cómo está estructurado <code>matriz_100k.bin</code> a nivel de bytes.</li>
<li><strong>[[Generador (Labo1ED)|Generador-Labo1ED]]</strong> — cómo se crea la matriz.</li>
<li><strong>[[Lector (Labo1_2)|Lector-Labo1_2]]</strong> — cómo se consulta la matriz (menú interactivo).</li>
<li><strong>[[Diagnóstico]]</strong> — herramienta para verificar que el archivo binario esté bien formado.</li>
</ul>

<h2 dir="ltr">Resumen rápido</h2>

<div dir="ltr">
Componente | Rol
-- | --
Labo1ED.java | Genera matriz_100k.bin
Labo1_2.java | Lee y consulta la matriz de distintas formas
Diagnostico.java | Verifica que el .bin tenga el formato correcto
info_carga.txt | Se regenera en cada consulta: resumen de qué se cargó en RAM
datos_cargados.txt | Se regenera en cada consulta: los valores cargados

</div>

<h2 dir="ltr">Idea central del proyecto</h2>

<p dir="ltr">Un archivo en disco es, físicamente, siempre una secuencia lineal de bytes — no existe una "matriz real" almacenada como tal. Este proyecto construye la estructura de matriz mediante convención: un encabezado con las dimensiones, seguido de filas empacadas en bits en orden <em>row-major</em>, cada una delimitada por un byte separador reconocible sin ambigüedad.</p><!--EndFragment-->
</body>
</html>