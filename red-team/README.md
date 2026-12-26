---
description: "Seguridad ofensiva: emulación de adversarios, Active Directory y pentesting."
icon: skull
cover: ../.gitbook/assets/cover-redteam.jpg
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# Red Team

Acá junto lo que practico de seguridad ofensiva pensado como un red team: entrar, moverse y escalar como lo haría un adversario real, y documentarlo como un informe.

{% hint style="warning" %}
Todo lo que está acá lo hice en laboratorios y plataformas de práctica autorizadas.
{% endhint %}

## Lo que ya tengo

| Write-up | Técnica de red team |
| --- | --- |
| [Responder](../hack-the-box/starting-point/responder.md) | Captura de NetNTLMv2 con un servidor SMB falso, crackeo y acceso por WinRM |
| [Cinderhall Claims Bureau](../ctf/sherlockd/cinderhall-claims-bureau.md) | Encadenar fallas web hasta un servicio interno con SSRF |
| [Scotland Yard](../ctf/sherlockd/scotland-yard.md) | OSINT sobre un repo público y secretos en el historial de git |
| [Borrado Pero No Desaparecido](../ctf/sherlockd/borrado-pero-no-desaparecido.md) | Secretos filtrados en el historial de git |

## Lo que viene

| Tema | Estado |
| --- | --- |
| Active Directory: enumeración con BloodHound | Próximamente |
| Kerberoasting y AS-REP Roasting | Próximamente |
| Movimiento lateral y pivoting | Próximamente |
| Persistencia y evasión básica | Próximamente |
| Emulación de adversarios con MITRE ATT&CK | Próximamente |
