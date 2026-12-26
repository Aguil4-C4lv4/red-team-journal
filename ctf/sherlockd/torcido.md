---
description: "Criptografía: un primo borrado, un módulo con ruido y RSA con e=3."
icon: infinity
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Torcido: MERIDIAN / Fourth Edition

`cripto` `ransac` `lll` `acd` `coppersmith` `rsa`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Criptografía |
| Herramientas | Python, `python-flint`, `cryptography` |

## Resumen

Tres problemas encadenados, cada uno con la llave del siguiente. Recuperé un primo borrado y los coeficientes de una función racional con lecturas falsas, después un módulo RSA de 2048 bits a partir de números con ruido, y al final un valor secreto escondido detrás de RSA con e=3 y una deriva desconocida de 128 bits.

| Etapa | Qué se ataca | Técnica |
| --- | --- | --- |
| 1 | Función racional módulo un primo borrado, con 9 de 64 lecturas falsas | MCD de determinantes y RANSAC sobre GF(p) |
| 2 | Módulo N borrado, recibos de la forma q·N + ruido, uno falso | Approximate Common Divisor con un retículo y LLL |
| 3 | RSA e=3 sobre un polinomio con deriva de 128 bits, dos bandejas falsas | Resultante, Coppersmith y MCD de polinomios |

## 1. Etapa 1: la regla recta

La función era `y = (a0 + a1·x + a2·x² + a3·x³) / (1 + h1·x + h2·x²) mod p`. La pista "una fracción no es una medida de número real" avisa que la barra es un inverso modular. Multiplicando por el denominador, la ecuación queda lineal en los coeficientes, y cada lectura aporta una fila.

**Recuperar p:** siete filas correctas forman una matriz cuyo determinante entero es múltiplo de p. Tomé 40 subconjuntos de 7 lecturas, calculé los determinantes exactos con Bareiss y el MCD de cada par. El valor de 384 bits que más se repitió es p.

**Coeficientes con RANSAC:** con p conocido, seis lecturas al azar dan un sistema módulo p. Me quedé con la solución que explicaba 55 lecturas, o sea 64 menos las 9 falsas.

Con los coeficientes en el orden correcto se deriva la clave AES-GCM del gabinete. El tag GCM confirma que todo está bien.

## 2. Etapa 2: recuperar N

Ningún número es múltiplo exacto de N, porque todos tienen ruido. Es el problema Approximate Common Divisor. Armé un retículo de aproximación diofántica simultánea: la combinación correcta de filas da un vector mucho más corto que uno típico, y LLL lo encuentra. Su primera coordenada da el cociente, y de ahí N.

Como un recibo era falso, probé las siete variantes dejando uno afuera. La correcta da un N de 2048 bits que pasa tres comprobaciones independientes.

{% hint style="info" %}
Con un LLL propio en Python puro tardaba más de 10 minutos. Con `python-flint` tarda 0,1 segundos.
{% endhint %}

## 3. Etapa 3: las bandejas

Cada bandeja era `(A·u² + B·u + C + d)³ mod N` con una deriva d distinta y pequeña. Franklin-Reiter no alcanza porque hay una incógnita extra.

1. Eliminé u con una resultante y quedó un polinomio de grado 9 en d.
2. Con Coppersmith (Howgrave-Graham, m = 3) encontré la raíz pequeña. Con m = 1 o 2 el límite no llega a 128 bits.
3. Con d conocida, el MCD de dos polinomios módulo N da u.

Dos bandejas no tenían ninguna d pequeña: eran las falsas. Las otras cuatro dieron la misma u, y con ella se descifra el veredicto.

{% hint style="warning" %}
Un bug me frenó: calculaba las potencias de f reduciendo módulo N, y LLL no devolvía nada útil. Lo encontré probando con datos sintéticos de solución conocida.
{% endhint %}

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Si un módulo está borrado pero hay muchas relaciones lineales con él, sale con un MCD de determinantes.
* Los datos con errores se resuelven con ajustes robustos o con retículos.
* RSA con e=3 sin padding es vulnerable aunque haya un ruido pequeño.
* Antes de implementar Coppersmith sobre el reto, conviene probarlo con datos sintéticos.
