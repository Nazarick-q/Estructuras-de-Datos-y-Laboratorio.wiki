# Laboratorio 3 — Sistema de Búsqueda

Este proyecto implementa y evalúa un sistema para administrar registros de estudiantes. Su propósito es contrastar la complejidad algorítmica teórica ($O(N)$, $O(\log N)$, $O(N^2) $) con el rendimiento empírico real, usando tres estructuras de almacenamiento: una **Lista mantenida en orden**, un **Árbol Binario de Búsqueda (ABB)** y un **Árbol B+**.

## Contenido de la wiki

- **Estructuras de datos** — reglas de implementación de cada estructura y código clave.
- **Motor Estadístico** — cómo se mide el tiempo y qué estadísticos se reportan.
- **Condiciones de evaluación** — cómo se construyen los escenarios de prueba.
- **Experimentos** — los pasos que ejecuta el programa principal.
- **Resultados agregados (CSV)** — formato y columnas del archivo de resultados.
- **Pruebas y Gráficas** — evidencia visual y conclusiones por estructura.
- **Limitaciones** — qué puede y qué no puede concluirse de estos experimentos.

## Resumen rápido

| Operación | Mejor en este experimento | Peor en este experimento | Observación clave |
|---|---|---|---|
| Inserción | Lista con inserción ordenada | ABB con inserción ordenada (cuadrático); Lista y B+ con inserción aleatoria (N grande) | La lista pasa de ser la mejor a una de las peores según el orden de entrada |
| Búsqueda | Lista y B+ (cientos de nanosegundos) | ABB con inserción ordenada | El ABB ordenado se degrada a $O(N)$ |
| Listar | Lista | ABB (10 a 80 veces más tiempo por elemento) | En este rango ninguna curva es estrictamente lineal; el costo por elemento sube con $N$ |

Todos los resultados corresponden a $N$ entre 1.000 y 20.000.

## Archivos de esta carpeta

| Archivo | Rol |
| --- | --- |
| `lab3.py` | Script principal: implementación de las estructuras (Lista, ABB, B+), motor de medición y generación de gráficas. |
| `grafica_1_insercion.png` | Tiempo total de construcción (inserción masiva) frente al tamaño de entrada $N$. |
| `grafica_2_busqueda.png` | Tiempo promedio por búsqueda (escala logarítmica en el eje Y) frente a $N$. |
| `grafica_3_listar.png` | Tiempo de recuperar todos los registros en orden ascendente frente a $N$. |
| `resultados_laboratorio.csv` | Resultados agregados en formato largo (promedio, mediana y desviación estándar por configuración). |

## Idea central del proyecto

Evaluar estructuras de datos no consiste solo en programarlas, sino en medir cómo **escalan** cuando los datos crecen. Teóricamente, una búsqueda en una estructura ordenada o en un árbol balanceado toma $O(\log N)$. Este laboratorio muestra empíricamente dos cosas:

1. Un ABB sin auto-balanceo puede colapsar a $O(N)$ en búsqueda y $O(N^2)$ en construcción cuando recibe los datos en secuencia.
2. El costo real depende también de las constantes de implementación y de la memoria (funciones escritas en C frente a recursión en Python, localidad de caché), no solo de la complejidad asintótica.

---

# 1. Estructuras del sistema y Código Clave

## Reglas de implementación

### 1. Lista (mantenida en orden)

Mantiene dos arreglos paralelos (`ids` y `estudiantes`) siempre ordenados por ID. Usa `bisect` (implementado en C) para encontrar la posición en $O(\log N)$, pero cada inserción desplaza en memoria los elementos a su derecha en ambos arreglos, lo que cuesta $O(N)$. Si los IDs llegan ya ordenados, la posición siempre es el final y no hay desplazamiento.

<pre><code>def insertar(self, estudiante):
    idx = bisect.bisect_left(self.ids, estudiante.id)
    self.ids.insert(idx, estudiante.id)
    self.estudiantes.insert(idx, estudiante)

def buscar(self, id_estudiante):
    idx = bisect.bisect_left(self.ids, id_estudiante)
    if idx &lt; len(self.ids) and self.ids[idx] == id_estudiante:
        return self.estudiantes[idx]
    return None

def listar(self):
    return list(self.estudiantes)  # copia del arreglo, ya está ordenado
</code></pre>

### 2. Árbol Binario de Búsqueda (ABB)

