# Suivi des compétences — BAC PRO Métiers de la Logistique

## Démarrage rapide

1. Téléchargez les **deux** fichiers de ce dépôt (bouton *Code → Download ZIP*, ou cliquez sur chaque
   fichier puis sur l'icône ⬇ *Download raw file*).
2. **Supprimez les anciennes copies** sur votre ordinateur pour ne pas rouvrir une ancienne version.
3. Ouvrez le fichier **HTML** dans votre navigateur : saisissez compétences (scénarios / PFMP) et
   **attitudes** (onglet *Attitudes*).
4. Cliquez sur **📋 Classeur** (sur le scénario / la PFMP) ou **📋 Copier les attitudes pour le classeur**,
   puis dans Excel : feuille **Données**, case **A2**, **Ctrl+V**.

**Comment vérifier que vous avez les bons fichiers ?**
- Classeur, feuille `Données`, ligne 1 :
  `Élève | Période | Date | Compétence / attitude (code OU libellé…) | Note | Commentaire | Code (auto) | …`
  et feuille `Referentiel` = **70 compétences** (6 blocs, dont 10 attitudes dans le bloc 5).
- Classeur : la **première feuille** est `Tableau de bord`, avec les indicateurs de classe en haut et une
  **VUE CLASSE** d'une ligne par élève ; chaque onglet élève commence par un bandeau **INFORMATIONS CLÉS DE L'ÉLÈVE**.
- HTML : l'onglet **Attitudes** doit apparaître dans la barre de navigation, et le bouton **📋 Classeur**
  sur chaque scénario / PFMP.

Deux outils complémentaires qui partagent **le même référentiel** (70 éléments, 6 blocs) :

| Fichier | Rôle |
|---|---|
| [`suivi-formation-scenarios-pfmp.html`](suivi-formation-scenarios-pfmp.html) | Application de saisie (navigateur) : élèves, scénarios, PFMP, compétences **et attitudes professionnelles**. Gestion des critères du bloc 5. Données sauvegardées dans le navigateur (export JSON régulier recommandé). |
| [`Suivi_competences_BACPRO_Logistique.xlsx`](Suivi_competences_BACPRO_Logistique.xlsx) | Classeur Excel de suivi : tableau de bord, onglets par élève, rapports imprimables. **Aucune macro.** |

Outil élève complémentaire (brouillon, scénario 1 uniquement) :

| Fichier | Rôle |
|---|---|
| [`wms-pedagogique-scenario1.html`](wms-pedagogique-scenario1.html) | **Application élève WMS pédagogique — Scénario 1 « Val de Loire E-Logistique : réception complète & inventaire »** (fichier autonome, à ouvrir dans un navigateur). Parcours en 5 temps avec e-mail du professeur obligatoire, missions filtrées par rôle (M1 à M6, dont Bloc 4 CACES R489), aléas à embranchements, quiz ciblés, fiches ressources (dont la catégorie « Synthèses de manuel » avec les infographies des étapes de la réception et de l'organisation de la réception (plannings), jointes à l'export élève), dossier documentaire E2 (Doc 1 à 8), export .doc et envoi des résultats. Positionnement selon le barème 0-3 (Novice / Fonctionnel / Maîtrise / Expertise) repris dans l'outil de suivi ci-dessus. **Ne pas supprimer les deux fichiers principaux** : cette application ne remplace pas la saisie des compétences dans `suivi-formation-scenarios-pfmp.html`. |

## Chaîne de travail : saisie HTML → copier-coller → Excel

1. **Compétences** : grille observable des scénarios / fiches PFMP → bouton **📋 Classeur**.
2. **Attitudes** : onglet **Attitudes** *ou* section **« 🌟 Attitudes professionnelles »** du scénario / de la PFMP
   (même enregistrement) → elles sont **incluses automatiquement** dans le bouton **📋 Classeur** de la période.
3. Dans Excel, feuille **Données**, case **A2** → **Ctrl+V**. Format collé :
   `Élève (NOM Prénom) | Période | Date | Code | Note | Commentaire`.
   **Un seul bouton par scénario / PFMP exporte les compétences, les attitudes et l'appréciation de la période.**
4. Les colonnes grisées (code, compétence, bloc) se calculent seules : **onglets élèves, rapports et
   tableau de bord se mettent à jour automatiquement**.

Points d'attention :
- les **noms des élèves** doivent être identiques dans les deux outils (NOM puis prénom, cf. feuille `Liste`) ;
- périodes exportées : **« PFMP N »**, **« Scénario N »** (position dans la liste) ou **« Bilan formation »** ;
- ne pas écraser les colonnes G à N de la feuille `Données` (formules automatiques, dont J à N masquées) ;
- un code non reconnu ou une ligne en doublon est signalé en rouge.

## Tableau de bord, filtres et aide (lecture et ergonomie)

Ces améliorations sont en **lecture seule** : **l'export vers Excel est strictement inchangé** (mêmes colonnes, même format).

- **📊 Tableau de bord** (nouvelle page d'accueil) : effectifs (élèves, scénarios, PFMP, évaluations, attitudes,
  appréciations), **progression de la classe par bloc** avec barres, **répartition des niveaux**, **points de vigilance**
  (élèves sans évaluation, élèves sans attitude, PFMP sans appréciation du tuteur, scénarios sans évaluation,
  compétences jamais travaillées) et **tableau de progression par élève** avec accès direct au suivi.
- **🔍 Recherche et filtres** : dans l'onglet **Scénarios** (recherche par titre/classe/date/code, filtre Classe,
  filtre Compétence travaillée, réinitialisation) et dans l'onglet **Élèves** (recherche nom/prénom, filtre Classe).
  La recherche est instantanée et conserve le curseur dans le champ.
