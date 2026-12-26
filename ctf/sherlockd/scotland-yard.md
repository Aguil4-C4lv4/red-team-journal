---
description: "Web y OSINT: de la portada al fotograma de una película de 3 horas."
icon: user-secret
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Scotland Yard: Personnel Gateway

`web` `osint` `git` `mass-assignment` `rot13` `docx` `xor`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Web + OSINT |
| Herramientas | `curl`, `git`, Python, `yt-dlp`, `ffmpeg` |

## Resumen

Una cadena de ocho pasos. Un comentario HTML llevaba a un repo público. El historial de git tenía el formato de una contraseña, y la armé con datos públicos del mismo repo. Una falla de mass assignment me subió el nivel de acceso, una terminal en ROT13 liberó un ZIP de evidencia, y unos .docx con texto blanco daban el algoritmo y el minuto exacto de un video donde estaba la transmisión cifrada.

## 1. Reconocimiento de la portada

```bash
curl -s -D h.txt https://<objetivo>/ -o index.html
grep -oE '(href|src|action)="[^"]*"' index.html | sort -u
curl -s https://<objetivo>/portal.js -o portal.js
```

En un reto web lo primero es leer lo que el servidor ya entrega. Un comentario HTML hablaba de credenciales "reubicadas" y de un archivo en GitHub, y `portal.js` mostraba la API: login, edición de perfil y estado del archivo.

## 2. El memo borrado del historial de git

```bash
git clone <repo> repo && cd repo
git log --all --stat --format='--- %h %s'
git show <commit>:docs/<memo>.md
```

Un commit había borrado un memo con el formato de la contraseña temporal: calle de residencia, año del primer destino y el signo con el que el oficial cerraba sus despachos. Borrar un archivo en un commit nuevo no lo saca del repo.

## 3. Armar la contraseña con datos públicos

Cada parte salía de otro archivo del repo: una nota con la calle, un registro CSV con el año y los despachos firmados con el signo. El repo tenía varios distractores, como tres años distintos y números de gabinete, y las notas explicaban cuál valía. Entré al primer intento.

## 4. Mass assignment

El archivo pedía nivel VII. El formulario solo mandaba nombre y departamento, pero la página del perfil mostraba que el registro también tenía `clearance`:

```bash
curl -s -b jar.txt -X PATCH https://<objetivo>/api/profile \
  -H 'Content-Type: application/json' \
  -d '{"displayName":"...","department":"...","clearance":7}'
```

El backend copiaba todo el JSON al usuario, sin lista de campos permitidos.

## 5. La terminal del archivo en ROT13

La terminal describía un "rotor de 26 símbolos, desplazamiento XIII, recíproco": ROT13. Decodifiqué la gramática del comando y tomé los valores de caso y sello del mismo portal. Cada comando incorrecto bloqueaba la terminal 60 segundos, así que lo armé completo antes de mandarlo. Salió al primer intento y liberó un ZIP de evidencia.

## 6. Texto oculto en los .docx

Un .docx es un ZIP con XML. Recorrí cada `<w:r>` de `word/document.xml` buscando `<w:vanish>`, color blanco o tamaño diminuto. Tres anotaciones en blanco daban la hora, el token y el algoritmo: base64 y XOR con un token repetido.

## 7. El localizador del video

Un log del ZIP daba el nombre del video en base64 y un localizador `hora:minuto:segundo`. Cada número salía de un archivo distinto, y todo lo demás en el ZIP eran señuelos con el mismo formato. No ejecuté el `.py` descargado: eran tres líneas de aritmética y las calculé leyendo el código.

## 8. El fotograma y el descifrado

En vez de mirar tres horas de video, bajé diez segundos alrededor del localizador y extraje un fotograma por segundo:

```bash
python3 -m venv venv && venv/bin/pip install yt-dlp imageio-ffmpeg
venv/bin/yt-dlp --download-sections "*H:MM:SS-H:MM:SS" -o 'reel/clip.%(ext)s' '<video>'
ffmpeg -i reel/clip.mp4 -vf fps=1 reel/f_%02d.png
```

El fotograma tenía una "transmisión interceptada" en base64 con dos caracteres ambiguos entre O y 0. Probé las cuatro combinaciones, y solo una daba ASCII limpio después del XOR.

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lecciones aprendidas

* Git no olvida: un secreto commiteado está filtrado aunque después se borre.
* Ante datos ambiguos, la estructura esperada del resultado sirve para decidir.
* No ejecutar a ciegas archivos descargados en un CTF.

## Mitigación

* Rotar cualquier secreto que haya llegado a un repo y reescribir la historia.
* En la API, aceptar solo una lista de campos permitidos y manejar la autorización por otra ruta.
* Revisar el XML de los documentos antes de publicarlos: el texto blanco sigue ahí.
