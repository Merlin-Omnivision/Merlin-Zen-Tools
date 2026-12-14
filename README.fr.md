<p align="center">
  <img src="assets/merlin-eye.png" width="96" height="96" alt="">
</p>

<h1 align="center">Merlin Zen Tools</h1>

<p align="center">
  L’inventaire complet de votre infrastructure XCP-ng, en quelques minutes
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-Apache%202.0-blue" alt="Licence : Apache 2.0"></a>
  <img src="https://img.shields.io/badge/plateforme-Windows%20x64%20%7C%20macOS-0078D6" alt="Plateforme : Windows x64, macOS">
  <img src="https://img.shields.io/badge/Xen%20Orchestra-lecture%20seule-2e7d32" alt="Xen Orchestra : lecture seule">
</p>

<p align="center">
  <a href="README.md">English</a> | Français
</p>

Merlin Zen Tools (MZT) se connecte en lecture seule à Xen Orchestra et inventorie les pools XCP-ng qu’il gère : VMs, hôtes, stockage, réseaux, snapshots et sauvegardes. Le résultat est un classeur Excel de plus de 30 onglets, à filtrer, trier et partager. L’export est aussi possible en CSV ou en JSON, avec un schéma d’architecture pour draw.io.

Si vous connaissez RVTools pour VMware vSphere, MZT en reprend la philosophie : un outil Windows gratuit qui exporte l’inventaire complet de l’infrastructure dans Excel. MZT l’applique à XCP-ng, au travers de Xen Orchestra.

- Gratuit et open source, sous licence Apache 2.0. Sans compte ni limite de durée, entreprises comprises.
- Fonctionne sous Windows 10 ou 11 (x64) et sur les Mac à puce Apple sous macOS 13 ou plus récent. Rien à installer, aucun droit d’administrateur.
- Lecture seule : MZT ne modifie rien, ni dans Xen Orchestra ni dans vos pools.

## Comment ça marche

[![MZT en 30 secondes](assets/mzt-30s.jpg)](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4)

[Voir MZT en 30 secondes](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4) : de la demande d’inventaire au classeur Excel.

1. **Connectez Xen Orchestra.** Indiquez l’adresse de Xen Orchestra et un jeton d’accès créé dans Xen Orchestra. Le jeton est gardé dans le coffre de secrets du système (Gestionnaire d’informations d’identification sous Windows, Trousseau sur Mac), jamais dans un fichier.
2. **Lancez l’inventaire.** MZT interroge l’API de Xen Orchestra en lecture seule. Rien n’est modifié.
3. **Exportez.** En Excel, CSV ou JSON, depuis l’application ou en ligne de commande, avec un schéma d’architecture pour draw.io depuis l’application. Anonymisez l’export avant de le partager (noms, adresses IP, utilisateurs…).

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

## Schéma d’architecture