- **❓ Aide / mode d'emploi intégré** : démarrage guidé en 6 étapes avec liens directs, **8 fiches pratiques**
  (élèves, scénarios, grille observable, PFMP, attitudes, export Excel, sauvegarde JSON, tableau de bord),
  **FAQ** reprenant les questions réelles (« Je ne sais pas si c'est enregistré », « Je ne retrouve plus mes données »,
  « Je vois du code au lieu de l'application », travail à plusieurs enseignants…) et **glossaire**.
  Rédigé en langage simple, avec des contenus repliables pour ne pas surcharger l'écran.

## Onglet « Suivi des compétences » (HTML)

- Affiche, pour l'élève sélectionné, **tous les blocs y compris le bloc 5 Attitudes** : les 10 critères
  y sont listés avec leurs notes et une barre de progression.
- Les attitudes sont repérées par un tag violet **« Attitude »** et leurs moyennes sont affichées **sur 4**
  (ex. `3.0/4`) ; les compétences restent sur 3.
- La **moyenne globale** est calculée **hors attitudes** pour ne pas mélanger les deux barèmes.
- L'**historique** des évaluations inclut les attitudes avec leur période (PFMP, scénario, Bilan formation).

## Enregistrement et confirmation

- **Sauvegarde automatique** : chaque note, attitude ou appréciation est enregistrée dans le navigateur
  dès sa saisie. Un indicateur **« 💾 Enregistré à HH:MM:SS »** est visible **en haut de page** et sur les
  écrans de saisie, et se met à jour à chaque enregistrement.
- **Bouton « 💾 Enregistrer les modifications »** présent sur l'écran **Attitudes** (en haut et en bas),
  dans la **grille observable** et dans la **fiche PFMP**, y compris dans les sections d'appréciations :
  il force une sauvegarde et affiche une **confirmation** (« 💾 Modifications enregistrées ✓ »).
- Pensez à **Données → ⬇ Exporter le JSON** pour une sauvegarde externe (changement d'ordinateur, nettoyage
  du navigateur).

## Appréciations (professeur / tuteur)

- **Scénarios** : dans la grille observable, une zone **« 💬 Appréciations du professeur »** permet de rédiger
  un commentaire **par élève** pour justifier son positionnement.
- **PFMP** : en bas de la fiche, une zone **« 💬 Appréciation du tuteur de l'entreprise »** (avec le nom du tuteur).
- Enregistrement automatique. À l'export, le commentaire est placé dans la **colonne Commentaire** du classeur,
  et apparaît dans le **rapport de l'élève** (colonne Commentaire) pour la période concernée.
- Une appréciation rédigée sans note associée est tout de même exportée (ligne avec code et note vides).

## Attitudes professionnelles (bloc 5)

- **10 critères** notés de **1 (Insuffisant) à 4 (Excellent)**, codes `C5.1.1` à `C5.1.10` :
  intérêt pour le travail, autonomie et initiative, qualité et rigueur, activité et priorités,
  compréhension des procédures, organisation et méthode, communication et sociabilité,
  comportement et savoir-être, ponctualité et assiduité, respect des consignes de sécurité.
- **HTML** : onglet **Attitudes** pour la saisie, **ou directement dans chaque scénario et chaque PFMP**,
  dans la section **« 🌟 Attitudes professionnelles »** placée sous les compétences et les appréciations.
  C'est le **même enregistrement** : une note saisie à un endroit apparaît partout, vous choisissez donc
  l'endroit qui vous convient. Dans un scénario / une PFMP, la **date exportée** est la date du scénario ou
  la date de fin de PFMP (ou la date du jour si elle n'est pas renseignée) ; un bouton **« 📖 Descripteurs
  des niveaux »** affiche les 4 descripteurs pour vous aider à noter.
- **Liste « Période » modifiable** : dans l'onglet Attitudes, elle se remplit **automatiquement** avec vos
  scénarios et PFMP (avec leur intitulé, regroupés par catégorie), conserve les périodes de base
  (PFMP 1-6, Scénario 1-8, Bilan formation) et les périodes déjà utilisées. La carte **« Gérer les périodes »**
  permet d'**ajouter**, de **renommer** (bouton **✏️ Modifier le nom**) et de **retirer** vos propres périodes :
  lors d'un renommage, les notes déjà saisies sont **transférées automatiquement** vers le nouveau nom
  (avec confirmation), et une période avec des notes ne peut pas être retirée. Pour renommer un scénario ou
  une PFMP, modifiez son titre ou son numéro dans l'onglet dédié : la liste se met à jour toute seule.
  Une période personnalisée est exportée vers Excel avec ce nom : ajoutez-la aussi dans la feuille
  `Liste` du classeur si vous voulez filtrer les rapports par cette période.
  Et section **« Gérer les critères du bloc 5 »** (onglet Attitudes) pour **ajouter / modifier / supprimer**
  des critères (codes attribués automatiquement) ou rétablir les valeurs par défaut.
- **Excel** : feuille `Attitudes` = grille complète avec les descripteurs de chaque niveau ;
  bloc 5 en **violet** dans les rapports et synthèses, **progression calculée sur 4**.
  Les moyennes globales sont calculées **hors attitudes** pour ne pas mélanger les deux barèmes.
- Les attitudes ne sont pas proposées dans les grilles de compétences (barème 0-3) : elles se notent
  dans l'onglet dédié **ou** dans la section « 🌟 Attitudes professionnelles » de chaque scénario / PFMP.
  L'export d'un scénario / d'une PFMP inclut automatiquement les attitudes saisies pour la même période.

## Contenu du classeur (22 feuilles)

| Feuille | Rôle |
|---|---|
| **Tableau de bord** | **1re feuille.** Indicateurs de classe (évaluations, attitudes, commentaires, couvertures moyennes, élèves sans évaluation / attitude, compétences et attitudes jamais saisies), progression moyenne de la classe par bloc avec graphique, et **vue classe enrichie** : une ligne par élève avec activité, couvertures, périodes suivies, dernière saisie, moyennes, progression par bloc, **bloc le plus acquis / à renforcer** et **vigilance**. Cliquez sur un nom pour ouvrir l'onglet de l'élève. |
| **Mode d'emploi** | Instructions détaillées (import HTML et saisie manuelle). |
| **Liste** | Paramètres : élèves, périodes (Scénario 1-8, PFMP 1-6, Bilan formation), échelle compétences 0-3 et échelle attitudes 1-4. |
| **Données** | Saisie / collage des évaluations. Colonnes A-F à remplir, G-N calculées automatiquement (J à N masquées : clés et occurrences utilisées par le tableau de bord). |
| **Referentiel** | Les 70 éléments des 6 blocs, avec barème, indicateurs et descripteurs de chaque niveau, + colonne L : nombre d'évaluations de chaque code dans la classe. |
| **Attitudes** | Grille de référence des 10 critères avec les descripteurs des 4 niveaux. |
| **16 onglets élèves** | **Bandeau d'informations clés** en haut (évaluations, couvertures, moyennes, périodes suivies, dernière période / date de saisie, bloc le plus acquis, bloc à renforcer, vigilance), synthèse par bloc + graphique, rapport détaillé filtrable par période (cellule **C4**), bloc attitudes en violet, appréciation générale. |

## Lecture des indicateurs du classeur

- **Dernière note** : les moyennes et progressions (tableau de bord et bandeaux élèves) utilisent la
  **dernière note saisie** de chaque compétence, comme les rapports élèves. En cas de réévaluation,
  **ajoutez une ligne** dans `Données` (ne remplacez pas l'ancienne) : l'historique est conservé.
- **Couvertures** : part des 60 compétences (blocs 1-4 et 6) et des 10 attitudes (bloc 5) déjà évaluées.
- **Bloc le plus acquis / à renforcer** : calculés uniquement sur les blocs déjà évalués.
- **Vigilance** : signale automatiquement « Aucune évaluation », « Attitudes non saisies » ou
  « Couverture < 30% », en rouge ou orange.
- Tout se recalcule tout seul après chaque collage en `Données!A2` : **aucune formule à recopier**.

## Impression des rapports par élève et par date

Onglet élève → choisir la période en **C4** (`Scénario 3`, `PFMP 2`, `Bilan formation`, … ou
`Toutes (dernière note)`) → `Ctrl+P`. Zone d'impression, paysage, ajustement à la page et pagination
sont pré-reglés.

## Notes techniques

- Classeur généré par script Python (`openpyxl`), sans macro VBA : compatible Excel et LibreOffice.
- Validé par recalcul automatisé (`formulas`) : compétences et attitudes, barèmes 0-3 et 1-4,
  filtrage par période (y compris Bilan formation), globales hors attitudes, détection des codes inconnus.
- Tableau de bord Excel validé par recalcul automatisé (58 contrôles) : compteurs d'activité, couvertures,
  moyennes sur **dernière note**, progression par bloc, bloc le plus acquis / à renforcer, alertes de
  vigilance et bandeau de chaque onglet élève.
- Application HTML testée avec Node.js + jsdom : saisie des attitudes, ajout / modification /
  suppression des critères du bloc 5, exports par scénario / PFMP / global, persistance après réouverture.
- Saisie des attitudes dans les scénarios et PFMP testée avec jsdom (45 contrôles) : présence des sections,
  enregistrement avec la bonne période et la bonne date, **synchronisation dans les deux sens** avec
  l'onglet Attitudes, descripteurs, effacement, et présence des attitudes dans les exports classeur.
- Liste « Période » de l'onglet Attitudes testée avec jsdom (30 contrôles) : périodes automatiques avec
  intitulés, regroupement par catégorie, ajout / retrait de périodes personnalisées, refus des doublons et
  des suppressions de périodes utilisées, export avec période personnalisée, persistance.
- Renommage des périodes testé avec jsdom (29 contrôles) : bouton Modifier, édition en ligne, annulation,
  refus des noms vides et des doublons, **transfert des notes vers le nouveau nom** avec confirmation,
  renommage sans notes appliqué directement, notes retrouvées après renommage.
- **Test d'intégration complet** : le texte produit par les boutons du HTML est collé dans le classeur
  puis recalculé — notes, niveaux et progressions conformes.
- Capacité de saisie pré-formatée : 1 000 lignes dans `Données` (extensible en recopiant les formules).
