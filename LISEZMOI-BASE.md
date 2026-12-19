# Fichier base protégé — mode d'emploi

## À faire une seule fois
1. Supabase > SQL Editor : colle et exécute `PROTECTION_BASE.sql`.
2. Vérifie Authentication > Policies > base_pos (voir la dernière ligne du fichier).
3. Copie les fichiers dans le projet, lance `npm install`, passe `version` à `1.0.5` dans app.json (déjà fait dans le zip complet), fabrique l'APK et publie la release `v1.0.5` avec le tag identique et l'APK `suivistockvente.apk` de CE build.

## Ce qui change
- **Admin, fiche d'un utilisateur, carte « Fichier base »**
  - Aucune base : bouton « Importer le fichier base (.xlsx) ». Un seul import possible.
  - Base existante : « Import verrouillé », date et nombre de lignes.
  - « Ajouter des lignes (.xlsx) » : n'ajoute que les STKB absents (jamais de remplacement).
  - « Réinitialiser la base » : supprime toutes les lignes après saisie du mot SUPPRIMER ; seule façon de réimporter.
- **Vérifier un numéro**
  1. Recherche d'abord dans la base ; si trouvé : résultat + « Modifier les informations ».
  2. Sinon dans le fichier seuil ; si trouvé : « Trouvé dans le fichier seuil, pas dans ta base » + bouton « Ajouter à ma base » (formulaire NOM, LOCALITE, NUMERO PERSONNEL ; STKB verrouillé).
  3. Base vide : cet ajout crée la base (colonnes STKB, NOM, LOCALITE, NUMERO PERSONNEL). Base existante : la ligne s'ajoute avec les mêmes colonnes ; les autres lignes ne changent pas.
  4. Introuvable partout : « Rien ne correspond ».
- Aucun chemin de l'appli ne remplace une ligne existante autrement que par « Modifier les informations » (nom, localité, numéro personnel).

---
# E-recharge Zebra / Conversion Dual Wallet (version 1.0.6)

## À faire une seule fois
1. Supabase > SQL Editor : exécute `ZEBRA_DW.sql` (colonne `canal` + fonctions). Le fichier peut être relancé sans risque, même si tu l'as déjà exécuté : il met aussi à jour les fonctions de l'historique.
2. **Réimporte les fichiers de ventes déjà chargés** (même fichier, même bouton d'import) : l'import ne duplique rien et renseigne le canal des ventes déjà présentes. Tant qu'une vente n'est pas classée, elle apparaît dans « À vérifier ».
3. Passe `version` à `1.0.7` (déjà fait dans app.json), fabrique l'APK, publie la release `v1.0.7` avec l'APK de CE build.

## Historique de vente (Historique > Ventes)
- Liste des jours : chaque jour affiche E-recharge Zebra et Conversion Dual Wallet.
- Détail d'un jour : répartition avec le nombre de ventes par canal, puis « Ventes du jour » (une par une, avec filtre par canal).

## Règle de classement (vérifiée sur 5 exports réels)
- Expéditeur = TANGO_DW (657999999) ET MRP supérieur d'environ 4 % à la quantité : **Conversion Dual Wallet**.
- Expéditeur = l'utilisateur ET MRP égal à la quantité : **E-recharge Zebra**.
- Signaux contradictoires : **À vérifier** (jamais compté au hasard).
- On ne compte que les ventes « New POS » ; le montant reste le MRP.