Implementado de forma **recursiva** en Python puro (inserción, búsqueda y recorrido inorden). Como un ABB degenerado puede tener una profundidad de miles de niveles, el script sube el límite de recursión con `sys.setrecursionlimit(50000)`.

<pre><code>def _buscar_recursivo(self, nodo, id_estudiante):
    if nodo is None or nodo.estudiante.id == id_estudiante:
        return nodo.estudiante if nodo else None
    if id_estudiante &lt; nodo.estudiante.id:
        return self._buscar_recursivo(nodo.izq, id_estudiante)
    return self._buscar_recursivo(nodo.der, id_estudiante)
</code></pre>

No tiene auto-balanceo: $O(\log N)$ en promedio con datos aleatorios y $O(N)$ en el peor caso (datos insertados en orden).

### 3. Árbol B+

Configurado con `grado=32`: cada nodo admite hasta 63 claves y 64 hijos. Los registros se almacenan **exclusivamente en las hojas**, que están enlazadas entre sí para facilitar el listado. Las divisiones de nodos llenos se hacen de forma preventiva al descender durante la inserción. La búsqueda usa `bisect` dentro de cada nodo.

<pre><code>def listar(self):
    resultado = []
    nodo = self.raiz
    while not nodo.hoja:
        nodo = nodo.hijos[0]
    while nodo:
        resultado.extend(nodo.valores)
        nodo = nodo.siguiente
    return resultado
</code></pre>

---

# 2. Motor Estadístico

Las operaciones medidas toman fracciones de microsegundo, por lo que un cronómetro simple no es suficiente. El script usa `time.perf_counter` con el siguiente esquema.

## Escalado dinámico de repeticiones

Se mide en **5 bloques independientes**. Si el bloque promedio dura menos de 1 segundo, se duplica el número de repeticiones y se vuelve a medir. Así se diluye la interferencia del sistema operativo y la resolución del reloj.

<pre><code>repeticiones = 1
while True:
    tiempos = []
    for _ in range(5):
        # ... se acumula el tiempo de `repeticiones` ejecuciones ...
        tiempos.append(tiempo_acumulado)

    promedio_ciclo = sum(tiempos) / 5
    if promedio_ciclo &gt;= 1.0:   # umbral mínimo de 1 segundo
        t_ops = [t / repeticiones for t in tiempos]
        return statistics.mean(t_ops), statistics.median(t_ops), statistics.stdev(t_ops)
    repeticiones *= 2
</code></pre>

- **Inserción:** la creación de la estructura vacía queda fuera del tiempo medido; solo se cronometran las $N$ inserciones.
- **Búsqueda:** el tiempo se divide entre `repeticiones × M` para obtener el tiempo promedio por búsqueda.
- **Listar:** se mide una llamada completa a `listar()`.

## Estadísticos reportados

Para cada configuración se calculan el **promedio**, la **mediana** y la **desviación estándar** de los 5 bloques. Las gráficas muestran el **promedio**, y las barras de error representan la **desviación estándar**. La mediana se conserva en el CSV para detectar valores atípicos.

## Recolector de basura

El script **no desactiva** el recolector de basura de Python. Los árboles crean muchos objetos, por lo que el GC puede agregar ruido a las mediciones de inserción (ver sección de limitaciones).

---

# 3. Condiciones de Evaluación

## Orden de inserción

En toda la wiki, "aleatorio" y "ordenado" se refieren al **orden en que se insertan los IDs** (1 a $N$, barajados o en secuencia). El efecto de ese orden cambia según la estructura:

* **ABB:** los IDs ordenados son su **peor caso**. Anulan la ramificación y convierten el árbol en una cadena de complejidad $O(N)$.
* **Lista:** los IDs ordenados son su **mejor caso** de inserción (siempre se agrega al final), y los aleatorios son el peor, por el desplazamiento de memoria.
* **B+:** se mantiene balanceado en ambos casos; el orden solo cambia el patrón de divisiones.

## Parámetros de los datos

* **Tamaños:** $N \in \{1000, 5000, 10000, 20000\}$.
* **Estudiantes:** el ID es lo único que varía; el resto de campos son fijos (nombre `Est_<id>`, edad 20, promedio 4.0), porque las operaciones solo dependen del ID.
* **Semilla:** `random.seed(42)`, para reproducir los datos generados (no los tiempos exactos).

## Búsquedas

