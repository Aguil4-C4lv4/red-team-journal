---
description: "Forense y OSINT: geolocalizar una foto y encontrar lo que esconde."
icon: camera
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---


# Photo

`forense` `osint` `exif` `steganografia` `zipcrypto`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Forense / OSINT |
| Archivo | Una foto JPEG |

## Resumen

Una foto con coordenadas GPS en sus metadatos llevaba a una estación de Londres. Al final del JPEG había un ZIP cifrado con ZipCrypto. Con un diccionario armado a partir del lugar saqué la contraseña, y la nota de adentro daba la última pista para armar la flag.

## 1. Reconocimiento

```bash
file challenge.jpeg
# Exif: description=For those who look closer., GPS-Data
```

`file` ya muestra una descripción sugestiva y datos GPS.

## 2. Metadatos EXIF

```bash
exiftool challenge.jpeg
exiftool -n -GPSLatitude -GPSLongitude challenge.jpeg
# <latitud>, <longitud>
```

Las coordenadas caen en una estación de trenes de Londres, y la fachada de la foto coincide con el lugar.

## 3. Datos ocultos después del JPEG

Un JPEG termina con el marcador `FF D9`. Lo que viene después lo ignoran los visores, y es un lugar clásico para esconder archivos.

```bash
binwalk challenge.jpeg
# Zip archive data, encrypted ... name: watson_note.txt

grep -obUaP '\x50\x4b\x03\x04' challenge.jpeg   # firma PK
```

Tres formas de extraerlo:

```bash
dd if=challenge.jpeg of=hidden.zip bs=1 skip=<offset>
binwalk -e challenge.jpeg
unzip -l challenge.jpeg     # funciona porque el ZIP está al final
```

```bash
7z l -slt hidden.zip | grep -E 'Path|Method|Encrypted'
# Method = ZipCrypto Deflate
```

## 4. Contraseña del ZIP

ZipCrypto es débil y se ataca con diccionario. La contraseña tenía que salir del lugar que revela la foto, así que armé una lista con variantes del nombre de la estación, el hotel y la zona.

{% tabs %}
{% tab title="John the Ripper" %}
```bash
zip2john hidden.zip > hidden.hash
john --wordlist=words.txt --rules hidden.hash
john --show hidden.hash
```
{% endtab %}

{% tab title="fcrackzip" %}
```bash
fcrackzip -u -D -p words.txt hidden.zip
```
{% endtab %}

{% tab title="Bash con 7z" %}
```bash
while IFS= read -r p; do
  7z t -p"$p" hidden.zip >/dev/null 2>&1 && { echo "PASS: $p"; break; }
done < words.txt
```
{% endtab %}
{% endtabs %}

## 5. La nota de Watson

La nota describe con acertijos una terminal y un andén. Cruzando esas pistas con la ubicación de la foto salen los dos datos, y con ellos se arma la flag en el formato que indica la nota.

{% hint style="danger" %}
No publico la flag ni la contraseña del ZIP.
{% endhint %}

## 6. Lecciones aprendidas

* Siempre revisar EXIF: GPS, descripción y comentarios suelen traer pistas.
* Los datos después de `FF D9` los encuentran `binwalk`, `foremost` o la búsqueda de la firma `PK\x03\x04`.
* ZipCrypto se rompe con diccionario o con texto plano conocido (`bkcrack`).
* Un diccionario a medida, armado con el contexto del reto, rinde mucho más que `rockyou.txt`.

## 7. Mitigación

Antes de publicar una foto hay que borrar los metadatos con `exiftool -all= foto.jpg`. Para proteger un ZIP, usar AES-256 y no ZipCrypto.
