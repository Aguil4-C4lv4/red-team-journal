---
description: "Ingeniería inversa: una VM propia, anti-debug y análisis estático."
icon: person-running
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Los Bailarines (The Dancing Men)

`reversing` `windows` `pe` `vm` `unicorn` `anti-debug`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Ingeniería inversa |
| Archivo | Windows PE x64 |

## Resumen

Un ejecutable pedía una clave. Las cadenas estaban cifradas y la comprobación corría en una máquina virtual propia. Emulé solo el tramo que descifra, escribí un desensamblador para el bytecode, invertí la comprobación para sacar la clave y derivé la flag. Todo con análisis estático, sin ejecutar el .exe.

## 1. Reconocimiento

```bash
file dancing_men.exe
strings -n 5 dancing_men.exe | grep -iE 'key|flag|pass|dance'   # nada
objdump -h dancing_men.exe
```

## 2. Análisis de main

`main` arma una tabla de 256 bytes, la usa con un generador de keystream para descifrar los mensajes y un bytecode de 904 bytes, y ejecuta ese bytecode en una VM con 28 instrucciones.

## 3. Emular el descifrado

```bash
python3 -m venv venv && ./venv/bin/pip install unicorn pefile capstone
./venv/bin/python -I solve/emu.py dancing_men.exe mem.bin
```

El emulador carga el PE en Unicorn y ejecuta solo el tramo que no llama a ninguna API. En la memoria aparecen los mensajes de la terminal y el bytecode en claro.

## 4. La VM

Traduje cada caso de la tabla de despacho a su operación: MOV, ADD, XOR, rotaciones, cargas, comparaciones y saltos. Con eso escribí un desensamblador para el bytecode.

## 5. La comprobación

Quitando el código muerto, cada carácter pasa por XOR, rotación, suma y otra vez XOR, y se compara con un valor esperado. Todas las operaciones son biyectivas, así que se invierten en orden contrario y la clave sale sin fuerza bruta.

## 6. Anti-debug y la flag

Si detecta un depurador, el programa altera un byte en silencio y la flag sale corrupta. Revisa `IsDebuggerPresent`, `CheckRemoteDebuggerPresent`, `NtGlobalFlag`, los registros DR0 a DR3 y el tiempo con `rdtsc`. El análisis estático evita todas.

Con los 16 bytes que escribe la VM se deriva el keystream de la flag. De siete bloques, uno solo da texto legible: los otros seis son señuelos.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Cuando `strings` no da nada, hay que buscar el bucle que descifra y emular solo ese tramo.
* Una VM se ataca traduciendo su tabla de despacho y escribiendo un desensamblador.
* Las comprobaciones con operaciones invertibles se resuelven al revés.
* Las protecciones anti-debug que corrompen el resultado no afectan al análisis estático.
