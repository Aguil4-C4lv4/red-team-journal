---
description: Cómo encaro cada máquina, de punta a punta.
icon: diagram-project
cover: ../.gitbook/assets/cover-metodo.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Cómo trabajo

Cada máquina la encaro con el mismo proceso. Así es fácil de repetir, de revisar y de convertir en un informe.

{% stepper %}
{% step %}
### Reconocimiento

Escaneo completo de puertos TCP y después un escaneo de versiones y scripts sobre los puertos abiertos. Agrego los nombres de host a `/etc/hosts`.
{% endstep %}

{% step %}
### Enumeración

Reviso cada servicio por separado. Anoto lo que encuentro y también lo que probé y no funcionó, con el motivo.
{% endstep %}

{% step %}
### Acceso inicial

Identifico la vulnerabilidad o la técnica, la entiendo antes de usarla y documento los comandos exactos.
{% endstep %}

{% step %}
### Escalada de privilegios

Enumeración local, vector, comandos y llegada a root o SYSTEM.
{% endstep %}

{% step %}
### Informe

Resumen, lecciones aprendidas y mitigación, como se lo entregaría al dueño del sistema.
{% endstep %}
{% endstepper %}

***

## Reglas que sigo

* Solo pruebo en entornos autorizados: laboratorios y plataformas de práctica.
* No publico contraseñas, hashes ni valores de flags.
* Solo publico write-ups de contenido que la plataforma permite publicar.
* Cada comando nuevo va a mi [cheatsheet](cheatsheet.md).
