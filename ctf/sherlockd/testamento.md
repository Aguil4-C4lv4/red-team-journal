---
description: "Ingeniería inversa: toda la protección dependía de un solo byte."
icon: scroll
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Testamento (The Engineer's Last Testament)

`reversing` `elf` `radare2` `fuerza-bruta`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Ingeniería inversa |
| Archivo | ELF x86-64 sin strip |

## Resumen

Un programa de autenticación "dañado" pedía un testimonio de 16 caracteres y decía que recuperaba la evidencia, pero nunca la mostraba. Todo lo que se descifraba dependía de un solo byte, así que probé los 256 valores y extendí el descifrado al buffer completo.

## 1. Reconocimiento

```bash
file testament
strings -n 4 testament
r2 -q -e scr.color=0 -c 'aaa; afl; pdf @ main' testament
```

Entre las cadenas aparecían pedazos de una nota armada en la pila, con cuatro índices.

## 2. Lógica de main

| Fase | Qué hace |
| --- | --- |
| Entrada | Testimonio de exactamente 16 caracteres |
| Comprobación | Hash de 32 bits con una permutación y rotaciones |
| Clave | Un único byte derivado de la entrada |
| Nota oculta | Imprime cuatro índices |
| Bloques ocultos | 32 bytes de `.rodata` descifrados con ese byte |
| Evidencia | Se calcula pero nunca se imprime |

## 3. Idea clave

El hash de 32 bits tiene muchísimas preimágenes, así que buscar "el" testimonio no tiene sentido. Lo importante es que todo lo descifrado depende de un solo byte: con 256 valores posibles, se prueban todos.

El bucle final solo recorría 15 bytes. El buffer de evidencia seguía en la pila, así que apliqué la misma fórmula al buffer completo. Un solo valor del byte daba un resultado con el formato de flag del evento.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Que un programa diga "recuperado" no significa que lo muestre: hay que mirar los buffers que se calculan.
* Si la clave efectiva se reduce a pocos bits, la fuerza bruta es inmediata.
* Las cadenas armadas en la pila suelen ser pistas.
* Un bucle que se queda corto es una pista para ampliar el rango.
