# Le Comptoir des Artisans

Dépôt des ressources officielles du serveur Minecraft du Comptoir et de son espace Discord.

## Le Veilleur · Minecraft 26.3 · 19 décembre 2026

[Le_Comptoir_v21_Veilleur_26.3.zip](Le_Comptoir_v21_Veilleur_26.3.zip) corrige la lecture des métadonnées du pack v20 en supprimant le champ obsolète `supported_formats` de `pack.mcmeta`. La plage déclarée reste comprise entre 88 et 99. Les 1 046 autres entrées du ZIP sont inchangées, y compris le skin du gardien, les badges et les traductions.

Le client Minecraft 26.3 a chargé cette version comme pack local, puis comme pack envoyé par un serveur de test. La version v20 reste disponible pour un retour arrière.

- Taille de 7 675 459 octets
- SHA-1 `9affca759b14bde124b897d0ec99197abc2d2d99`
- SHA-256 `d7def452d5755613aaafa7ad0c15d3a4b8d2aa63ad159d502f5ae91df01db74c`

[Version précédente](Le_Comptoir_v20_Veilleur_26.3.zip)

## Traduction OPAC 0.33.0 — 14 novembre 2026

`Le_Comptoir_v19_OPAC_FR_26.3.zip` complète le pack v18 avec la traduction du menu de gestion OPAC 0.33.0, notamment les catégories et options ajoutées sur Minecraft 26.3. Les 703 clés de la version installée sont couvertes ; 92 clés absentes de v18 sont ajoutées. Les 1 043 autres entrées restent identiques. Les variables de format et le CRC ZIP ont été vérifiés.

SHA-1 : `2a0fd61f8c5b7000bc7979eed800341d59b41c5c`. Taille : 7 673 511 octets. Le serveur doit pointer vers le ZIP à une révision immuable avec ce SHA-1. Le fichier anglais du pack reprend aussi la traduction française, comme dans les versions précédentes du pack serveur.

[Reconstruction](opac-fr-0.33.0/build_pack.py) · [Contrôles](opac-fr-0.33.0/validation.json).

## Player Armor Stand — 13 novembre 2026

`Le_Comptoir_v18_Player_Armor_Stand.zip` ajoute **Player Armor Stand 1.4 par ShorkBee** au pack effectivement distribué par le serveur. Les 600 fichiers existants hors métadonnées restent identiques à l’octet près ; les 444 fichiers du pack d’origine hors métadonnées sont conservés sans modification. L’archive contient 1 046 fichiers, dont 430 fichiers JSON et modèles validés, avec contrôle CRC ZIP.

