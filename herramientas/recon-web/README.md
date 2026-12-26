---
description: "Mi herramienta de reconocimiento web pasivo en Python."
icon: screwdriver-wrench
cover: ../../.gitbook/assets/cover-notas.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# recon-web

Herramienta de **reconocimiento web pasivo y liviano** en Python, pensada para bug bounty y laboratorios propios. A partir de un dominio autorizado:

1. **Busca subdominios** en registros públicos de Certificate Transparency ([crt.sh](https://crt.sh)), sin tocar al objetivo.
2. **Revisa cuáles responden** por HTTPS/HTTP: código de estado, redirección y título de la página.
3. **Detecta tecnologías** con lo que el servidor ya expone (cabeceras `Server`, `X-Powered-By`, cookies, `meta generator`, CDN).
4. **Marca cabeceras de seguridad faltantes**: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy y Permissions-Policy, además de cookies sin `Secure`/`HttpOnly`/`SameSite` y versiones expuestas.
5. **Genera un informe en Markdown** (y JSON opcional) listo para pegar en un write-up.

{% hint style="warning" %}
**Aviso de alcance y uso legal.** Usá esta herramienta **solo** sobre sistemas propios o sobre objetivos que estén **dentro del alcance escrito** de un programa de bug bounty o de una autorización formal. Probar sistemas ajenos sin permiso puede ser delito en tu país. Leé siempre las reglas del programa: muchos prohíben la automatización o limitan la velocidad de las peticiones. El autor no se hace responsable del mal uso.
{% endhint %}

## Qué hace y qué no hace

| Hace | No hace |
|---|---|
| Consulta pública a crt.sh | Fuerza bruta de subdominios o DNS |
| Un `GET /` por host (HTTPS, y HTTP si HTTPS no responde) | Fuzzing de rutas o parámetros |
| Lee como máximo 64 KB de cada respuesta | Envío de payloads o explotación |
| Respeta un intervalo mínimo entre peticiones (1 s por defecto) | Escaneo de puertos |
| Descarta todo lo que esté fuera del alcance declarado | Seguir redirecciones a otros dominios |

**Controles de seguridad incorporados**

- El alcance es **obligatorio** (`--scope` o `--scope-file`) y admite exclusiones (`!host`).
- Hay que **confirmar la autorización**: con `--acepto-alcance` o escribiendo `AUTORIZADO` cuando la herramienta lo pide. Sin eso no se envía ninguna petición.
- Límite de velocidad (`--delay`, mínimo 0,2 s), timeouts y tope de hosts (`--max-hosts`).
- Los valores de las cookies nunca se guardan en el informe, solo sus nombres.

## Instalación

Requiere Python 3.9 o superior.

```bash
git clone https://github.com/Aguil4-C4lv4/recon-web.git
cd recon-web
python -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -e .
```

## Uso

```bash
recon-web -d ejemplo.com --scope "ejemplo.com,*.ejemplo.com" --acepto-alcance -o informe.md
```

Con un archivo de alcance copiado del programa de bug bounty:

```text
# scope.txt
*.ejemplo.com
ejemplo.com
!pagos.ejemplo.com
```

```bash
recon-web -d ejemplo.com --scope-file scope.txt --json resultados.json
```

### Opciones principales

| Opción | Descripción |
|---|---|
| `-d, --domain` | Dominio raíz para buscar subdominios en crt.sh |
| `--hosts` | Hosts o URLs extra (lista separada por coma o archivo) |
| `--scope` / `--scope-file` | Alcance autorizado (obligatorio) |
| `--acepto-alcance` | Confirma la autorización sin pregunta interactiva |
| `--no-ct` | No consulta crt.sh, usa solo `--hosts` |
| `--delay` | Segundos entre peticiones (default 1.0) |
| `--timeout` | Timeout por petición (default 10 s) |
| `--max-hosts` | Máximo de hosts a sondear (default 50) |
| `--insecure` | No verifica certificados TLS (solo laboratorios propios) |
| `-o, --output` | Informe Markdown (default `informe-recon.md`) |
| `--json` | Guarda también los resultados en JSON |

### Leer el informe

El informe es Markdown, así que se lee mucho mejor renderizado que como texto crudo:

```bash
# En la terminal, con tablas y títulos dibujados
sudo apt install glow
glow informe.md

# En el navegador
pandoc informe.md -s -o informe.html && firefox informe.html
```

Para usarla sobre un sitio real con permiso, seguí la [guía paso a paso](uso-objetivo-real.md).

## Probalo sin tocar a nadie: laboratorio local

El repo trae un laboratorio con dos sitios en tu propia máquina, uno descuidado y otro bien configurado:

```bash
python examples/lab_server.py
# en otra terminal:
recon-web --hosts http://127.0.0.1:8080/,http://localhost:8081/ \
          --scope 127.0.0.1,localhost --acepto-alcance -o informe-lab.md
```

## Ejemplo de salida

Extracto de `examples/informe-ejemplo.md`, generado contra el laboratorio local:

```text
| Host                   | Estado | Título              | Tecnologías                                   |
|------------------------|--------|---------------------|-----------------------------------------------|
| http://127.0.0.1:8080/ | 200    | Intranet de pruebas | Apache/2.4.41, PHP/7.4.3, WordPress 6.4.2 ... |
| http://localhost:8081/ | 200    | Portal seguro       | nginx                                         |

Otras observaciones (127.0.0.1:8080):
- La cabecera x-powered-by expone versión: 'PHP/7.4.3'
- Cookie `PHPSESSID`: sin HttpOnly, sin SameSite
```

## Tests

```bash
pip install -r requirements-dev.txt
pytest
```

Los tests usan un servidor HTTP local; no hacen peticiones a Internet.

## Estructura

```text
reconweb/
  scope.py    # reglas de alcance y exclusiones
  ctlogs.py   # consulta a crt.sh
  probe.py    # sondeo HTTP con límite de velocidad
  tech.py     # detección de tecnologías
  headers.py  # cabeceras de seguridad y cookies
  report.py   # informe Markdown / JSON
  cli.py      # línea de comandos
examples/     # laboratorio local e informe de ejemplo
tests/
```

## Licencia

MIT. Código: [Aguil4-C4lv4/recon-web](https://github.com/Aguil4-C4lv4/recon-web).
