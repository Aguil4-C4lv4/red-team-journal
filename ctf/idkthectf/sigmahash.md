---
description: "Reversing: un hash casero en Scratch que se puede invertir."
icon: puzzle-piece
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# SigmaHash

`reversing` `scratch` `hash` `meet-in-the-middle` `aes`

| Campo | Valor |
| --- | --- |
| Evento | idktheCTF 2026 |
| Categoría | Reversing |
| Puntos | 500 |

## Resumen

Un proyecto de Scratch con un hash "irrompible" de 48 bits. Bajé el proyecto entero por la API pública, decompilé los bloques a pseudocódigo y encontré en los comentarios los hashes de las cuatro partes de una contraseña. Como el hash está hecho solo con operaciones invertibles, lo rompí con meet-in-the-middle, y con las cuatro partes descifré la flag con AES-256.

## 1. Bajar el proyecto

Un proyecto de Scratch es un JSON público. Hoy Scratch pide un `project_token` que sale de los metadatos y dura poco, así que hay que pedirlo justo antes:

```bash
curl -s https://api.scratch.mit.edu/projects/<id> -o dl/meta.json
T=$(python3 -I -c "import json;print(json.load(open('dl/meta.json'))['project_token'])")
curl -s "https://projects.scratch.mit.edu/<id>?token=$T" -o dl/project.json
```

{% hint style="info" %}
Guardo lo descargado en `dl/` y mis scripts en `solve/`, y corro Python con `-I`. Así un archivo que vino de afuera no puede reemplazar un módulo de mis scripts.
{% endhint %}

## 2. Decompilar los bloques

Escribí `decomp.py`, que recorre cada bloque de nivel superior siguiendo `next`, `SUBSTACK` e `inputs` y arma pseudocódigo con sangría. Las variables estaban ofuscadas, pero la estructura se lee bien:

| Bloque | Equivale a |
| --- | --- |
| `rotate left x, 2048 / 8192 / 131072` | `rotl(x, 11 / 13 / 17)` |
| `multiply32` | `(x*y) mod 2^32`, en mitades de 16 bits porque Scratch usa floats |
| `initialize and absorb` | Dos estados de 32 bits que absorben cada byte con XOR, multiplicación y rotación |
| `mix` | 25 rondas con constantes impares y la constante áurea |
| `finish hex` | 48 bits de salida: 32 de una mezcla de los estados y los 16 bajos de h2 |

## 3. Texto en los disfraces y comentarios ocultos

En Scratch el texto de las pantallas suele estar dentro de los disfraces SVG. Ahí estaban el texto cifrado con AES y la pista: la contraseña tiene cuatro partes y cada una está hasheada.

```bash
grep -oE '<tspan[^>]*>[^<]*</tspan>|<text[^>]*>[^<]+' assets/*.svg | sed -E 's/<[^>]*>//g'
```

Los comentarios del editor se guardan en el JSON aunque no se vean al jugar. Ahí estaban los cuatro hashes objetivo y una flag trampa que decía que te banean si la mandás.

## 4. Portar el hash y validarlo

Traduje el algoritmo a Python. Las variables del Stage guardaban el último valor con el que el autor guardó el proyecto, en "decimal ASCII". Lo pasé por mi port y dio exactamente el primer hash: el port era correcto y la primera parte ya estaba.

{% hint style="warning" %}
Mi primer intento fue usar los cuatro hashes concatenados como clave AES-192. Salió basura, así que había que romper los hashes.
{% endhint %}

## 5. Meet-in-the-middle

Probar todas las contraseñas de 8 caracteres serían unos 3,5·10¹² hashes. Pero todas las operaciones se pueden invertir:

* Multiplicar por un impar módulo 2³² se deshace con su inverso modular.
* `rotl` se deshace con `rotr`, y el XOR y la suma se deshacen solos.
* La salida da 32 bits de x y los 16 bajos de h2. Faltan solo 16 bits: 65.536 posibilidades.

1. **Hacia adelante:** calculo el estado después de absorber cada prefijo de 5 caracteres y lo guardo en una tabla.
2. **Hacia atrás:** para cada valor posible de los 16 bits que faltan, deshago la salida, las 25 rondas y los últimos 3 caracteres.
3. Si el estado coincide con uno de la tabla, prefijo más sufijo es la preimagen.

```bash
gcc -O3 -march=native -fopenmp mitm.c -o mitm
for L in 1 2 3 4 5 6 7 8; do a=$(( L<5 ? L : 5 )); ./mitm $a $L <hash1> <hash2> <hash3> <hash4>; done
```

En pocos minutos salieron las cuatro partes. La primera volvió a aparecer igual, lo que confirmó el ataque.

## 6. Descifrar

Probé varias claves: la contraseña con SHA-256, las partes concatenadas con SHA-256 y las partes concatenadas tal cual. La buena fue la última, 32 bytes, con AES-256 en modo ECB. Con CBC e IV en cero solo salía bien el primer bloque, señal de que no había encadenamiento.

{% hint style="danger" %}
No publico la flag, las partes de la contraseña, los hashes ni las claves del reto.
{% endhint %}

## Lecciones aprendidas

* Un proyecto Scratch se baja entero: código, comentarios, variables guardadas e imágenes.
* Un hash hecho solo con operaciones invertibles no es de un solo sentido, y 48 bits de salida es muy poco.
* Conviene validar el port con un valor conocido antes de lanzar un ataque costoso.
* Desconfiar de las flags que aparecen demasiado fácil.