Se ejecutan $M = 1000$ búsquedas por configuración: **500 aciertos y 500 fallos** (si $N$ < 500, los aciertos se limitan a $N$). Los IDs fallidos se toman de `range(2N, 3N)`, es decir, son siempre **mayores que el máximo ID**. Por eso cada búsqueda fallida recorre el extremo derecho de la estructura. En el ABB ordenado, ese extremo es la cadena completa.

## ABB con inserción ordenada

Solo se mide hasta $N = 5000$ (el script omite $N$ > 5000 para esa combinación) para ahorrar tiempo de ejecución: el costo de construcción es cuadrático y ya llega a 1.5 s por construcción en $N$ = 5.000. Extrapolando, $N$ = 20.000 rondaría ~25 s por construcción (estimación, no medición).

---

# 4. Experimentos

El ciclo principal evalúa las tres estructuras con inserción aleatoria y ordenada.

| Paso | Qué hace | Qué demuestra |
|---|---|---|
| 1 | Generación de datos | Crea estudiantes con IDs barajados o secuenciales y selecciona las 1000 búsquedas. |
| 2 | Medición de inserción | Mide el tiempo de construir la estructura vacía agregando los $N$ elementos. |
| 3 | Medición de búsqueda | Ejecuta las consultas (con y sin éxito) y calcula el tiempo unitario. |
| 4 | Medición de listado | Recupera todos los datos en orden ascendente, equivalente a un `SELECT * ORDER BY id`. |
| 5 | Exportación y graficado | Guarda los resultados en CSV y genera las tres gráficas. |

Nota: la curva de **ABB (ordenado)** se excluye a propósito de la gráfica de inserción para mantener legible la escala. Sus mediciones para $N$ = 1.000 y 5.000 sí están en el CSV y se resumen en la sección 6.

---

# 5. Resultados Agregados y Reproducibilidad

El script exporta las métricas a `resultados_laboratorio.csv` en formato largo (*Tidy Data*): cada configuración (estructura, orden, $N$, operación) ocupa una fila independiente. El archivo tiene **66 filas de datos** (3 estructuras × 2 órdenes × 4 tamaños × 3 operaciones, menos las 6 filas del ABB ordenado con $N$ = 10.000 y 20.000, que no se midieron). Cada fila contiene los **estadísticos agregados** de los 5 bloques, no las 5 mediciones individuales. Esto permite auditar los números detrás de las gráficas o importarlos a Excel, R o Pandas.

### Columnas

* **`Estructura`**: `Lista`, `ABB` o `BPlus`.
* **`Ordenamiento`**: orden de inserción de los IDs (`aleatorio` u `ordenado`).
* **`N`**: cantidad de estudiantes (1000, 5000, 10000, 20000).
* **`Metrica`**: operación medida (`insercion`, `busqueda` o `listar`).
* **`Promedio`**: media aritmética del tiempo, en segundos, sobre los 5 bloques.
* **`Mediana`**: valor central de los 5 bloques; junto al promedio permite detectar valores atípicos.
* **`StdDev`**: desviación estándar de los 5 bloques.

### Ejemplo (primeras filas del archivo)

<pre><code>Estructura,Ordenamiento,N,Metrica,Promedio,Mediana,StdDev
Lista,aleatorio,1000,insercion,0.0005606369629063579,0.0005558708496344877,7.097636148477109e-05
Lista,aleatorio,1000,busqueda,2.588350878816925e-07,2.6836635738014535e-07,1.8030149061873862e-08
Lista,aleatorio,1000,listar,7.672154235482954e-06,8.13882065192617e-06,1.0139270464152412e-06
ABB,aleatorio,1000,insercion,0.001241041699182688,0.0012526864258219916,7.206400089307319e-05
</code></pre>

---

# 6. Pruebas, Resultados y Gráficas

A continuación se analizan los comportamientos revelados en las gráficas. Todas cubren $N$ entre 1.000 y 20.000, por lo que las conclusiones valen para ese rango y no deben extrapolarse sin más a tamaños mayores. Las barras de error de las gráficas son la desviación estándar de 5 bloques, que en casi todos los casos es del 13 % del promedio o menos.

## Inserción (escala lineal)

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/3e5af549-f166-45d0-9f19-ce9a9422d20b" />

