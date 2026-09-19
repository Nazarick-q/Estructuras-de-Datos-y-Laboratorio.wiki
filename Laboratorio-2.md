# Labo2ED — Árbol de Merkle

Este proyecto implementa un Árbol de Merkle en Python: cada hoja guarda el hash SHA-256 de un bloque de datos, cada nodo interno guarda el hash de la concatenación de sus dos hijos, y la raíz (Merkle Root) representa todo el conjunto con un solo hash.

## Contenido de la wiki

- **Estructura del árbol** — reglas de construcción y ejemplo con 5 transacciones.
- **Motor (MerkleTreeEngine)** — qué hace cada función del código.
- **Prueba de inclusión** — cómo se genera y cómo se verifica.
- **Experimentos** — los 5 pasos que ejecuta el programa.
- **Pruebas** — capturas de consola.

## Resumen rápido

| Componente | Rol |
|---|---|
| `Labo2ED.py` | Motor del árbol y experimentos del laboratorio |
| `sha256()` | Calcula el hash SHA-256 de un texto |
| `build_tree_levels()` | Construye el árbol completo, nivel por nivel |
| `compute_root()` | Devuelve solo la Merkle Root |
| `get_proof()` | Genera la prueba de inclusión de un dato |
| `verify_proof()` | Verifica si un dato pertenece al árbol |

## Idea central del proyecto

Un Árbol de Merkle permite resumir muchos datos en un único hash (la raíz) y comprobar que un dato pertenece al conjunto **sin necesidad de tener todos los demás datos**. Solo se necesitan unos pocos hashes de hermanos: uno por cada nivel del árbol, es decir, log₂(n) hashes.

Además, cualquier cambio en un solo dato altera la raíz completa (efecto avalancha), lo que permite detectar manipulaciones.

---

# 1. Estructura del árbol

## Reglas de construcción

1. **Hojas:** cada hoja contiene el hash SHA-256 de un bloque de datos.
2. **Nodos internos:** cada nodo contiene el hash SHA-256 de la concatenación de sus dos hijos (`izquierdo + derecho`).
3. **Cantidad impar:** si un nivel tiene cantidad impar de nodos, el último se duplica para poder formar parejas.
4. **Raíz:** el único hash del último nivel es la Merkle Root.

## Ejemplo con 5 transacciones

El árbol se guarda como una lista de listas (`levels`), de las hojas hacia la raíz. Con 5 datos, los niveles tienen 5, 3, 2 y 1 hashes:

```
                        RAÍZ                           Nivel 3
                      /        \
              H(1234)            H(5555)               Nivel 2
              /     \            /     \
         H(12)     H(34)     H(55)     H(55)*          Nivel 1
         /   \     /   \     /   \
       h1    h2  h3    h4  h5    h5*                   Nivel 0 (hojas)

h1 = SHA-256("T1"), h2 = SHA-256("T2"), ...
* = nodo duplicado por ser cantidad impar
```

El duplicado ocurre en dos niveles: en el nivel 0 (5 hojas, se duplica `h5`) y en el nivel 1 (3 nodos, se duplica `H(55)`).

## Cómo se concatenan los hashes

Los hashes se concatenan como **texto hexadecimal** (64 caracteres cada uno) y el resultado se vuelve a hashear. El orden importa: `A + B` produce un hash distinto que `B + A`, y por eso la prueba de inclusión guarda de qué lado está cada hermano.

---

# 2. Motor (`MerkleTreeEngine`)

## `sha256(data)`

Convierte un texto en su hash SHA-256 (64 caracteres hexadecimales). Codifica el texto en UTF-8 porque `hashlib` trabaja con bytes. Es la base de todo el árbol.

## `build_tree_levels(data_blocks)`

Construye el árbol completo y devuelve la lista de niveles.

1. Crea el nivel 0 con el hash de cada bloque de datos.
2. Mientras el último nivel tenga más de 1 hash: si es impar, duplica el último; luego hashea cada pareja y guarda el resultado como el siguiente nivel.
3. Si la lista de datos está vacía, devuelve `[]`.

## `compute_root(data_blocks)`

Llama a `build_tree_levels` y devuelve el único hash del último nivel. Si no hay datos, devuelve `""`.

## `get_proof(data_blocks, index)`

Genera la prueba de inclusión del dato en la posición `index`. Devuelve una lista de tuplas `(hash_hermano, direccion)`.

Por cada nivel, excepto la raíz:

- Si `index` es impar, el nodo es hijo derecho y su hermano está a la **izquierda** (`LEFT`).
- Si `index` es par, el nodo es hijo izquierdo y su hermano está a la **derecha** (`RIGHT`).
- Guarda el hash del hermano y sube de nivel con `index //= 2`.
- Si el nivel es impar, duplica el último hash igual que en la construcción.

## `verify_proof(data_block, proof, expected_root)`

Comprueba si un dato pertenece al árbol sin usar los demás datos.

