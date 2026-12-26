---
description: "Forense de PDF: un adjunto que nunca se borró del archivo."
icon: file-pdf
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---


# Enclosure

`forense` `pdf` `incremental-updates` `zip`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Forense |
| Archivo | Un PDF de una casa de subastas |

## Resumen

Un registrador de 1893 tachó el título original de un lote y escondió una nota "bajo el título como fue escrito primero". El PDF se editó varias veces sin reescribirse, así que las versiones viejas seguían adentro. Recuperé un ZIP adjunto que la última versión ya no mostraba y lo abrí con el título original.

## 1. Reconocimiento

```bash
file reporte.pdf        # PDF 1.7, 1 página
exiftool reporte.pdf    # Page Count: 4
```

`file` y `exiftool` no coinciden en la cantidad de páginas. Eso pasa cuando un PDF tiene varias revisiones y cada herramienta lee una parte distinta.

```bash
grep -a -c '%%EOF' reporte.pdf
grep -a -n -E '%%EOF|startxref|/Prev' reporte.pdf
```

Hay 4 `%%EOF` y cada trailer apunta al anterior con `/Prev`. Son 4 actualizaciones incrementales: al editar un PDF sin "Guardar como", los cambios se agregan al final y los objetos viejos no se borran.

## 2. Análisis de las revisiones

Separé las revisiones y volqué todos los objetos con un script que descomprime los streams:

{% code title="dump_pdf.py" %}
```python
import re, zlib, base64
d = open('reporte.pdf', 'rb').read()
for m in re.finditer(rb'(\d+) 0 obj\s*(.*?)endobj', d, re.S):
    n, body = m.group(1).decode(), m.group(2)
    sm = re.search(rb'stream\r?\n(.*?)\r?\nendstream', body, re.S)
    hdr = body[:sm.start()] if sm else body
    print('obj', n, '@', m.start(), hdr[:300])
    if sm:
        raw = sm.group(1).strip()
        if b'ASCII85' in hdr:
            raw = base64.a85decode(raw[:-2] if raw.endswith(b'~>') else raw)
        if b'Flate' in hdr:
            raw = zlib.decompress(raw)
        open(f'obj{n}_{m.start()}.bin', 'wb').write(raw)
```
{% endcode %}

| Revisión | Qué cambia |
| --- | --- |
| 1 (1893) | La ficha manuscrita original y un catálogo con `/Names` → `/EmbeddedFiles` → un ZIP adjunto |
| 2 (1901) | El catálogo nuevo ya no tiene `/Names`. El visor deja de mostrar el adjunto, pero los objetos siguen en el archivo |
| 3 | Agrega una línea de "registro revisado" |
| 4 (2026) | Un informe de 4 páginas que dice que los adjuntos quedan "con el archivo original" |

## 3. Extracción del adjunto

El objeto del adjunto, descomprimido, es un ZIP con un comentario que repite la pista del enunciado.

```bash
cp obj8_*.bin adjunto.zip
7z l -slt adjunto.zip    # Encrypted = +, Method = AES-256 Deflate
```

Con AES-256 no tiene sentido la fuerza bruta. La contraseña está en la historia: el título del lote "como fue escrito primero", es decir, el que aparece tachado en la ficha original de la revisión 1.

```bash
7z x -p'<título original>' adjunto.zip
cat nota.txt
```

La nota del registrador contiene la flag.

{% hint style="danger" %}
No publico la flag ni la contraseña del ZIP.
{% endhint %}

## 4. Lecciones aprendidas

* Editar y guardar un PDF no borra los datos anteriores. Es una fuente clásica de fugas en documentos "censurados".
* Conviene contar los `%%EOF`, seguir la cadena `/Prev` y revisar todos los objetos, no solo los de la última revisión.
* Herramientas útiles: `qpdf`, `pdf-parser.py`, `peepdf`, `mutool show` o un script propio.
* En los retos con historia, el enunciado suele traer la contraseña.

## 5. Mitigación

Para sanear un PDF hay que reescribirlo completo, por ejemplo con `qpdf` o con la opción de sanear documento de Acrobat, y revisar que no queden adjuntos ni revisiones viejas antes de publicarlo.