Mide el tiempo total de construcción del sistema.
* **Lista con inserción aleatoria:** se vuelve dramáticamente lenta. Como la lista se mantiene ordenada, cada elemento se inserta en una posición intermedia y desplaza la memoria (en dos arreglos), lo que genera un crecimiento cercano a $O(N^2)$.
* **Lista con inserción ordenada:** es la más rápida de las curvas graficadas, con crecimiento casi lineal, porque cada elemento llega en su posición final y se agrega al final del arreglo.
* **Árboles:** el ABB con datos aleatorios y el B+ crecen aproximadamente en $O(N \log N)$ (el B+ ordenado de forma ligeramente superlineal). El ABB con datos ordenados se degenera en una cadena y alcanza $O(N^2)$; por eso solo se midió hasta $N$ = 5.000 y se excluye de esta gráfica. El B+ tiene un costo de construcción alto con datos aleatorios por las divisiones de nodos grandes en posiciones arbitrarias.

**Conclusiones por estructura:**
* **Lista (inserción ordenada):** es la mejor curva de la gráfica (~0.00015 s en $N$ = 1.000, ~0.00087 s en $N$ = 5.000, ~0.0030 s en $N$ = 10.000 y ~0.0063 s en $N$ = 20.000). Su crecimiento es casi lineal, con una pendiente log-log de ~1.3.
* **Lista (inserción aleatoria):** crece de forma cuadrática o peor (~0.00056 s en $N$ = 1.000, ~0.0040 s en $N$ = 5.000, ~0.0125 s en $N$ = 10.000 y ~0.130 s en $N$ = 20.000). En $N$ = 20.000 es unas 20 veces más lenta que con datos ordenados. El tiempo por inserción pasa de ~1.2 µs ($N$ = 10.000) a ~6.5 µs ($N$ = 20.000): un salto de ~10 veces para el doble de $N$, mayor al ×4 que daría un crecimiento cuadrático puro. La desviación estándar es solo ~6 % del promedio, así que no es ruido, sino un efecto sistemático. Una hipótesis plausible es que a ese tamaño los dos arreglos dejan de caber en la caché del procesador y el desplazamiento de memoria se encarece, pero no se verificó.
* **ABB (inserción ordenada):** no aparece en esta gráfica. Sus mediciones son 0.054 s en $N$ = 1.000 y 1.55 s en $N$ = 5.000: un aumento de ×28 para ×5 de $N$ (pendiente log-log ≈ 2.1), es decir, cuadrático. Ya en $N$ = 1.000 es unas 44 veces más lento que el ABB con inserción aleatoria. Al recibir datos en secuencia el árbol se degenera en una cadena y cada inserción recorre todos los nodos anteriores.
* **ABB (inserción aleatoria):** tiene costo intermedio (~0.0012 s en $N$ = 1.000, ~0.0068 s en $N$ = 5.000, ~0.019 s en $N$ = 10.000 y ~0.049 s en $N$ = 20.000) y comportamiento tipo $O(N \log N)$. Escala mejor que la lista con inserción aleatoria, pero cuesta más que la lista con inserción ordenada.
* **B+ (inserción ordenada):** es mucho mejor que con datos aleatorios (~0.00039 s en $N$ = 1.000, ~0.0021 s en $N$ = 5.000, ~0.0081 s en $N$ = 10.000 y ~0.0217 s en $N$ = 20.000). Crece de forma ligeramente superlineal (pendiente log-log ≈ 1.35) y en $N$ = 20.000 cuesta unas 3.4 veces lo que la lista con inserción ordenada. Al llegar las llaves en secuencia, las divisiones ocurren siempre en el extremo derecho del árbol.
* **B+ (inserción aleatoria):** es la más lenta de las curvas graficadas entre $N$ = 1.000 y 10.000 (~0.0041 s, ~0.0151 s y ~0.0554 s), por las divisiones de nodos en posiciones arbitrarias. En $N$ = 20.000 (~0.127 s) queda al nivel de la lista con inserción aleatoria (~0.130 s) y unas 6 veces por encima del B+ con inserción ordenada.

## Búsqueda (escala logarítmica en el eje Y)

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/6305ba42-346b-442b-a9e1-04fb4868743f" />

