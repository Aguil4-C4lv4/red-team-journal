---
description: "Forense de git: lo que se borra en un commit sigue en el historial."
icon: code-branch
cover: ../../.gitbook/assets/cover-ctf.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Borrado Pero No Desaparecido

`git` `forense` `secretos`

| Campo | Valor |
| --- | --- |
| Evento | Sherlock'd CTF 2026 |
| Categoría | Ingeniería inversa (forense de git) |
| Puntos | 50 |

## Resumen

Watson "revisó cada archivo" de su repo, pero nunca el historial. Descarté dos flags falsas a la vista y encontré la real en un commit viejo que agregaba un token de depuración, borrado dos días después.

## 1. Pistas del enunciado

| Frase | Interpretación |
| --- | --- |
| "Revisé cada archivo" | Solo revisó el estado actual |
| "Nunca fue uno para la historia" | No revisó el historial de git |
| El título | Lo que se borra sigue en los commits anteriores |

## 2. Las flags falsas

El repo tenía un `flag.txt` a la vista y otra flag en las notas. Las dos eran trampas: una decía, en leet, "dejá de hacer grep, empezá a cavar".

## 3. El historial

```bash
git log --all --oneline --stat
```

Dos commits destacaban: uno agregaba un token temporal en un archivo de configuración y otro lo quitaba "por seguridad".

```bash
git show <commit>
```

El commit original seguía intacto con el token, que era la flag y coincidía con el título del reto.

## 4. Otros comandos útiles

```bash
git log -p --all | grep -i "<prefijo>"
git log --all -S "<texto>" --oneline
git log --all -p -- config/debug.py
git branch -a; git tag; git stash list
git fsck --lost-found
trufflehog git file://.
gitleaks detect
```

{% hint style="danger" %}
No publico la flag, contraseñas ni claves del reto.
{% endhint %}

## Lección aprendida

Borrar un secreto en un commit nuevo no lo elimina: cualquiera que clone el repo lo ve.

## Mitigación

Rotar el secreto de inmediato y reescribir el historial con `git filter-repo` o BFG Repo-Cleaner. Sumar `gitleaks` o `trufflehog` antes de cada push.
