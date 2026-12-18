# Docker Desktop ne démarre plus : WSL ne peut pas utiliser l’hyperviseur Windows

18 décembre 2026 · kevinlau14

## Symptôme

Docker Desktop refuse de démarrer et affiche : « WSL could not use the Windows hypervisor », avec le code **HCS_E_HYPERV_NOT_INSTALLED**. Le message précise que l’hyperviseur Windows tourne bien et que le réglage de démarrage (hypervisorlaunchtype) n’est pas en cause.

Conséquence : aucun conteneur ne démarre (GLPI, MariaDB, PostgreSQL, Grafana, SearXNG), donc Jarvis ne démarre pas non plus.

Contexte : PC Windows 11 24H2 (version 26100), qui fait aussi tourner une VM VirtualBox.

## Diagnostic

Le diagnostic a montré que la fonctionnalité « Plateforme de machine virtuelle » restait bloquée en **EnablePending**. Toutes les commandes se lancent dans PowerShell **en administrateur**.

| Commande                                                                                            | Résultat obtenu                                                    | Ce que ça veut dire                                                      |
|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------------------------|
| `Get-Service vmcompute \| Select Name, Status, StartType` | Running, Manual                                                    | Le service qui relie WSL à l’hyperviseur tourne : il n’est pas en cause. |
| `wsl --status` | Distribution Ubuntu, version 2 ; « WSL1 n’est pas pris en charge » | Normal : Docker utilise WSL2, le message sur WSL1 est sans importance.   |
| `Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform \| Select FeatureName, State` | **EnablePending**                                                  | La fonctionnalité est demandée mais pas installée : c’est la cause.      |
| `Get-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform \| Select FeatureName, State` | Disabled                                                           | Normal : Docker n’en a pas besoin.                                       |

Attention : Get-WindowsOptionalFeature n’accepte qu’un seul nom de fonctionnalité à la fois. Avec deux noms séparés par une virgule, la commande échoue (« Impossible de convertir System.Object\[\] en type System.String »).

## Cause

La « Plateforme de machine virtuelle » (VirtualMachinePlatform), dont WSL2 a besoin pour utiliser l’hyperviseur, n’arrivait pas à finir de s’installer. Un simple redémarrage ne suffisait pas : l’état restait EnablePending.

La réserve interne des fichiers système de Windows (dossier C:\Windows\WinSxS, dans laquelle Windows puise pour installer une fonctionnalité) était abîmée. Windows ne trouvait donc pas les fichiers nécessaires pour terminer l’installation.

## Résolution

La réparation de la réserve système par DISM, suivie d’un redémarrage, a débloqué la situation. Compter environ une heure, dont l’essentiel pour DISM.

1.  Redémarrer complètement le PC (pas un simple arrêt, à cause du démarrage rapide de Windows) :

```powershell
shutdown /r /t 0
```

2.  Si l’état est toujours EnablePending, réparer la réserve système. Durée observée : environ 1 h 15, avec de longs paliers sans progression vers 62 %, 70 % et 100 %.

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

3.  Attendre le message « L’opération de restauration s’est terminée correctement », puis vérifier les fichiers système en service et redémarrer :

```powershell
sfc /scannow
shutdown /r /t 0
```

4.  Vérifier que la fonctionnalité est installée, puis mettre WSL à jour :

```powershell
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform | Select FeatureName, State
wsl --update
```

Le résultat attendu est **Enabled**.

5.  Lancer Docker Desktop, attendre qu’il soit prêt, puis lancer Jarvis.

Si l’état reste EnablePending malgré tout : Paramètres → Système → Récupération → « Résoudre les problèmes à l’aide de Windows Update » → Réinstaller maintenant. Windows se réinstalle dans la même version en gardant les fichiers, les programmes, Docker et les conteneurs (environ une heure). Pour voir l’erreur exacte : `Get-Content C:\Windows\Logs\DISM\dism.log -Tail 40`.

Ce qu’il ne faut pas faire : `bcdedit /set hypervisorlaunchtype auto`. Le message de Docker indiquait déjà que l’hyperviseur tournait ; ce réglage n’était pas en cause.

## Pièges rencontrés

Le plus gros piège : DISM a semblé bloqué pendant près d’une heure alors qu’il était seulement en pause, à cause d’un clic dans la fenêtre.

- **Un clic dans la fenêtre PowerShell met le programme en pause.** La fenêtre passe en mode « Sélection » (le titre commence par « Sélectionner ») et DISM s’arrête dès qu’il veut afficher quelque chose. Dans le Gestionnaire des tâches, « Windows Modules Installer Worker » et « Dism Host Servicing Process » restaient à 0 % de processeur et de disque. Appuyer sur **Échap** (ou Ctrl+C) fait reprendre : DISM est passé de 69,8 % à 84,9 % d’un coup.

- **Un pourcentage figé ne veut pas dire bloqué.** Pour savoir si DISM travaille, regarder l’heure des dernières lignes du journal : `Get-Content C:\Windows\Logs\CBS\CBS.log -Tail 5`. Si elle avance, il travaille.

- **À 100 %, DISM peut encore travailler 10 à 15 minutes** avant d’afficher son message final.

- **Ne pas interrompre DISM au hasard.** Ne l’arrêter qu’après avoir vérifié qu’il n’y a plus aucune activité (journal, disque, processeur) depuis au moins 30 minutes, et hors mode Sélection.

- **Pas de mise en veille pendant la réparation** : PC branché, veille réglée sur Jamais dans Paramètres → Système → Alimentation.

## À retenir

Si Docker affiche à nouveau HCS_E_HYPERV_NOT_INSTALLED, vérifier d’abord l’état de VirtualMachinePlatform : c’est la commande qui a donné la cause.

- Après une mise à jour de Windows, faire un vrai redémarrage (`shutdown /r /t 0`) avant de lancer Docker.

- Docker (WSL2) et VirtualBox cohabitent avec l’hyperviseur Windows activé ; VirtualBox est alors un peu plus lent. Désactiver l’hyperviseur pour VirtualBox empêche Docker, donc Jarvis, de démarrer.

- Pendant une réparation longue (DISM, sfc), ne pas cliquer dans la fenêtre PowerShell.

- Les réparations DISM et sfc ne touchent ni aux documents, ni aux programmes, ni aux conteneurs : les données de GLPI et de Jarvis restent intactes.