1. Hashea el dato recibido.
2. Por cada hermano de la prueba, concatena en el orden que indica `LEFT` o `RIGHT` y vuelve a hashear.
3. Compara el resultado final con la raíz esperada: devuelve `True` si coinciden y `False` si no.

---

# 3. Prueba de inclusión

## Ejemplo: transacción 3 (índice 2)

La prueba tiene un hash por nivel, es decir, 3 hashes para 5 transacciones:

| Nivel | Hermano | Dirección |
|---|---|---|
| 0 | `h4` (hash de `T4`) | `RIGHT` |
| 1 | `H(12)` | `LEFT` |
| 2 | `H(5555)` | `RIGHT` |

## Cómo se recorre en la verificación

```
h3 = SHA-256("T3")
h34   = SHA-256(h3 + h4)         # h4 a la derecha
h1234 = SHA-256(H(12) + h34)     # H(12) a la izquierda
raíz  = SHA-256(h1234 + H(5555)) # H(5555) a la derecha
```

Si la `raíz` calculada es igual a la Merkle Root almacenada, el dato pertenece al árbol.

## Por qué falla con un dato incorrecto

Si se verifica `T3M` en lugar de `T3`, el hash inicial es distinto, y como cada paso hashea el resultado del anterior, el error se propaga hasta la raíz. La raíz calculada no coincide con la almacenada y la verificación devuelve `INVALIDO`.

---

# 4. Experimentos

El bloque `if __name__ == "__main__"` ejecuta los cinco pasos del laboratorio:

| Paso | Qué hace | Qué demuestra |
|---|---|---|
| 1 | Crea 5 transacciones simuladas (`T1` a `T5`) | Cantidad impar: obliga a usar la duplicación |
| 2 | Construye el árbol y muestra la raíz y los niveles | Cada nivel resume al anterior; la raíz resume todo |
| 3 | Modifica `T2` por `T2M` y recalcula la raíz | **Efecto avalancha**: un cambio pequeño altera toda la raíz |
| 4 | Genera la prueba de inclusión de la transacción 3 | No hay que recorrer todo el arbol para saber si un dato pertenece |
| 5 | Verifica con `T3` (correcto) y `T3M` (incorrecto) | Detecta datos alterados |

## Ejemplo de salida esperada

```
=== LABORATORIO 2: ÁRBOL DE MERKLE ===

--- Transacciones ---
Transacción 1 (índice 0): T1
Transacción 2 (índice 1): T2
Transacción 3 (índice 2): T3
Transacción 4 (índice 3): T4
Transacción 5 (índice 4): T5

--- Merkle Root original ---
>> 6c50c8d7294e19cabe4c0258343e28f9c2d6b34a66d8191d306ff18ca6413cb7

--- Estructura por niveles ---
 Nivel 3: ['6c50c8d7294e...']
 Nivel 2: ['f5a0ef259659...', '5f07463f4041...']
 Nivel 1: ['87deb947b951...', 'f93397e2d5a4...', 'cd15518635ee...']
 Nivel 0: ['1f93603db53b...', '0f617ba98e6a...', '5dd67f7fb9c5...', '11ee5e9af3ee...', '020d01e5b926...']

--- Modificar la transacción 2 ---
Merkle Root original: 6c50c8d7294e19cabe4c0258343e28f9c2d6b34a66d8191d306ff18ca6413cb7
Merkle Root nueva:    cbeaa04de4fd767cb63947efd5488fdd48687c5ad4fb914a1df5ade80a6fd606
¿Son iguales?: False (efecto avalancha verificado)

--- Prueba de inclusión de la transacción 3 ---
La prueba tiene 3 hashes de hermanos:
  RIGHT: 11ee5e9af3ee...
  LEFT: 87deb947b951...
  RIGHT: 5f07463f4041...

Dato correcto:   'T3'
Resultado: VALIDO (pertenece al árbol)

Dato incorrecto: 'T3M'
Resultado: INVALIDO (dato alterado o incorrecto)
```

Como SHA-256 es determinista, los hashes de `T1` a `T5` siempre dan estos mismos valores.

---

# 5. Pruebas

A continuación se adjuntan las capturas de consola de cada escenario.

## Construcción del árbol y Merkle Root

<img width="860" height="278" alt="image" src="https://github.com/user-attachments/assets/a7b8ea7a-8fb3-4a8a-9ef0-90fb7b7d9b0e" />

## Modificación de una transacción

<img width="700" height="82" alt="image" src="https://github.com/user-attachments/assets/ad74aad2-2ff5-4601-91ad-ac77fd4979f4" />

## Prueba de inclusión

<img width="393" height="95" alt="image" src="https://github.com/user-attachments/assets/491beb84-8792-4ff7-9e8d-21d008b1151b" />

## Verificación con dato correcto e incorrecto

<img width="399" height="89" alt="image" src="https://github.com/user-attachments/assets/2fea75ef-55ed-4ec5-b277-391a58be7cb0" />
