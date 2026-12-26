---
description: >-
  Wargame de Linux por SSH. Archivos especiales, búsquedas, codificaciones,
  claves SSH, TLS, setuid, cron y fuerza bruta de un PIN.
icon: terminal
cover: ../.gitbook/assets/cover-otw.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Bandit 0 → 25

`Linux` `SSH` `find` `grep` `base64` `openssl` `nmap` `setuid` `cron` `netcat`

| Campo | Valor |
| ----- | ----- |
| Plataforma | [OverTheWire](https://overthewire.org/wargames/bandit/), wargame Bandit |
| Dificultad | Fácil |
| Sistema operativo | Linux, por SSH (puerto 2220) |
| Fecha | Septiembre de 2026 |
| Tiempo total | 3 horas aproximadamente |

## Resumen

Wargame de Linux por SSH, de bandit0 a bandit25. Cada nivel entrega la credencial del siguiente. Primero archivos con nombres especiales, búsquedas con find y grep y decodificación de datos. Después claves SSH y servicios TCP y TLS. Al final binarios setuid, tareas cron y una fuerza bruta de PIN contra un servicio local.

{% hint style="warning" %}
Siguiendo las reglas de OverTheWire, no publico contraseñas de ningún nivel. Créditos del wargame a OverTheWire.
{% endhint %}

***

## 1. Reconocimiento

Entorno: Kali Linux contra `bandit.labs.overthewire.org`, SSH en el puerto 2220.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

El único escaneo de puertos fue en el nivel 16, para ver qué puerto del rango hablaba SSL/TLS:

```bash
nmap -sV -p 31000-32000 localhost
```

## 2. Archivos, búsquedas y codificaciones (niveles 0 a 12)

| Nivel | Qué hay que resolver | Comando clave |
| ----- | -------------------- | ------------- |
| 0 → 1 | Leer un archivo | `cat readme` |
| 1 → 2 | Archivo llamado `-` | `cat ./-` |
| 2 → 3 | Nombre con espacios y guiones | `cat "./--spaces in this filename--"` |
| 3 → 4 | Archivo oculto | `ls -la inhere` |
| 4 → 5 | Único archivo de texto | `file ./-*` |
| 5 → 6 | Archivo por tamaño y permisos | `find inhere -type f -size 1033c ! -executable` |
| 6 → 7 | Archivo por dueño y grupo | `find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null` |
| 7 → 8 | Línea junto a una palabra | `grep millionth data.txt` |
| 8 → 9 | Línea que no se repite | `sort data.txt \| uniq -u` |
| 9 → 10 | Texto legible en un binario | `strings data.txt \| grep '===='` |
| 10 → 11 | Base64 | `base64 -d data.txt` |
| 11 → 12 | ROT13 | `tr 'A-Za-z' 'N-ZA-Mn-za-m'` |

{% hint style="info" %}
`uniq` solo detecta duplicados consecutivos, por eso hay que ordenar antes con `sort`. Y `2>/dev/null` descarta los errores de permisos para ver solo lo que importa.
{% endhint %}

## 3. Datos binarios, claves SSH y servicios (niveles 12 a 17)

**12 → 13:** hexdump con varias capas de compresión. Trabajé en un directorio temporal y usé `file` en cada paso para saber qué descomprimir.

```bash
cd $(mktemp -d)
xxd -r data.txt > data.bin
file data.bin    # gzip, bzip2 o tar: descomprimir según el formato y repetir
```

**13 → 14:** entrar con una clave privada.

```bash
chmod 600 sshkey.private
ssh -i sshkey.private bandit14@localhost -p 2220
```

**14 → 15:** mandar la contraseña actual a un puerto local con `telnet localhost 30000`.

**15 → 16:** lo mismo, pero por TLS.

```bash
openssl s_client -connect localhost:30001 -quiet
```

**16 → 17:** `nmap -sV` en el rango 31000-32000 para encontrar el único puerto TLS que responde bien. Devuelve una clave privada que uso con `ssh -i`.

## 4. Setuid, cron y automatización (niveles 17 a 25)

| Nivel | Técnica | Comando clave |
| ----- | ------- | ------------- |
| 17 → 18 | Comparar archivos | `diff passwords.old passwords.new` |
| 18 → 19 | El login te expulsa: ejecutar sin shell | `ssh bandit18@... -p 2220 "cat readme"` |
| 19 → 20 | Binario setuid | `./bandit20-do cat /etc/bandit_pass/bandit20` |
| 20 → 21 | Listener propio | `nc -l -p 12345` + `./suconnect 12345` |
| 21 → 22 | Leer una tarea cron | `cat /usr/bin/cronjob_bandit22.sh` |
| 22 → 23 | Nombre de archivo con md5 | `echo "I am user bandit23" \| md5sum` |
| 23 → 24 | Script propio ejecutado por cron | `chmod +x` en `/var/spool/bandit24/foo/` |
| 24 → 25 | Fuerza bruta de PIN de 4 dígitos | ver abajo |

{% code title="Fuerza bruta del PIN (nivel 24)" %}
```bash
for pin in $(seq -w 0000 9999); do
  echo "<password_bandit24> $pin"
done | nc localhost 30002 | grep -v Wrong
```
{% endcode %}

## 5. Resultado

| Objetivo | Estado |
| -------- | ------ |
| bandit25 | ✅ Alcanzado |
| root | No aplica en Bandit |

## 6. Lecciones aprendidas

* Nombres de archivo especiales (`./-` y comillas).
* `find` por tamaño, dueño y grupo, y `2>/dev/null` para limpiar la salida.
* `sort | uniq -u`, `strings`, Base64 y ROT13.
* `xxd -r` y capas de compresión, identificando cada una con `file`.
* `ssh -i`, `openssl s_client` y `nmap -sV`.
* Binarios setuid, tareas cron y fuerza bruta con `nc`.