Chaque joueur doit installer **[Entity Model Features (EMF)](https://modrinth.com/mod/entity-model-features)** et **[Entity Texture Features (ETF)](https://modrinth.com/mod/entitytexturefeatures)** dans son client Fabric. Un redémarrage complet du jeu charge ces mods. Ils ne sont pas des mods à installer sur le serveur dédié.

Le serveur distribue les ressources automatiquement. Les variantes s’activent en renommant un porte-armure avec une étiquette, ou en le renommant à l’enclume avant de le placer : `Male1`, `Female1`, `Male Sit1`, `Female Sit1`, `Male Right1`, etc., avec les numéros de 1 à 50. Les noms sont ceux du pack original ; il ne télécharge pas automatiquement le skin de n’importe quel pseudo.

Source : [Player Armor Stand, ShorkBee](https://modrinth.com/resourcepack/player-armor-stand), version `qheFIWLC`, identique à l’archive fournie par le propriétaire du serveur. SHA-1 source : `7e19ed33849c4b01b77fb29147dc086673e68000`. SHA-1 du pack combiné : `4de7593f1855647dc162d646982f5449bfe411ed` (7 665 451 octets).

[Reconstruction](player-armor-stand-20261113/build_pack.py) · [Contrôles](player-armor-stand-20261113/validation.json).

## Contenu

- `Taverne_Ranks_MCModels_32_Badges_v11_OPAC_BACAP_FR.zip` : **Profil +** dans la case de création OPAC, avec une explication au survol et les règles de nommage conservées.

- `Taverne_Ranks_MCModels_32_Badges_v10_OPAC_BACAP_FR.zip` : libellé de création de sous-profil raccourci en **Nouveau**, pour tenir devant le champ de saisie OPAC.

- `Taverne_Ranks_MCModels_32_Badges_v9_OPAC_BACAP_FR.zip` : libellés OPAC simplifiés : **Mes claims** et **Par défaut**, avec explication du profil parent dans les infobulles.

- `Taverne_Ranks_MCModels_32_Badges_v8_OPAC_BACAP_FR.zip` : pack complet v7 enrichi de la traduction BACAP 1.21 pour Minecraft 26.2. [Contrôles et crédits](bacap-fr-1.21/README.md).

- `Taverne_Ranks_MCModels_32_Badges_v7_OPAC_FR.zip` : pack complet v6 enrichi de tous les textes traduisibles OPAC 0.31.6 (614 clés, 93 infobulles), prêt pour la distribution au prochain démarrage du serveur.
- `Taverne_Ranks_MCModels_32_Badges_v6.zip` : version précédente, conservée pour le retour arrière.
- `Taverne_Ranks_MCModels_32_Badges_v3.zip` : ancienne version de grades et badges. Il intègre les guides d’interface Redstone Tweaks 2.5.5 avec des caractères d’espacement remappés afin d’éviter toute collision avec les badges de grades.
- `Taverne_Ranks_MCModels_32_Badges_v2.zip` : version intermédiaire qui réactive les guides clients, mais provoque une collision visuelle entre les caractères d’espacement de Redstone Tweaks et certains badges.
- `Taverne_Ranks_MCModels_32_Badges_v1.zip` : ancienne version qui masque les guides de conteneurs de packs clients.
- `branding/logo-principal.png` : logo principal haute définition du Comptoir.
- `branding/discord-icon.png` : variante 512 × 512 utilisée pour le serveur et le bot Discord.
- `branding/minecraft-icon.png` : variante simplifiée 64 × 64, optimisée pour la liste des serveurs Minecraft.

## Identité visuelle

Le logo adopte un médaillon de taverne avec le monogramme `LC` : pierre claire pour le `L`, bois ambré pour le `C`, fond en bois sombre et touche de lierre. La variante Minecraft réduit volontairement les textures et les petits reliefs afin de rester lisible à 64 × 64 pixels.

## Déploiement du pack

La version 3 conserve les véritables glyphes de grades sur `U+F801` à `U+F820` et remappe les caractères d’espacement des interfaces sur `U+E9xx`. Les recettes de l’alambic et les tableaux des conteneurs restent visibles sans afficher de badges parasites.

SHA-1 de `Taverne_Ranks_MCModels_32_Badges_v3.zip` :

```text
a4340398d3cee51396b5e8c2149cf72ac49081cd
```

Les éléments d’interface intégrés proviennent de Redstone Tweaks 2.5.5 par RexxStone, sous licence CC BY-NC-SA 4.0. L’attribution est également incluse dans l’archive.

L’archive `1.5.0` possède l’empreinte SHA-256 suivante avant encodage base64 :

```text
45e8aa6c520412492c450dc968623de36af87f1f4a93cfb213a1e12f851c0312
```

Aucun identifiant, mot de passe ou jeton n’est stocké dans ce dépôt.


## Traduction OPAC — 13 septembre 2026

La version 7 complète la traduction des menus, des messages et des infobulles d’OPAC 0.31.6 pour Minecraft 26.2. Les 82 entrées non concernées du pack v6 restent identiques à l’octet près. « Zone sauvage » reste en vert foncé. Les permissions et les protections du serveur ne sont pas modifiées.

SHA-1 : `b4c06262c266e7e6624091e19f110d1a497acba9` ; SHA-256 : `2c38d489cc87f3e25d7e6121600c1b1d63025f6143b480184d141d584e125d78` ; 131827 octets.

Les identifiants transmis littéralement par OPAC (par exemple `main`, `base`, `Chests`, `Villagers`) restent inchangés : le pack traduit les textes traduisibles et leurs explications, pas ces identifiants.

[Notice](opac-fr-0.31.6/README.md), [traduction](opac-fr-0.31.6/fr_fr.json), [contrôles](opac-fr-0.31.6/validation.json). Chargement des métadonnées et des 615 entrées (614 clés OPAC + alias historique Wilderness) validé avec les classes Minecraft 26.2. Rendu visuel en jeu à confirmer.

Reconstruction : Python 3, depuis `opac-fr-0.31.6`, exécuter `python3 translate.py`. Le script lit le pack v6 à la racine du dépôt et les textes anglais archivés, vérifie la couverture et conserve les autres ressources. La sortie reconstruite se trouve dans ce sous-dossier.


## BACAP — 14 septembre 2026

Pack v8 : **3 616 entrées BACAP**, cinq lacunes corrigées, JSON normalisé. Grades, badges et traduction OPAC conservés. **333 267 octets**, SHA-1 `c2520ca7994cd30be1be83ca50b0f3f77f5b7d6f`. Activation et rendu en jeu à confirmer après distribution du nouveau pack. [Documentation de préparation](bacap-fr-1.21/README.md).


## Libellés OPAC simplifiés — 14 septembre 2026

Le pack v9 remplace « Mes réglages » par « Mes claims » et « Hérité » par « Par défaut ». Les 93 infobulles précisent que ce dernier choix reprend le réglage du profil parent, par exemple `main` pour `base`. Il ne réinitialise pas les protections et ne déverrouille aucune option serveur.

Seuls les deux fichiers de langue OPAC changent : deux libellés et les explications correspondantes. Les 85 autres entrées du pack v8 restent identiques à l’octet près, notamment BACAP, les badges et les métadonnées. Le v8 reste disponible pour retour arrière.

**333451 octets**, SHA-1 `cabf64a53afc9652a8c3df51405d4c42b1409650`, SHA-256 `9a2726c916374653e7e90698cb0d3f14fbdc3858bccc712418e84d9968b6bb93`. Rendu en jeu à confirmer après distribution.

Reconstruction depuis la racine : `python3 opac-fr-0.31.6/clarify_labels_v9.py`. [Contrôles](opac-fr-0.31.6/validation-v9.json). Les fichiers historiques `translate.py` et `fr_fr.json` du sous-dossier restent les sources du v7 ; le script v9 applique les changements au pack v8 publié.


## Libellé de création OPAC — 30 septembre 2026

Le pack v10 remplace uniquement **Nouveau profil** par **Nouveau** dans les deux fichiers de langue OPAC. Le mod réserve 44 pixels au libellé ; sept lettres ASCII occupent au plus 42 pixels avec la police vanilla. Le champ, les boutons et l’infobulle restent inchangés.

Les 85 autres entrées du pack v9 sont identiques à l’octet près. JSON et CRC ZIP vérifiés ; rendu client à confirmer après distribution par le serveur.

**333447 octets**, SHA-1 `20b7f9ac0184f729574e3ab6b533d40621d3e385`, SHA-256 `5d1317ab626f6bcde2788cc5d6713e62d30b9ea9cfe9a862269dea4f446f1786`.

Reconstruction : `python3 opac-fr-0.31.6/shorten_create_label_v10.py`. [Contrôles](opac-fr-0.31.6/validation-v10.json).


## Profil et aide au survol OPAC — 1er octobre 2026

Le pack v11 remplace « Nouveau » par **« Profil + »** devant la case de saisie. En survolant cette ligne ou la case, l’infobulle précise : « Créer un nouveau sous-profil. Saisis son identifiant dans la case. » Les règles déjà affichées ensuite, dont l’identifiant unique et la limite de 16 caractères, restent intactes.

Seules deux clés dans chacun des deux fichiers de langue OPAC sont modifiées ; les 85 autres entrées du v10 restent identiques à l’octet près. Le libellé occupe environ 38 des 44 pixels disponibles avec la police vanilla.

**333469 octets**, SHA-1 `58203bd8bfcba390b1d2769287df482ee0d3f0d3`, SHA-256 `f78c88d934d33a29502c412898ffe3cb235bcecd838c40d0d5d9eae59161c6a3`. Reconstruction : `python3 opac-fr-0.31.6/profile_plus_tooltip_v11.py`. [Contrôles](opac-fr-0.31.6/validation-v11.json). Rendu en jeu à confirmer après distribution.
