---
description: "Web: cuatro descuidos, cuatro partes de una frase."
icon: book-open
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---


# Casebook Portal

`web` `cookies` `robots.txt` `sqli` `idor`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Web |
| Herramientas | `curl` y `base64` |

## Resumen

Cuatro oficiales tenían cada uno un cuarto de la frase de la bóveda, y cada uno la expuso con un descuido distinto. La recuperé desde una cookie, un archivo que delataba `robots.txt`, una SQLi en el login y un expediente "sellado" que igual se podía leer.

## 1. Pieza 1: una cookie en base64

```bash
curl -sk -i https://<objetivo>/game/ | grep -i set-cookie
echo -n '<valor de la cookie>' | base64 -d
```

Entre las cookies que rotaban había una persistente con un valor en base64. Decodificada, era la primera pieza. Base64 no es cifrado.

## 2. Pieza 2: robots.txt delata un memo

```bash
curl -sk https://<objetivo>/game/robots.txt
# Disallow: /game/portal
# Disallow: /game/field-notes/<memo>.txt
```

Listar una ruta en `robots.txt` para "esconderla" es anunciarla. El memo tenía la segunda pieza y avisaba que el login era un desastre.

## 3. Pieza 3: SQL injection en el login

```bash
curl -sk -X POST https://<objetivo>/game/portal \
  --data-urlencode "username=admin' -- " --data-urlencode 'password=x'
```

El bypass clásico me dejó entrar como admin, y el login mostraba la tercera pieza. Como el usuario se reflejaba en "Welcome back", la misma inyección servía para leer la base:

```sql
zzz' UNION SELECT 1,2,3-- -
z' UNION SELECT 1,group_concat(name),3 FROM sqlite_master WHERE type='table'-- -
```

La tabla de usuarios guardaba las contraseñas en texto plano.

## 4. Pieza 4: un expediente "sellado" sin control de acceso

El portal decía que los expedientes sellados no se listaban. Probando IDs consecutivos en `/game/case/<id>` apareció uno marcado como "solo administrador" que igual imprimía el contenido con la cuarta pieza.

{% hint style="info" %}
Por la SQLi, ese expediente solo traía un texto de relleno. La pieza estaba en lo que la página renderizaba. Siempre conviene mirar la página completa y no solo la consulta.
{% endhint %}

## 5. Ensamblado

Las cuatro piezas, puestas en orden, forman la frase de la bóveda. Esa frase es la flag.

{% hint style="danger" %}
No publico la flag ni las piezas.
{% endhint %}

## 6. Lecciones aprendidas

* Revisar todas las cookies, no solo las de sesión.
* `robots.txt` es lo primero que hay que leer en un reto web.
* Lo que muestra la página puede ser distinto de lo que devuelve la base.

## 7. Mitigación

* No poner datos sensibles en cookies que lee el cliente.
* Proteger las rutas con autenticación, no con `robots.txt`.
* Usar consultas parametrizadas y guardar contraseñas con un hash fuerte.
* Aplicar la autorización del lado del servidor y no renderizar el contenido si el rol no corresponde.
