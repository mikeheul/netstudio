# Historique des versions

Les versions les plus récentes sont en haut.

## 2.14.0

- **Baie : PDU et onduleur (UPS)** : deux nouveaux équipements (palette « Alimentation ») à monter en baie. Le PDU occupe 1 U (10, 16 ou 32 A), l'onduleur 2 U (1 000, 1 500 ou 3 000 W).
- **Puissance de la baie** : la capacité vient désormais des PDU et onduleurs montés dans la baie (la plus faible des deux). Sans eux, la puissance n'est pas estimable et la baie l'indique.
- **Onduleur** : estimation de l'autonomie sur batterie selon la consommation ; alertes en cas de surcharge, d'absence de PDU ou d'onduleur.

## 2.13.1

- **DHCP (serveurs)** : nouveau champ **Fin de plage** à côté du début de plage ; le serveur n'attribue plus d'adresse au-delà.
- **Aperçu des interfaces** : indique si l'adresse IP est **statique** ou **dynamique (DHCP)**.
- **Exercices** : les trames d'un exercice qui n'étaient pas encore jouées ne se rejouent plus dans l'exercice suivant.
- **Énoncés** : les ports sont écrits comme sur le schéma (Fa0/1, Gi0/1) au lieu de f0/1 et g0/1.
- **Aide `?`** : les commandes n'apparaissent plus en double (par exemple en mode `config-subif` d'un routeur).
- **Exercice VLAN et trunk** : le post-it ne passe plus derrière PC1.

## 2.13

- **Nouveau logo** : icône de l'application, de la barre de navigation et de l'onglet mis à jour.
- **Port-security** (commutateurs) : `switchport port-security`, `maximum`, `violation protect|restrict|shutdown`,
  `mac-address`, `mac-address sticky`, `clear port-security`.
  - Un appareil non autorisé est bloqué selon le mode choisi ; en mode `shutdown`, le port passe en **err-disabled**
    (affiché en rouge sur le schéma) et se réactive par `shutdown` puis `no shutdown`.
  - Commandes d'affichage : `show port-security`, `show port-security interface`, `show port-security address`,
    `show interfaces status err-disabled`.
- **Commandes inconnues refusées** : une faute de frappe (ex. `spanning-tree poert`) donne maintenant l'erreur
  `% Invalid input detected`. Les options acceptées mais non simulées (portfast, bpduguard, speed, duplex, storm-control…)
  s'affichent dans la configuration et indiquent discrètement qu'elles n'ont pas d'effet dans la simulation.
- **Messages système** : `shutdown` / `no shutdown` affichent les messages IOS (`%LINK-5-CHANGED`, `%LINEPROTO-5-UPDOWN`),
  y compris côté voisin ; nouvelle commande `show logging`.
- **Configuration en texte** : le bouton *Appliquer* applique aussi les suppressions (une exclusion DHCP retirée ne revient plus).
- **Services** : les sections ouvertes ou fermées d'un serveur restent telles quelles après une modification.
- **SSH** disponible sur les postes Windows.
- **Noms des ports et adresses** toujours affichés au premier plan, lisibles au-dessus des câbles et des noms d'équipements.
- **Préférences** (Paramètres) : animation des paquets après une commande de terminal (désactivée par défaut),
  invite de commandes placée à la suite du texte.

## 2.12

- **Fichier lié** : enregistrement dans un fichier précis au lieu de télécharger un nouveau JSON à chaque sauvegarde.
  - *Enregistrer* (Ctrl+S), *Enregistrer sous* (Ctrl+Maj+S), *Ouvrir* (Ctrl+O), utilisables même depuis le terminal.
  - Pastille d'état du fichier dans l'en-tête (point orange : modifications non enregistrées) et nom du fichier dans la barre de titre.
  - Sauvegarde automatique optionnelle, détection d'un conflit si le fichier a été modifié ailleurs,
    reprise du dernier fichier au démarrage.
  - À la fermeture, proposition d'enregistrer s'il reste des modifications ; avertissement avant de remplacer un schéma non enregistré.
  - Repli sur le téléchargement classique quand l'API de fichiers n'est pas disponible.

## 2.11.2

- Première version distribuée en application Windows portable (Electron), avec icône.
- Nouvelle barre de navigation sobre : fond bleu nuit, boutons arrondis, logo en dégradé.
- Barre de navigation corrigée entre 1440 et 1660 px de large : les libellés passent en
  icônes plus tôt, le bouton « Enregistrer » n'est plus coupé.
- Vue physique en thème sombre : fond, pastilles de longueur de câble et échelle adaptés.

## 2.10 et antérieures

*Historique à compléter.*
