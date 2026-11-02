# Laboratorio 4 — HyperOctree
 
Este proyecto implementa un **HyperOctree**, una generalización del quadtree (2D) y del octree (3D) a $k$ dimensiones, donde cada nodo se subdivide en $2^k$ ortantes. La estructura se usa para resolver consultas espaciales sobre un conjunto de puntos (por ejemplo, entregas en un mapa de 10.000 m × 10.000 m): **búsqueda por radio** y **vecino más cercano**. Su eficiencia empírica se contrasta con la **fuerza bruta** (recorrido lineal de todos los puntos).
 
## Contenido de la wiki
 
- **Estructura de datos** — reglas de implementación del HyperOctree y código clave.
- **Condiciones de evaluación** — parámetros de los escenarios de prueba.
- **Script `test.py`** — pruebas visuales y validación contra fuerza bruta (con espacio para gráficas y conclusiones).
- **Script `analisis.py`** — benchmark del árbol frente a fuerza bruta en escala log-log (con espacio para gráficas y conclusiones).
- **Conclusiones generales** — síntesis de ambos scripts.
## Resumen rápido
 
| Consulta | Fuerza bruta | HyperOctree | Observación clave |
|----------|--------------|-------------|-------------------|
| Búsqueda por radio | $O(N)$ | Crece más lento que $N$ (depende de cuántos puntos caen dentro del radio) | La ventaja se estabiliza porque el resultado también crece con $N$ |
| Vecino más cercano | $O(N)$ | Casi plano en el rango probado (consistente con $O(\log N) $) | Es donde la poda del árbol rinde más |
| Construcción | — | $O(N \log N)$ en promedio | No se mide en `analisis.py` (ver Limitaciones) |
 
<!-- Revisa que esta tabla coincida con tus gráficas antes de publicar. -->
 
## Archivos de esta carpeta
 
| Archivo | Rol |
|---------|-----|
| `hyper_octree.py` | Implementación de `Punto`, `HiperCubo` y `HyperOctree` (inserción, búsqueda por radio, vecino más cercano y k vecinos más cercanos). |
| `test.py` | Pruebas visuales: ejecuta las dos consultas, las valida contra fuerza bruta y genera graficas. |
| `analisis.py` | Benchmark: mide tiempos del árbol y de la fuerza bruta variando $N$ y genera dos graficas log-log. |
| `vecino_mas_cercano.png` | Figura generada por `test.py`: vecino más cercano a la ubicación de referencia. |
| `busqueda_radio.png` | Figura generada por `test.py`: puntos dentro del radio de búsqueda. |
| `rendimiento_busqueda_por_radio.png` | Gráfica generada por `analisis.py`: tiempo de la búsqueda por radio vs. $N$. |
| `rendimiento_vecino_mas_cercano.png` | Gráfica generada por `analisis.py`: tiempo del vecino más cercano vs. $N$. |
 
## Idea central del proyecto
 
Una consulta espacial por fuerza bruta debe medir la distancia a **todos** los puntos, así que su costo crece linealmente con $N$. El HyperOctree divide el espacio en regiones anidadas y **descarta ramas completas** que no pueden contener la respuesta:
 
1. En la búsqueda por radio, se descarta cualquier región que no intersecta la esfera de búsqueda.
2. En el vecino más cercano, se descarta cualquier región cuya distancia mínima ya supera la mejor distancia encontrada.
El laboratorio muestra empíricamente cuánto se gana con esa poda y a partir de qué tamaño de $N$ empieza a valer la pena.
 
* * *
 
# 1. Estructura del sistema y Código Clave
 
## Reglas de implementación
 
### 1. Punto e HiperCubo
 
`Punto` guarda sus coordenadas (de cualquier dimensión $k$) y calcula la distancia euclidiana a otro punto. `HiperCubo` representa la región de cada nodo mediante un **centro** y unas **mitades** (semianchos) por eje; además de verificar si contiene un punto, calcula la distancia mínima desde un punto externo hasta el cubo, que es lo que permite podar.
 
```python
def distancia_cuadrada(self, coordenadas):
    total = 0
    for i in range(self.k):
        inferior = self.centro[i] - self.mitades[i]
        superior = self.centro[i] + self.mitades[i]
        if coordenadas[i] < inferior:
            total += (inferior - coordenadas[i]) ** 2
        elif coordenadas[i] > superior:
            total += (coordenadas[i] - superior) ** 2
    return total
```
 
### 2. Inserción y subdivisión en ortantes
 
Cada nodo guarda hasta `capacidad` puntos (bucket). Cuando se llena y recibe otro punto, se subdivide en $2^k$ ortantes (hijos) con la mitad del semiancho, y el punto nuevo se inserta en el ortante que lo contiene. Si el nodo ya alcanzó `profundidad_max`, sigue acumulando puntos en su bucket sin subdividirse más, para evitar recursión infinita con puntos muy cercanos o repetidos.
 