* **El colapso estructural:** la línea del **ABB (ordenado)** se separa del grupo y se dispara hacia arriba. Demuestra cómo un árbol sin auto-balanceo se degrada a $O(N)$ al recibir datos en secuencia: ~1.1·10⁻⁴ s en $N$ = 1.000 y ~4.0·10⁻⁴ s en $N$ = 5.000. Queda unos dos órdenes de magnitud por encima del resto.
* **Crecimiento lento del resto:** la Lista, el ABB (aleatorio) y el B+ crecen muy lentamente en el rango probado ($N \le 20000$), de forma consistente con $O(\log N)$. La Lista y el B+ se mantienen en cientos de nanosegundos y el ABB (aleatorio) en torno a 1 microsegundo, con la mezcla de búsquedas exitosas y fallidas. Con un rango de $N$ tan acotado, esta casi horizontalidad no permite distinguir con certeza entre $O(\log N)$ y $O(1)$. Además, en varias curvas el tiempo baja de $N$ = 1.000 a $N$ = 5.000 (por ejemplo, el ABB aleatorio pasa de 1.24·10⁻⁶ s a 0.74·10⁻⁶ s), lo que indica que a estos tamaños pesan efectos de memoria y no solo $\log N$.
* **Constantes de implementación:** la Lista y el B+ usan `bisect`, implementado en C, mientras que el ABB usa recursión en Python puro. Parte de la diferencia de velocidad entre ellos se debe a esto y no solo a la estructura (ver Limitaciones).

**Conclusiones por estructura:**
* **Lista (inserción ordenada):** es de las más rápidas (~1.6·10⁻⁷ s en $N$ = 1.000 y ~3.5·10⁻⁷ s en $N$ = 20.000) y crece muy suave, consistente con $O(\log N)$.
* **Lista (inserción aleatoria):** tiene el mismo comportamiento (~2–3.5·10⁻⁷ s) y se superpone casi por completo con la versión ordenada. Es esperable: la lista se mantiene ordenada en ambos casos, así que la búsqueda no depende del orden de inserción.
* **ABB (inserción ordenada):** es la peor curva de la gráfica y crece de forma aproximadamente lineal (×3.6 para ×5 de $N$). La curva termina en $N$ = 5.000 porque no se midió más allá. En $N$ = 1.000 su desviación es de ~25 % del promedio, la más alta de todo el experimento. Confirma la degradación a $O(N)$.
* **ABB (inserción aleatoria):** es estable (~0.74·10⁻⁶ a 1.5·10⁻⁶ s) y consistente con $O(\log N)$, pero entre ~2.4 y ~7.7 veces más lento que la lista y el B+ según el tamaño (en $N$ = 20.000: ~4 veces la lista y ~2.5 veces el B+). Esa diferencia se explica en buena parte por el costo de las llamadas recursivas en Python frente a `bisect` en C, además de los saltos entre nodos. Solo es competitivo cuando la entrada es aleatoria.
* **B+ (inserción ordenada):** es muy estable (~2.2·10⁻⁷ s en $N$ = 1.000 y ~5.2·10⁻⁷ s en $N$ = 20.000) y crece suavemente.
* **B+ (inserción aleatoria):** es casi plano (~3.6·10⁻⁷ s en $N$ = 1.000 y ~6.0·10⁻⁷ s en $N$ = 20.000). La diferencia con la versión ordenada es pequeña (~1.6 veces en $N$ = 1.000 y ~1.15 veces en $N$ = 20.000), así que el rendimiento de búsqueda del B+ casi no depende del orden de entrada. En este rango de $N$ todavía no supera a la lista.

## Listar (escala lineal)

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/dd72fc0a-c0de-412b-bcd1-403c7568594f" />

Mide el tiempo para recuperar todos los elementos en orden ascendente.
* **Crecimiento:** conceptualmente listar es $O(N)$, pero en este rango ninguna curva es estrictamente lineal. Entre $N$ = 5.000 y 20.000, el tiempo de la Lista y del B+ crece con una pendiente log-log cercana a 2: el costo por elemento sube de ~2 a ~10 ns en la Lista y de ~5 a ~19 ns en el B+. Una hipótesis plausible es que, al crecer $N$, copiar o recorrer toca más objetos dispersos en memoria y se pierde localidad de caché; no se verificó con perfilado.
* **Costos constantes:** el **ABB** es notoriamente el más lento. Gasta entre ~90 y ~215 ns por elemento, es decir, entre 10 y 80 veces más que la Lista y el B+. Su recorrido *inorden* es recursivo y hace del orden de $2N$ llamadas a función en Python puro, además de saltar entre nodos dispersos en memoria. La **Lista** es la más rápida porque `listar()` solo copia un arreglo contiguo, ya ordenado. El **B+** concatena los valores de cada hoja enlazada con `extend`, que también es muy eficiente.

