<p align="center">
  <img src="assets/merlin-eye.png" width="96" height="96" alt="">
</p>

<h1 align="center">Merlin Zen Tools</h1>

<p align="center">
  L’inventaire complet de votre infrastructure XCP-ng, en quelques minutes
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-Apache%202.0-blue" alt="Licence : Apache 2.0"></a>
  <img src="https://img.shields.io/badge/plateforme-Windows%20x64-0078D6" alt="Plateforme : Windows x64">
  <img src="https://img.shields.io/badge/Xen%20Orchestra-lecture%20seule-2e7d32" alt="Xen Orchestra : lecture seule">
</p>

<p align="center">
  <a href="README.md">English</a> | Français
</p>

Merlin Zen Tools (MZT) se connecte en lecture seule à Xen Orchestra et inventorie les pools XCP-ng qu’il gère : VMs, hôtes, stockage, réseaux, snapshots et sauvegardes. Le résultat est un classeur Excel de plus de 30 onglets, à filtrer, trier et partager. L’export est aussi possible en CSV ou en JSON.

Si vous connaissez RVTools pour VMware vSphere, MZT en reprend la philosophie : un outil Windows gratuit qui exporte l’inventaire complet de l’infrastructure dans Excel. MZT l’applique à XCP-ng, au travers de Xen Orchestra.

- Gratuit et open source, sous licence Apache 2.0. Sans compte ni limite de durée, entreprises comprises.
- Fonctionne sous Windows 10, 11 et Windows Server 2019 ou plus récent (x64). Rien à installer, aucun droit d’administrateur.
- Lecture seule : MZT ne modifie rien, ni dans Xen Orchestra ni dans vos pools.

## Comment ça marche

[![MZT en 30 secondes](assets/mzt-30s.jpg)](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4)

[Voir MZT en 30 secondes](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4) : de la demande d’inventaire au classeur Excel.

1. **Connectez Xen Orchestra.** Indiquez l’adresse de Xen Orchestra et le jeton d’accès d’un utilisateur en lecture seule. Le jeton est gardé dans le Gestionnaire d’identifiants de Windows.
2. **Lancez l’inventaire.** MZT interroge l’API de Xen Orchestra en lecture seule. Rien n’est modifié.
3. **Exportez.** En Excel, CSV ou JSON, depuis l’application ou en ligne de commande. Anonymisez l’export avant de le partager (noms, adresses IP, utilisateurs…).

## Le contenu du classeur

La première page résume l’infrastructure, et chaque problème apparaît en couleur dans l’onglet qui le détaille. Les principaux onglets :

| Onglet | Contenu |
| --- | --- |
| Synthèse | La collecte, les chiffres clés, les problèmes les plus graves, ce qui n’a pas pu être collecté et la légende des couleurs. |
| VMs | État, système d’exploitation, guest tools, vCPU, mémoire, disques et dernière sauvegarde de chaque machine virtuelle, avec ses adresses IP et MAC et ses tags. |
| Snapshots | VM d’origine, date, âge, taille et mémoire incluse de chaque snapshot. |
| Pools | Hôte maître, nombre d’hôtes et de VMs, version de XCP-ng, haute disponibilité. |
| Hôtes | Patchs manquants, processeurs, mémoire, version, modèle de serveur, numéro de série, démarrage. |
| Réseaux | Pool, nombre de VMs, VLAN et MTU de chaque réseau. Les cartes physiques et celles des VMs ont leurs propres onglets. |
| Stockage | Taille, espace utilisé, type et partage de chaque SR. Disques, connexions et disques orphelins ont leurs propres onglets. |
| VMs non sauvegardées | Les VMs sans sauvegarde réussie depuis 7 jours, d’après les journaux de sauvegarde de Xen Orchestra, avec le motif. |
| Santé | Contrôles automatiques ; chaque problème renvoie à l’onglet qui le détaille. |

### Contrôles de santé