```python
def subdividir_en_ortantes(self):
    nuevas_mitades = [m / 2 for m in self.limite.mitades]
    for i in range(2 ** self.k):
        nuevo_centro = []
        for dimension in range(self.k):
            if (i >> dimension) & 1:
                nuevo_centro.append(self.limite.centro[dimension] + nuevas_mitades[dimension])
            else:
                nuevo_centro.append(self.limite.centro[dimension] - nuevas_mitades[dimension])
        nuevo_limite = HiperCubo(nuevo_centro, nuevas_mitades)
        self.ortantes.append(
            HyperOctree(nuevo_limite, self.capacidad, self.profundidad_max, self.profundidad + 1)
        )
    self.dividido = True
```
 
El bit `dimension` de `i` decide si el hijo queda en la mitad inferior o superior de ese eje; por eso hay exactamente $2^k$ combinaciones.
 
### 3. Búsqueda por radio
 
Se descarta el nodo si su hipercubo no intersecta la esfera de búsqueda. Si la intersecta, se revisan los puntos de su bucket y se baja recursivamente a los ortantes.
 
```python
def busqueda_radio(self, centro, radio, encontrados=None):
    if encontrados is None:
        encontrados = []
    if not self.limite.intersecta_esfera(centro.coordenadas, radio):
        return encontrados
    for p in self.puntos:
        if p.distancia(centro) <= radio:
            encontrados.append(p)
    if self.dividido:
        for ortante in self.ortantes:
            ortante.busqueda_radio(centro, radio, encontrados)
    return encontrados
```
 
### 4. Vecino más cercano
 
Se mantiene la mejor distancia encontrada hasta el momento. Se descarta un nodo si la distancia mínima desde el objetivo hasta su hipercubo ya supera esa mejor distancia, y los ortantes se visitan **ordenados por cercanía** para encontrar un buen candidato cuanto antes y podar más.
 
```python
def vecino_mas_cercano(self, objetivo, mejor_punto=None, mejor_distancia=float('inf')):
    if self.limite.distancia_al_cubo(objetivo) > mejor_distancia:
        return mejor_punto, mejor_distancia
    for p in self.puntos:
        d = p.distancia(objetivo)
        if d < mejor_distancia:
            mejor_distancia = d
            mejor_punto = p
    if self.dividido:
        for ortante in sorted(self.ortantes, key=lambda o: o.limite.distancia_al_cubo(objetivo)):
            mejor_punto, mejor_distancia = ortante.vecino_mas_cercano(objetivo, mejor_punto, mejor_distancia)
    return mejor_punto, mejor_distancia
```
 
* * *
 
# 2. Condiciones de Evaluación
 
## Escenario de `test.py` (pruebas visuales)
 
| Parámetro | Valor |
|-----------|-------|
| Espacio | Hipercubo centrado en el origen con semiancho 10.000, es decir `[-10000, 10000]` en cada eje |
| Ubicación de referencia | Centro del espacio, `(0, 0)` |
| Radio de búsqueda | 500 m |
| Dimensión | $k = 2$ |
| Puntos | 10.000, distribución uniforme |
| Capacidad del bucket | 16 |
| Profundidad máxima | 8 (valor por defecto de la clase) |
| Semilla | `31102025` |
 
## Escenario de `analisis.py` (benchmark)
 
| Parámetro | Valor |
|-----------|-------|
| Espacio | `[-10000, 10000]` en cada eje ($k = 2$) |
| Ubicación de referencia | `(0, 0)` |
| Radio de búsqueda | 1500 m |
| Tamaños | $N \in \{100, 300, 500, 1000, 5000, 10000, 25000, 50000, 100000, 150000, 200000, 250000, 300000\}$ |
| Capacidad del bucket | 16 |
| Profundidad máxima | 14 |
| Consultas por medición | 50 (se reporta el **tiempo acumulado** de las 50) |
| Semilla | `31102025` |
 
Con puntos uniformes en un cuadrado de lado 20.000 m, la fracción esperada de puntos dentro de un radio de 1500 m es $\pi \cdot 1500^2 / 20000^2 \approx 1{,}8\ \%$ de $N$. Esto importa para interpretar la gráfica de búsqueda por radio.
 
* * *
 
# 3. Script `test.py` — Pruebas visuales
 
## Qué hace
 
Construye un árbol con 10.000 puntos uniformes y ejecuta las dos consultas desde `(0, 0)`. Cada resultado se **valida contra fuerza bruta** con un `assert`: si no coincide, el programa se detiene con un error. Si la validación pasa, genera y guarda una figura por consulta (`dpi=150`) y la muestra en una ventana de `matplotlib`.
 