Depuis l’application, l’export peut ajouter un fichier `.drawio` qui dessine la plateforme telle que Xen Orchestra la décrit, sur des pages A3 paysage. Il s’ouvre dans [draw.io](https://www.drawio.com/) (diagrams.net), en ligne ou installé.

![Page d’un hôte du schéma draw.io : cartes réseau reliées aux réseaux, stockage partagé et une carte par VM avec son système, ses adresses, sa sauvegarde et ses problèmes de santé](assets/mzt-drawio-host.png)

*Une page d’hôte du schéma, avec des données fictives.*

- **Vue d’ensemble :** le serveur Xen Orchestra, les sites, chaque pool avec ses hôtes, son stockage partagé, sa capacité N+1 et la HA, puis les dépôts et proxys de sauvegarde.
- **Une page par pool :** les réseaux et leurs sous-réseaux, les hôtes dans leur baie avec leurs cartes réseau reliées aux réseaux, le stockage partagé et les VMs de chaque hôte.
- **Une page par hôte :** modèle, CPU, mémoire, licence, GPU, cartes réseau et SR atteints, puis une carte par VM.
- **Sauvegardes :** ce qui est sauvegardé, les tâches avec leur planification en clair, leur rétention et leur dernière exécution, et les dépôts où elles écrivent.

Les calques se masquent, un clic mène d’une page à l’autre et le survol d’une forme affiche ses détails et ses problèmes de santé. Les étiquettes Xen Orchestra `site:<nom>` sur les pools et `baie:<nom>` (ou `rack:<nom>`) sur les hôtes deviennent des cadres.

## Prérequis

- Windows 10 ou 11, 64 bits (x64), ou macOS 13 ou plus récent sur un Mac à puce Apple (pas de version pour les Mac à processeur Intel). Aucun droit d’administrateur nécessaire.
- Xen Orchestra 6.9 ou plus récent (xo-server 5.211.0 et plus). MZT se connecte uniquement à Xen Orchestra, jamais directement à vos hôtes XCP-ng.
- Un jeton d’accès Xen Orchestra. MZT voit les objets auxquels le compte du jeton a accès : pour un inventaire complet, utilisez un compte administrateur. MZT ne fait que lire ; créez un jeton réservé à MZT, avec une date d’expiration.
- Un accès HTTPS (port 443) du poste vers Xen Orchestra. Un certificat autosigné est accepté une fois son empreinte vérifiée.

## Téléchargement

Les versions officielles sont publiées sur le [site de Merlin Zen Tools](https://mzt.merlin-omnivision.com/fr/telechargement). Remplissez le court formulaire de la page de téléchargement : le lien de téléchargement vous est envoyé par e-mail. Chaque version comprend l’application et la version en ligne de commande :

| Fichier | Rôle |
| --- | --- |
| `MerlinZenTools.exe` | L’application pour Windows. |
| `mzt.exe` | La version en ligne de commande pour Windows. |
| `Merlin Zen Tools.app` | L’application pour Mac. |
| `mzt` | La version en ligne de commande pour Mac. |

Apple n’a pas notarié l’application Mac : au premier lancement, autorisez-la dans Réglages Système, Confidentialité et sécurité, avec le bouton « Ouvrir quand même ».

Le [guide utilisateur](https://mzt.merlin-omnivision.com/guides/mzt-guide-utilisateur.pdf) (PDF) décrit l’installation, la connexion à Xen Orchestra, les exports, l’option Audit, la ligne de commande et le dépannage.

### Vérifier le fichier téléchargé

L’empreinte SHA-256 de chaque fichier est publiée sur la page de téléchargement, et les fichiers Windows sont signés avec Authenticode (éditeur : Selceon). Dans PowerShell :

```powershell
# Comparez avec l’empreinte SHA-256 de la page de téléchargement : True signifie que le fichier est intact.
(Get-FileHash .\MerlinZenTools.exe -Algorithm SHA256).Hash -eq '<SHA-256 de la page de téléchargement>'

# Vérifiez la signature : Status doit valoir Valid, et le signataire être Selceon.
Get-AuthenticodeSignature .\MerlinZenTools.exe | Format-List Status, SignerCertificate
```

Sur Mac, comparez le résultat de `shasum -a 256` avec l’empreinte de la page de téléchargement.

## Ligne de commande

`mzt` (`mzt.exe` sous Windows) fait la même collecte que l’application et exporte en Excel, CSV ou JSON, sans fenêtre : vous pouvez planifier vos inventaires, par exemple avec le Planificateur de tâches de Windows. Il sait aussi préparer et envoyer les audits.

## Confidentialité

- **Exécution locale.** L’inventaire est calculé et enregistré sur votre poste.
- **Aucune télémétrie.** MZT ne parle qu’à votre Xen Orchestra : ni statistiques d’usage, ni compte, ni recherche de mises à jour.
- **Audit, seulement si vous le lancez.** MZT envoie à Merlin Omnivision un paquet anonymisé, seulement quand vous cliquez sur Envoyer. La table qui redonne les vrais noms ne quitte jamais votre poste.

## Merlin Omnivision et l’option Audit

MZT fonctionne seul. Avec [Merlin Omnivision](https://www.merlin-omnivision.fr/), vos exports alimentent l’audit d’infrastructure virtualisée et Migration Advisor, pour suivre votre parc dans la durée.

Avec une clé de licence fournie par Merlin Omnivision, MZT prépare un paquet anonymisé de votre inventaire et l’envoie, seulement quand vous cliquez sur Envoyer ; sans accès à Internet, vous déposez vous-même le paquet sur le site de Merlin Omnivision. Le rapport revient dans MZT, qui y remet vos vrais noms. Il couvre l’état des lieux de la plateforme, les bonnes pratiques, la posture de sécurité, les dernières informations de Vates pour vos versions et des recommandations. L’option Audit est payante ; MZT reste gratuit.

## Signaler un bug ou proposer une amélioration

[Ouvrez un ticket](../../issues/new/choose) avec le formulaire **Bug** ou **Suggestion**. Consultez d’abord les [tickets existants](../../issues) : le vôtre y est peut-être déjà.

Les tickets sont publics : n’y mettez ni adresse de Xen Orchestra, ni nom de serveur ou de VM, ni adresse IP, ni jeton, ni clé de licence. Pour partager des données, utilisez l’export anonymisé de MZT. Sans compte GitHub, écrivez à contact@selceon.com.

Pour signaler une vulnérabilité, n’ouvrez pas de ticket public : voir [SECURITY.md](SECURITY.md).

## Licence

Merlin Zen Tools est un logiciel open source, sous [licence Apache, version 2.0](LICENSE).

Merlin Zen Tools est un produit Selceon. XCP-ng, Xen Orchestra et Vates sont des marques de Vates. Selceon n’est pas affilié à Vates. RVTools est une marque de son titulaire ; VMware et vSphere sont des marques de Broadcom. Merlin Zen Tools n’est ni affilié à leurs titulaires ni approuvé par eux.
