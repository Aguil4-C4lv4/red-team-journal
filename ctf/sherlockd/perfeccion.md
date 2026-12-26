---
description: "Criptografía: un oráculo que filtra la clave símbolo a símbolo."
icon: lightbulb
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Perfección: The Tally Lamp

`cripto` `oraculo` `autokey`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Criptografía |
| Material | Manual del cifrado, tiras de texto cifrado, un periódico, un diario y un oráculo web |

## Resumen

Un cifrado autokey con una clave secreta de 66 símbolos. Saqué la clave entera con 66 consultas a un oráculo que respondía coincidencias posición por posición, reordené el texto cifrado con las pistas del material y descarté dos instrucciones falsas probando todas las variantes.

## 1. El cifrado

Alfabeto de 66 marcas. Cada letra se cifra sumando una marca de la clave, y la posición de esa marca depende de la letra anterior:

```
c_j = (p_j + K[(j mod 66 + j div 66 + p_{j-1}) mod 66]) mod 66
```

Sabiendo K, el descifrado es directo. Todo el reto es obtener K y ordenar bien el texto.

## 2. Recuperar K con el oráculo

El oráculo recibe una "setting card" y devuelve, para cada una de las 66 posiciones, si coincide o no con su clave. La card tiene 11 estantes de 6 marcas más un checksum.

El ataque: una card con las 66 marcas iguales a m. Así cada checksum es fijo y el orden de lectura no importa. Las posiciones que coinciden son justo donde la clave vale m.

```python
for m in range(66):
    card = ''.join(A[m]*6 + A[(6*m) % 66] for _ in range(11))
    lamp = press(sid, card)
    for w, ch in enumerate(lamp):
        if ch == '|':
            K[w] = m
```

Con 66 consultas sale la clave entera, muy por debajo del límite del servidor.

{% hint style="info" %}
El servidor respondía 403 al User-Agent por defecto de Python. Con un User-Agent como el de `curl` funcionó.
{% endhint %}

## 3. Reordenar las tiras

* **Orden:** una nota decía que los estantes se copiaron "de menor a mayor". El periódico daba el valor de cada estante, y con eso se recupera el orden original.
* **Lectura:** cada tira es una columna y el mensaje se lee por filas, "a través, nunca hacia abajo".

## 4. Descartar las pistas falsas

El diario contradecía al manual: decía que la rueda gira hacia atrás y que la hoja se lee dada vuelta. Para no depender de interpretaciones, probé las 480 combinaciones y las puntué por legibilidad. Una sola dio inglés claro, y el propio texto confirmaba que las instrucciones del diario eran trampas.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Un oráculo que responde coincidencias posición por posición filtra la clave entera con tantas consultas como símbolos tiene el alfabeto.
* Cuando hay pistas contradictorias y pocas combinaciones, conviene probarlas todas y puntuarlas.

## Mitigación

Un oráculo de verificación tiene que responder solo sí o no para el total, sin detalle por posición, y limitar las consultas.