| Función | Qué demuestra |
|---------|---------------|
| `crear_arbol(k, n, capacidad)` | Crea el hipercubo, genera los puntos con la semilla fija y los inserta en el árbol. |
| `test_visual_vecino_mas_cercano()` | Encuentra el punto más cercano a la ubicación de referencia y lo compara con `min(...)` sobre todos los puntos. |
| `test_visual_busqueda_radio()` | Encuentra los puntos dentro del radio y compara el conjunto con el obtenido por fuerza bruta. |
 
## Ejecución
 
```bash
cd "Laboratorio 4"
python test.py
```
 
## 3.1 Vecino más cercano
 
Muestra todos los puntos en gris (entregas), la ubicación de referencia como una **x azul**, el vecino más cercano en **verde** y una línea punteada que los une. El título indica la distancia encontrada.
 
<img width="1113" height="1048" alt="image" src="https://github.com/user-attachments/assets/56a31473-496b-4be6-9c7a-3e30a3b82d04" />
<img width="800" height="800" alt="Figure_1" src="https://github.com/user-attachments/assets/a39bcb5f-5d2e-4264-ab34-79505fee54a8" />

 
### Conclusiones

- El vecino más cercano está a **≈ 132,5 m** de la ubicación de referencia y coincide con el resultado de la fuerza bruta (la validación con `assert` se cumple).
- El valor es coherente con lo esperado para puntos uniformes: con 10.000 puntos en 400 millones de m², la distancia promedio al vecino más cercano ronda los 100 m, y un resultado de 132 m cae dentro de la variación normal de una sola muestra.
- La figura confirma que la distribución es uniforme, sin zonas vacías ni agrupaciones, lo que sirve de caso base para el benchmark.
- La línea punteada es muy corta frente al tamaño del mapa: el árbol solo necesita explorar las regiones cercanas a `(0, 0)` y puede descartar el resto.
## 3.2 Búsqueda por radio
 
Muestra todos los puntos en gris, los puntos encontrados en **verde**, la ubicación de referencia como una **x azul** y el círculo de búsqueda (radio 500 m) con línea roja punteada. La leyenda y el título indican cuántos puntos quedaron dentro.
 
<img width="1113" height="1049" alt="image" src="https://github.com/user-attachments/assets/8db78b6b-f212-4b29-ba83-34cf9782cbbe" />
<img width="800" height="800" alt="Figure_1" src="https://github.com/user-attachments/assets/b4abb337-dbef-40bd-b44a-215a2115cd20" />

 
### Conclusiones
 
- La búsqueda devuelve **23 puntos** dentro del radio de 500 m, y ese conjunto es idéntico al de la fuerza bruta (se compara por identidad de objeto, no solo por cantidad).
- El número es coherente con la densidad de los datos: se esperaban ≈ 19,6 puntos (densidad × área del círculo), y 23 está dentro de la variación aleatoria esperada.
- Todos los puntos verdes están dentro del círculo rojo y no queda ningún punto gris dentro de él, lo que verifica que no hay falsos positivos ni falsos negativos.
- Aunque el árbol trabaja con regiones cuadradas, el filtro final por distancia exacta es lo que da la forma circular del resultado; la poda solo decide qué regiones vale la pena revisar.
* * *
 
# 4. Script `analisis.py` — Benchmark contra fuerza bruta
 
## Qué hace
 
Para cada tamaño $N$ de la lista:
 
1. Genera $N$ puntos uniformes y los inserta en un `HyperOctree` nuevo (capacidad 16, profundidad máxima 14).
2. Mide con `time.perf_counter` el tiempo **acumulado de 50 consultas** de búsqueda por radio (radio 1500 m) con fuerza bruta y con el árbol.
3. Repite el paso anterior para el vecino más cercano.
4. Imprime una línea por tamaño en consola y, al final, genera dos gráficas en **escala log-log** (la fuerza bruta en rojo y el HyperOctree en verde).
Para obtener el tiempo promedio de **una** consulta, divide el valor de la gráfica entre 50.
 
## Cómo leer una gráfica log-log
 
- Una **recta con pendiente 1** indica crecimiento lineal, $O(N)$ (es lo que se espera de la fuerza bruta).
- Una curva **casi horizontal** indica que el tiempo casi no depende de $N$ (consistente con $O(\log N) $).
- La **distancia vertical** entre las dos curvas es el factor de aceleración: en escala logarítmica, una brecha constante equivale a una razón constante.
## Ejecución
 
```bash
cd "Laboratorio 4"
python analisis.py
```
 
La corrida completa puede tardar varios minutos, sobre todo por la fuerza bruta con $N$ grande.
 