**Conclusiones por estructura:**
* **Lista (inserción ordenada):** es la más barata de la gráfica (~1.9·10⁻⁶ s en $N$ = 1.000, ~1.2·10⁻⁵ s en $N$ = 5.000, ~4.9·10⁻⁵ s en $N$ = 10.000 y ~1.9·10⁻⁴ s en $N$ = 20.000), porque listar es una copia directa de un arreglo ya ordenado.
* **Lista (inserción aleatoria):** es parecida a la ordenada (~7.7·10⁻⁶ s, ~1.2·10⁻⁵ s, ~5.5·10⁻⁵ s y ~2.4·10⁻⁴ s). La diferencia con la versión ordenada no es consistente entre tamaños: ×4 en $N$ = 1.000, prácticamente igual en $N$ = 5.000 y ×1.25 en $N$ = 20.000. No se ordena nada al listar, por lo que no se puede atribuir a un patrón claro.
* **ABB (inserción ordenada):** es más lento que con datos aleatorios en $N$ = 5.000 (~7.6·10⁻⁴ s frente a ~4.5·10⁻⁴ s), por la cadena profunda de nodos y de llamadas recursivas, aunque en $N$ = 1.000 es ligeramente más rápido (~1.4·10⁻⁴ s frente a ~1.6·10⁻⁴ s). Solo se midió hasta $N$ = 5.000.
* **ABB (inserción aleatoria):** es la peor estructura para listar (~1.6·10⁻⁴ s, ~4.5·10⁻⁴ s, ~1.8·10⁻³ s y ~4.3·10⁻³ s). En $N$ = 20.000 es unas 11 veces más lento que el B+. Su mayor salto ocurre entre $N$ = 5.000 y 10.000 (×4.0 para el doble de $N$), y entre 10.000 y 20.000 crece ×2.4.
* **B+ (inserción ordenada):** crece de ~5.4·10⁻⁶ s en $N$ = 1.000 a ~3.9·10⁻⁴ s en $N$ = 20.000, gracias al recorrido secuencial por las hojas enlazadas. Su tiempo se multiplica por ~3.6 entre $N$ = 10.000 y 20.000, es decir, más que lineal.
* **B+ (inserción aleatoria):** es prácticamente idéntico al B+ con inserción ordenada en todo el rango (~3.8·10⁻⁴ s en $N$ = 20.000). El recorrido de hojas enlazadas no depende de cómo se construyó el árbol. Es ligeramente más lento que la lista.

## Datos del ABB con inserción ordenada (no graficados completos)

| N | Inserción (s) | Búsqueda (s) | Listar (s) |
|---|---|---|---|
| 1.000 | 0.0543 | 1.1·10⁻⁴ | 1.4·10⁻⁴ |
| 5.000 | 1.546 | 4.0·10⁻⁴ | 7.6·10⁻⁴ |

---

# 7. Limitaciones

* **Rango de $N$:** los experimentos cubren solo $N$ entre 1.000 y 20.000. En este rango, la diferencia entre $\log N$ y $N$ es pequeña y las constantes de implementación y de memoria pesan mucho. Las conclusiones de escalabilidad no deben extrapolarse a tamaños mayores.
* **Implementaciones desiguales:** la Lista y el B+ usan `bisect` (escrito en C), mientras que el ABB usa recursión en Python puro. Por eso la ventaja de la Lista y del B+ sobre el ABB mezcla efectos algorítmicos y de implementación. Una comparación más justa escribiría la búsqueda binaria a mano en Python.
* **Recolector de basura activo:** no se desactiva durante las mediciones, por lo que puede introducir ruido, sobre todo en la inserción de los árboles.
* **Pocas muestras:** cada punto se calcula con 5 bloques sobre un único conjunto de datos generado con la semilla 42. La desviación estándar refleja la variabilidad del tiempo de ejecución, no la variabilidad entre conjuntos de datos distintos. Es baja en casi todo el experimento (≤ ~13 % del promedio), con una excepción (~25 %) en la búsqueda del ABB ordenado con $N$ = 1.000.
* **ABB con inserción ordenada incompleto:** solo se midió hasta $N$ = 5.000 y se excluyó de la gráfica de inserción. Su comportamiento para $N$ mayores se infiere de la teoría ($O(N^2)$ en inserción y $O(N)$ en búsqueda) y de la extrapolación de los dos puntos medidos.
* **Hipótesis no verificadas:** las explicaciones sobre el salto de la lista aleatoria en inserción y sobre el crecimiento superlineal al listar (efectos de caché y localidad de memoria) son hipótesis, no resultados de un perfilado.