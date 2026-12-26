---
description: "Cómo pasar del laboratorio a un sitio con autorización por escrito."
icon: list-check
cover: ../../.gitbook/assets/cover-notas.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Usar recon-web contra un sitio real autorizado

Esta guía explica, paso a paso, cómo pasar del laboratorio local a un sitio real sobre el que tenés **autorización por escrito**. Los ejemplos usan `objetivo.example`: reemplazalo por el dominio que te autorizaron.

## 1. Antes de empezar: la autorización

recon-web es pasivo y liviano, pero igual hace peticiones al sitio. Antes de correrlo:

- Tené la autorización **por escrito**, con fecha y firma de quien puede darla.
- Fijate **qué cubre exactamente**: ¿solo `www.objetivo.example`, todo `objetivo.example`, o también otros subdominios de la organización?
- Guardá una copia de la autorización junto con los resultados.

Lo que no esté en la autorización queda **fuera de alcance**, aunque sea de la misma organización.

## 2. Preparar el entorno

Siempre desde la carpeta del proyecto y con el entorno virtual activado:

```bash
cd ~/proyectos/reconweb/recon-web
source .venv/bin/activate
```

{% hint style="info" %}
**Ojo en Kali:** Kali ya trae un comando `recon-web` (el de Recon-ng). Si el entorno no está activado se ejecuta ese. Para ir a lo seguro, llamá a la herramienta con `python -m reconweb`.
{% endhint %}

## 3. Definir el alcance

El alcance le dice a la herramienta qué hosts puede tocar. Todo lo demás se descarta antes de enviar cualquier petición.

| Si la autorización cubre... | Usá |
|---|---|
| Solo un sitio y sus subdominios | `--scope "sitio.objetivo.example,*.sitio.objetivo.example"` |
| Todo el dominio | `--scope "objetivo.example,*.objetivo.example"` |
| Todo menos algún host | un archivo `scope.txt` con exclusiones `!host` |

Ejemplo de `scope.txt`:

```text
objetivo.example
*.objetivo.example
!pagos.objetivo.example
```

## 4. Correr el reconocimiento

```bash
python -m reconweb -d sitio.objetivo.example \
  --scope "sitio.objetivo.example,*.sitio.objetivo.example" \
  --acepto-alcance --delay 2 \
  -o informe.md --json informe.json
```

Qué hace cada parte:

- `-d`: el dominio raíz. Con él la herramienta busca subdominios en **crt.sh** (registros públicos de certificados), sin tocar al objetivo.
- `--scope`: el alcance del paso 3. Si crt.sh devuelve subdominios fuera de alcance, se descartan.
- `--acepto-alcance`: tu declaración de que tenés permiso. Sin esto no se envía ninguna petición.
- `--delay 2`: espera 2 segundos entre visitas para no cargar el servidor. En sitios chicos o institucionales conviene no bajarlo.
- `-o` y `--json`: el informe en Markdown y los datos en JSON.

Si el sitio solo funciona por `http://`, no hace falta nada especial: la herramienta prueba HTTPS y, si no responde, prueba HTTP.

## 5. Qué hace con cada host

Por cada host en alcance hace **una sola visita** (`GET /`) y:

1. Anota el código de estado, la redirección y el título de la página.
2. Detecta tecnologías por lo que el servidor ya muestra: `Server`, `X-Powered-By`, cookies, `meta generator`, CDN.
3. Marca cabeceras de seguridad que faltan: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
4. Revisa las cookies (`Secure`, `HttpOnly`, `SameSite`) sin guardar sus valores.

No hace fuerza bruta, fuzzing, escaneo de puertos ni explotación.

## 6. Leer el informe

```bash
glow informe.md        # renderizado en la terminal (sudo apt install glow)
pandoc informe.md -s -o informe.html && firefox informe.html   # o en el navegador
```

Cómo interpretarlo:

- **Versiones expuestas** (por ejemplo `Apache/2.4.41` o `PHP/7.4.3`): buscá si esa versión tiene vulnerabilidades conocidas. Es información útil para un atacante y conviene ocultarla.
- **Sin HTTPS o sin HSTS:** el tráfico puede leerse o alterarse en el camino.
- **Sin CSP o sin X-Frame-Options:** más exposición a XSS y clickjacking.
- **Cookies sin `HttpOnly` o `Secure`:** la sesión es más fácil de robar.

Cada hallazgo es un punto de partida para verificar a mano, no una vulnerabilidad confirmada.

## 7. Qué hacer con los resultados

- Los resultados de un sitio real son **del dueño del sitio**: entregalos por el canal que fije la autorización.
- No los subas a GitHub, a un portafolio ni a redes, salvo que el dueño lo permita por escrito.
- Para mostrar la herramienta en público, usá el laboratorio local (`examples/lab_server.py`) o un sitio hecho para pruebas, como `testphp.vulnweb.com`.

## Resumen rápido

```bash
cd ~/proyectos/reconweb/recon-web && source .venv/bin/activate
python -m reconweb -d DOMINIO --scope "DOMINIO,*.DOMINIO" --acepto-alcance --delay 2 -o informe.md --json informe.json
cat informe.md
```
