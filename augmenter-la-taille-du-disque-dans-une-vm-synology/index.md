# Augmenter la taille du disque dans une VM Synology

- Canonical URL: https://leandeep.com/augmenter-la-taille-du-disque-dans-une-vm-synology/
- Author: Olivier Eeckhoutte
- Published: 2026-12-31T11:08:03+02:00
- Updated: 2026-12-31T11:08:03+02:00
- Language: fr
- Tags: tips
- License: CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)



## Introduction

Pour augmenter le disque d'une VM sur Synology, il faut élargir le disque virtuel dans **Virtual Machine Manager**, puis étendre la partition et le système de fichiers à l'intérieur du système d'exploitation invité. ⁠

<br/>

## Procédure

* Dans VMM, sélectionnez la VM > Action > Modifier, onglet Stockage, puis augmentez la taille du disque virtuel (seulement à la hausse, impossible de réduire). ⁠

* Démarrez la VM et installez cloud-guest-utils (`sudo apt-get install -y cloud-utils`). ⁠

* Étendez la partition: `sudo growpart /dev/sda 1` (adaptez selon lsblk). ⁠

* Redimensionnez le système de fichiers: `sudo resize2fs /dev/sda1` pour ext4, ou `lvextend -l +100%FREE` suivi de `resize2fs` si vous utilisez LVM. ⁠
