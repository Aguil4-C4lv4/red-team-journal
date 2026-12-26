---
description: "CTF de temática detectivesca: forense, web, cripto e ingeniería inversa."
icon: magnifying-glass
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---


# Sherlock'd CTF 2026

Clasificatoria online de Sherlock'd, un CTF de temática Sherlock Holmes organizado por GDG On Campus RVCE. Duró 12 horas, el 20 de diciembre de 2026, en formato Jeopardy.

{% hint style="warning" %}
Las reglas del evento prohíben compartir o publicar flags. Estos write-ups explican el razonamiento y las técnicas, pero no incluyen flags, contraseñas ni claves.
{% endhint %}

## Retos

| Reto | Categoría | Técnicas |
| --- | --- | --- |
| [Enclosure](enclosure.md) | Forense | Revisiones incrementales de PDF, adjuntos ocultos, ZIP con AES |
| [Photo](photo.md) | Forense / OSINT | EXIF y GPS, datos después del fin del JPEG, ZipCrypto |
| [Cinderhall Claims Bureau](cinderhall-claims-bureau.md) | Web | Cookie sin verificar firma, SQLi en SQLite, SSRF |
| [Casebook Portal](casebook-portal.md) | Web | Secretos en cookies, robots.txt, SQLi en login, control de acceso roto |
| [Scotland Yard: Personnel Gateway](scotland-yard.md) | Web / OSINT | Historial de git, mass assignment, ROT13, texto oculto en .docx, XOR |
| [Torcido](torcido.md) | Criptografía | RANSAC, LLL, Approximate Common Divisor, Coppersmith |
| [Perfección: The Tally Lamp](perfeccion.md) | Criptografía | Oráculo que filtra la clave, cifrado autokey |
| [The Fourth Clock](the-fourth-clock.md) | Ingeniería inversa | Emulador propio, máquina reversible, backtracking |
| [Testamento](testamento.md) | Ingeniería inversa | Clave de un byte, buffers que no se imprimen |
| [Loom](loom.md) | Ingeniería inversa | Honeypot, constructor oculto, IEEE 754 |
| [Los Bailarines](los-bailarines.md) | Ingeniería inversa | VM propia, Unicorn, anti-debug |
| [Borrado Pero No Desaparecido](borrado-pero-no-desaparecido.md) | Forense de git | Secretos en el historial |
