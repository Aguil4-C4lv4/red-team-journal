---
description: "Web: una cookie casera reversible y una caché vieja."
icon: cookie-bite
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Stale Cookies

`web` `cookies` `session` `cache`

| Campo | Valor |
| --- | --- |
| Evento | idktheCTF 2026 |
| Categoría | Web |
| Puntos | 100 |

## Resumen

La cookie de sesión era un número enorme hecho con una receta casera sin firma. Un endpoint publicaba la receta y las claves, así que la invertí, forjé una cookie de admin y entré al panel. La flag salía censurada porque el panel venía de una caché vieja, y la saqué pidiendo una URL que la caché nunca había visto.

## 1. Reconocimiento

```bash
curl -s -i https://<objetivo>/ | head -20
curl -s https://<objetivo>/robots.txt
```

El servidor era Flask, pero la cookie no tenía la forma de una cookie de Flask: era un número enorme. `robots.txt` listaba `/admin` y `/flag`.

## 2. ¿La cookie cambia?

```bash
for i in 1 2 3; do
  curl -s -o /dev/null -c - https://<objetivo>/ | awk '$6=="session"{print $7}'
done
```

Las tres eran idénticas: la transformación no usaba nada aleatorio. `/admin` respondía 403 y sabía que yo era "guest" sin haber iniciado sesión, así que esa información viajaba en la cookie.

## 3. La receta publicada

`/flag` no daba la flag, pero publicaba la receta de la cookie y sus tres claves:

```
cookie = ((int.from_bytes(base64(session_json), 'big') ^ xor_key) * multiplier) % modulus
```

## 4. Invertir la cookie

1. Multiplicar por el inverso modular del multiplicador, `pow(m, -1, N)` en Python.
2. XOR con la misma clave, que se cancela.
3. Pasar el número a bytes y decodificar base64.

```python
v = (c * pow(m, -1, N)) % N ^ x
b = v.to_bytes((v.bit_length() + 7) // 8, "big")
print(base64.b64decode(b))   # {"user": "guest", "admin": false}
```

## 5. Forjar una cookie de admin

Apliqué la receta tal cual a `{"user": "admin", "admin": true}`. Entré al panel, pero la flag salía censurada y un comentario HTML decía que las páginas se cacheaban por URL desde antes de publicar la flag.

## 6. Cache busting

```bash
curl -s -D - -o /dev/null -b "session=$C" https://<objetivo>/admin
# X-Cache: HIT, Age de unos 368 días, X-Cache-Key con la ruta y la query
```

La clave de la caché incluía la query. Una query nueva obliga a pedirle la página fresca a la aplicación:

```bash
curl -s -b "session=$C" "https://<objetivo>/admin?nocache=$RANDOM$RANDOM"
# X-Cache: MISS y la flag real
```

| URL | Resultado |
| --- | --- |
| `/admin?<query nueva>` | Flag real |
| `/admin/`, `/Admin` | 404 |
| `//admin` | Censurada: se normaliza a la misma clave |
| `/admin#a` | Censurada: el fragmento no se envía |

Hacían falta las dos cosas: la cookie forjada y una URL nueva. Uso un valor aleatorio porque otro equipo ya había pedido `?x=1` y estaba en caché.

{% hint style="danger" %}
No publico la flag, las partes de la contraseña, los hashes ni las claves del reto.
{% endhint %}

## Lecciones aprendidas

* Si una cookie no tiene firma, se puede leer y modificar.
* "Cifrar" con XOR y multiplicación modular no protege nada si se conocen las claves.
* Revisar `robots.txt` y cualquier endpoint que "explique" algo.
* Mirar las cabeceras `X-Cache`, `Age` y `X-Cache-Key`.

## Mitigación

* Firmar la sesión con HMAC o usar sesiones del lado del servidor.
* No publicar claves ni algoritmos internos.
* No cachear páginas que dependen del usuario, o incluir la sesión en la clave de caché.
