# Activer SSH sur Synology et accéder au data des packages customs

- Canonical URL: https://leandeep.com/activer-ssh-sur-synology-et-acc%C3%A9der-au-data-des-packages-customs/
- Author: Olivier Eeckhoutte
- Published: 2026-12-31T12:08:03+02:00
- Updated: 2026-12-31T12:08:03+02:00
- Language: fr
- Tags: tips
- License: CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)



## Introduction

Voici un conseil rapide pour activer et désactiver SSH sur son Synology. Cela peut être utilise pour temporairement exécuter un gros script de backup pour récupérer les data des packages SPK. ⁠

<br/>

## Procédure

Depuis le Terminal de votre Mac, via SSH:

1. Dans DSM, ouvrez Panneau de configuration > Terminal et SNMP > Terminal, activez SSH sur le port 22, puis appliquez. Documentation Synology
2. Dans le Terminal du Mac, connectez-vous avec un compte administrateur DSM:
   `ssh -p 22 votre_compte_DSM@192.168.1.2`
   Remplacez votre_compte_DSM par votre identifiant DSM et saisissez son mot de passe.
3. Pour explorer le dossier:
   ```
   sudo -i
   cd /var/packages/Memoria/var/data/objects/
   ls -lah
   ```
   > sudo demande à nouveau le mot de passe DSM.
