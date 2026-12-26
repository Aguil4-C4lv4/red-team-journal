---
description: La plantilla que uso para cada write-up.
icon: file-lines
cover: ../.gitbook/assets/cover-metodo.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Plantilla de write-up

Copiá esta estructura para cada máquina nueva.

```markdown
# <Máquina>

`etiqueta` `etiqueta` `etiqueta`

| Campo | Valor |
| ----- | ----- |
| Plataforma | |
| Dificultad | |
| Sistema operativo | |
| Fecha | |
| Tiempo total | |

## Resumen
Dos o tres líneas: cómo entré y cómo escalé.

## 1. Reconocimiento
Comandos de nmap y puertos abiertos.

## 2. Enumeración
Qué encontré en cada servicio. Qué probé que no funcionó y por qué.

## 3. Acceso inicial
Vulnerabilidad, exploit o técnica. Comandos exactos y captura.

## 4. Escalada de privilegios
Enumeración local, vector, comandos y root o SYSTEM.

## 5. Flags
Ubicación de cada flag. Sin valores.

## 6. Lecciones aprendidas
Técnicas nuevas y qué haría distinto.

## 7. Mitigación
Qué debería corregir el dueño del sistema.
```
