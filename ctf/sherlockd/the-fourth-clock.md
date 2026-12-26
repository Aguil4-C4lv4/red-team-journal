---
description: "Ingeniería inversa: correr una máquina de cuatro relojes hacia atrás."
icon: clock
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# The Fourth Clock

`reversing` `elf` `vm` `radare2` `backtracking`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Ingeniería inversa, dificultad extreme |
| Archivos | Binarios ELF y PE, un spool y tres spools de calibración |

## Resumen

Cuatro relojes mueven un mismo carrete, y cada paso cambia las claves, los alfabetos y qué reloj se mueve después. El escribano guardó el estado final y borró el veredicto. Reimplementé la máquina en Python, la validé con los spools de calibración y la corrí hacia atrás desde el estado final hasta el veredicto original.

## 1. Reconocimiento

```bash
cat README.md watchmaker-note.txt bench-cards.json
file *; xxd spool.bin | head
strings -n 5 clock-linux
r2 -q -e scr.color=0 -e asm.var=false -c 'aaa; afl; pdf @ main' clock-linux
```

Todo vive en `main` más una función de hash. Las tablas de `.rodata` las extraje con Python: tabla de saltos, cartas, permutaciones, semillas y S-box.

## 2. Formato del spool

| Parte | Contenido |
| --- | --- |
| Cabecera | Magic, turnos por tira, cuatro claves iniciales y el "chooser" inicial |
| Página terminal | Ruedas finales, claves finales, chooser final y cuatro alfabetos |
| Cuerpo | Cuatro tiras de turnos cifrados de 24 bytes |
| Final | Un FNV-1a de 64 bits que solo detecta daños |

## 3. La máquina

En cada paso el chooser elige un reloj. Ese reloj descifra su turno con su clave, comprueba un sello de 64 bits, ejecuta una de nueve "movements" sobre las ruedas, intercambia dos símbolos de su alfabeto y actualiza su clave y el chooser.

Cada movement es una micro-máquina de 3 a 6 instrucciones con cartas cifradas. Las traduje una por una y todas resultaron invertibles: sumas, XOR, rotaciones, multiplicación por un impar, `bswap` y una S-box.

## 4. Validar el emulador

```bash
python3 -I bench.py solve/clock.py .
# bench-0.bin OK terminal-page-match
# bench-1.bin OK terminal-page-match
# bench-2.bin OK terminal-page-match
```

Los tres spools de calibración reproducen la página terminal completa. Con eso sé que el emulador es fiel al binario.

## 5. Correr la máquina hacia atrás

Desde el estado final, para cada reloj candidato:

1. Desenrollar su clave.
2. Abrir el turno y comprobar el sello, que descarta casi todos los candidatos falsos.
3. Recuperar el chooser anterior.
4. Deshacer el intercambio del alfabeto y la movement.
5. Verificar que desde ese estado el chooser habría elegido el mismo reloj.

Es una búsqueda en profundidad con backtracking. En el primer paso se exige que todo coincida con el estado inicial. El spool real se resolvió explorando unos 2.500 nodos, y el binario original aceptó el veredicto.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* La documentación del reto describía el orden exacto de la inversión.
* Reimplementar y validar con casos conocidos antes de invertir ahorra días de depuración.
* Las ramas ambiguas se resuelven con DFS y comprobaciones fuertes.
* En radare2, `asm.var=false` muestra offsets reales y evita errores de nombres.
