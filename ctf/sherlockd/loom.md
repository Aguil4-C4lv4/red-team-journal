---
description: "Ingeniería inversa: un honeypot, un constructor oculto e IEEE 754."
icon: spider
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Loom (sherlock_trapped)

`reversing` `elf` `init_array` `unicorn` `ieee754`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Ingeniería inversa |
| Archivo | ELF x86-64 stripped y PIE |

## Resumen

El prompt de contraseña era un honeypot que devolvía una flag falsa. La lógica real estaba en un constructor que corre antes de `main`, se activaba con una variable de entorno y validaba cada carácter con determinantes, una cúbica de Cardano y una comparación bit a bit de doubles.

## 1. Reconocimiento

```bash
file sherlock_trapped
strings -n 4 sherlock_trapped | head -40
objdump -d sherlock_trapped | grep -cE 'syscall|int\s+\$0x80'
```

Que un simple "pide contraseña" importe `getenv` y `cbrt` ya es sospechoso. No había syscalls directas.

## 2. El señuelo

`main` compara la entrada con una clave fija y devuelve una flag falsa. Es la trampa del honeypot.

## 3. El laberinto oculto

```bash
r2 -q -e scr.color=0 -c 'aaa; pdf @ entry.init1' sherlock_trapped
```

Una función de `.init_array` se ejecuta antes de `main`, solo si cierta variable de entorno vale 1. Arma una lista circular de 32 nodos y pide una secuencia de 32 caracteres para recorrerla.

## 4. La función matemática

Para cada carácter:

1. Arma dos matrices con rotaciones del byte y calcula sus determinantes módulo 1.000.000.007.
2. Plantea una cúbica y la resuelve con Cardano.
3. Si el discriminante es negativo devuelve un valor centinela. Si no, devuelve los 64 bits del double, así que la comparación es exacta.

## 5. Emulación con Unicorn

Emulé la función y simulé `memset`, `memcpy` y `cbrt`. Para `cbrt` usé la de glibc con `ctypes`, porque la de Python no da los mismos bits:

```python
math.cbrt(27)  # 3.0000000000000004
```

Solo cuatro posiciones dependían del carácter. Las otras 28 caían en el centinela.

## 6. La segunda trampa

Ejecuté una copia con entorno limpio y `timeout`, después de revisar los imports. La validación decía "successful", pero la flag "cosida" que imprimía era basura: con 28 centinelas, el XOR nunca da texto legible. La respuesta era la cadena con la que el constructor arma el laberinto.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Revisar siempre `.init_array` y los constructores.
* Las variables de entorno son un mecanismo típico para activar caminos ocultos.
* Al emular coma flotante hay que usar la misma libm que el binario.
* Un "Validation successful" no garantiza que la salida sea la flag.