- Snapshot de plus de 7 jours.
- SR rempli à plus de 80 % (avertissement) ou 90 % (critique).
- VM sans sauvegarde réussie depuis 7 jours (critique, ou avertissement si elle est arrêtée).
- Guest tools absents, patchs manquants, ISO montés et haute disponibilité désactivée sur un pool de plusieurs hôtes.

## Prérequis

- Windows 10 ou 11, ou Windows Server 2019 ou plus récent, x64. Aucun droit d’administrateur nécessaire.
- Xen Orchestra : la dernière version ou l’une des deux précédentes. MZT se connecte uniquement à Xen Orchestra, jamais directement à vos hôtes XCP-ng.
- Un utilisateur Xen Orchestra en lecture seule et son jeton d’accès. MZT voit les objets auxquels cet utilisateur a accès.
- Un accès HTTPS (port 443) du poste vers Xen Orchestra. Un certificat autosigné est accepté une fois son empreinte vérifiée.

## Téléchargement

Les versions officielles sont publiées sur le [site de Merlin Zen Tools](https://mzt.merlin-omnivision.com/fr/telechargement). Remplissez le court formulaire de la page de téléchargement : le lien de téléchargement vous est envoyé par e-mail. Chaque version comprend deux fichiers :

| Fichier | Rôle |
| --- | --- |
| `MerlinZenTools.exe` | L’application. |
| `mzt.exe` | La version en ligne de commande. |

Une version macOS est en préparation.

### Vérifier le fichier téléchargé

Chaque fichier est signé avec Authenticode (éditeur : Selceon), et son empreinte SHA-256 est publiée sur la page de téléchargement. Dans PowerShell :

```powershell
# Comparez avec l’empreinte SHA-256 de la page de téléchargement : True signifie que le fichier est intact.
(Get-FileHash .\MerlinZenTools.exe -Algorithm SHA256).Hash -eq '<SHA-256 de la page de téléchargement>'

# Vérifiez la signature : Status doit valoir Valid, et le signataire être Selceon.
Get-AuthenticodeSignature .\MerlinZenTools.exe | Format-List Status, SignerCertificate
```

## Ligne de commande

`mzt.exe` produit les mêmes exports que l’application (Excel, CSV ou JSON) : vous pouvez planifier vos inventaires avec le Planificateur de tâches de Windows.

## Confidentialité

- **Exécution locale.** L’inventaire est calculé et enregistré sur votre poste.
- **Aucune télémétrie.** Votre inventaire ne quitte votre poste que si vous l’envoyez vous-même.
- **Recherche de mises à jour.** Une fois par jour, MZT vérifie s’il existe une nouvelle version et ne transmet que son numéro de version. Cette vérification peut être désactivée.

## Merlin Omnivision et l’option Audit

MZT fonctionne seul. Avec [Merlin Omnivision](https://www.merlin-omnivision.fr/), vos exports alimentent l’audit d’infrastructure virtualisée et Migration Advisor, pour suivre votre parc dans la durée.

Depuis MZT, le bouton Audit envoie votre inventaire à Merlin Omnivision, seulement si vous le décidez. Un expert l’analyse et vous remet un rapport priorisé : risques, sauvegardes, capacité, mises à jour, recommandations. L’option Audit est payante ; MZT reste gratuit.

## Signaler un bug ou proposer une amélioration

Ouvrez une [issue](../../issues) dans ce dépôt.

Pour signaler une vulnérabilité, n’ouvrez pas d’issue publique : suivez les instructions du fichier [security.txt](https://mzt.merlin-omnivision.com/.well-known/security.txt).

## Licence

Merlin Zen Tools est un logiciel open source, sous [licence Apache, version 2.0](LICENSE).

Merlin Zen Tools est un produit Selceon. XCP-ng, Xen Orchestra et Vates sont des marques de Vates. Selceon n’est pas affilié à Vates. RVTools est une marque de son titulaire ; VMware et vSphere sont des marques de Broadcom. Merlin Zen Tools n’est ni affilié à leurs titulaires ni approuvé par eux.