## 4.1 Rendimiento de la búsqueda por radio
 
<img width="1061" height="822" alt="image" src="https://github.com/user-attachments/assets/a20709f8-6e48-4d6a-ae6a-552ec5a50e72" />
 
### Conclusiones
 
- **Fuerza bruta:** crece como una recta de pendiente ≈ 1, es decir $O(N)$. Pasa de unos pocos milisegundos con $N = 100$ a varios segundos con $N = 300000$ (para 50 consultas).
- **HyperOctree:** también crece, pero con una pendiente claramente menor. La razón es que el costo de esta consulta depende tanto de la poda como de **cuántos puntos hay dentro del radio**: con radio 1500 m, cerca del 1,8 % de los puntos caen dentro, así que el resultado crece linealmente con $N$ y el árbol no puede ser independiente de $N$.
- **Aceleración:** la brecha entre curvas se abre rápido hasta $N \approx 100000$ (del orden de 25 a 30 veces en la corrida de referencia) y luego se mantiene casi constante, porque el tamaño del resultado crece al mismo ritmo que $N$.
- **Punto de cruce:** con $N$ pequeño (≈ 100) ambos métodos tardan prácticamente lo mismo; el árbol empieza a ganar desde unos pocos cientos de puntos, cuando la poda compensa el costo extra de la recursión.
## 4.2 Rendimiento del vecino más cercano
 
<img width="1051" height="822" alt="image" src="https://github.com/user-attachments/assets/51e8c6eb-b6e0-4c23-96b4-604f1c66da5b" />
 
### Conclusiones

- **Fuerza bruta:** vuelve a mostrar una recta de pendiente ≈ 1 ($O(N) $), con tiempos casi idénticos a los de la búsqueda por radio, porque ambas operaciones revisan los $N$ puntos.
- **HyperOctree:** la curva es casi horizontal: con 50 consultas se mantiene en el orden de centésimas de segundo desde $N = 1000$ hasta $N = 300000$ (alrededor de 0,2 a 0,4 ms por consulta). Es consistente con $O(\log N)$, ya que la poda descarta casi todo el árbol.
- **Aceleración:** con $N = 300000$ el árbol es del orden de 500 veces más rápido que la fuerza bruta, una ventaja mucho mayor que en la búsqueda por radio porque aquí el resultado es un solo punto.
- **Cruce:** con $N = 100$ el árbol puede ser incluso un poco más lento que la fuerza bruta; el costo de recorrer nodos y ordenar los ortantes solo se paga con $N$ mayor.
- **Valores atípicos:** si aparece un pico aislado en alguna curva del árbol (por ejemplo, en $N = 250000$), es probable que se deba al sistema operativo o al recolector de basura y no a la estructura, pues se mide una sola corrida por tamaño.

 
# 5. Conclusiones generales
 
1. El HyperOctree resuelve las dos consultas con el **mismo resultado** que la fuerza bruta (validado en `test.py`), pero evitando revisar la mayor parte de los puntos.
2. La ventaja es mayor en el **vecino más cercano** (resultado de un solo punto) que en la **búsqueda por radio**, cuyo costo incluye el tamaño del resultado.
3. Para $N$ muy pequeño la fuerza bruta es igual de buena o mejor: la estructura solo se justifica cuando $N$ es lo bastante grande.
4. La poda depende de qué tan bien se reparten los puntos entre los ortantes; con una distribución uniforme el árbol queda equilibrado y el rendimiento es el mejor posible para esta estructura.
5. La gráfica log-log permite leer el comportamiento asintótico directamente: pendiente 1 para la fuerza bruta y pendientes menores para el árbol.
* * *
 
Ambos scripts usan la semilla `31102025`, por lo que los **datos** generados son reproducibles; los **tiempos** de `analisis.py` y `test.py` dependen del equipo.
 
## Fuentes de referencia
 
- [hypoct (repositorio de klho)](https://github.com/klho/hypoct)
- [hypoct: documentación, visión general algorítmica](https://klho.github.io/hypoct/doc/html/intro.html#algorithmic-overview)
- [Quadtree, parte 1: fundamentos (SciPython)](https://scipython.com/blog/quadtree-1-background/)
- [Quadtree, parte 2: implementación en Python (SciPython)](https://scipython.com/blog/quadtrees-2-implementation-in-python/)
- [Ortante (Wikipedia)](https://es.wikipedia.org/wiki/Ortante)
- [Árbol octal (Wikipedia)](https://es.wikipedia.org/wiki/%C3%81rbol_octal)
- [Quadtree (Wikipedia)](https://es.wikipedia.org/wiki/Quadtree)
- [Árbol kd (Wikipedia)](https://es.wikipedia.org/wiki/%C3%81rbol_kd)
 