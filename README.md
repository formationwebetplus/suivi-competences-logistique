# Suivi des compétences — BAC PRO Métiers de la Logistique

## Démarrage rapide

1. Téléchargez les **deux** fichiers de ce dépôt (bouton *Code → Download ZIP*, ou cliquez sur chaque
   fichier puis sur l'icône ⬇ *Download raw file*).
2. **Supprimez les anciennes copies** de ces fichiers sur votre ordinateur pour ne pas rouvrir une ancienne version.
3. Ouvrez le fichier HTML dans votre navigateur pour saisir scénarios / PFMP et notes.
4. Dans le HTML : **Données → 📋 Copier pour le classeur de suivi**, puis dans Excel :
   feuille **Données**, case **A2**, **Ctrl+V**.

**Comment vérifier que vous avez le bon classeur ?** Ouvrez la feuille `Données` : la ligne 1 doit être
`Élève | Période | Date | Compétence (code OU libellé…) | Note (0-3) | Commentaire | Code (auto) | Compétence (auto) | Bloc (auto)`.
Si vous voyez à la place `Indicateur (choisir dans la liste…)` puis `Code (automatique)` en colonnes E et F,
c'est **l'ancien classeur** : retéléchargez celui-ci. La feuille `Referentiel` doit contenir **61 compétences** (6 blocs).

Deux outils complémentaires qui partagent **le même référentiel de compétences** (61 compétences,
6 blocs) :

| Fichier | Rôle |
|---|---|
| [`suivi-formation-scenarios-pfmp.html`](suivi-formation-scenarios-pfmp.html) | Application de saisie (à ouvrir dans un navigateur) : élèves, scénarios de classe, PFMP, évaluations des compétences. Données sauvegardées dans le navigateur. |
| [`Suivi_competences_BACPRO_Logistique.xlsx`](Suivi_competences_BACPRO_Logistique.xlsx) | Classeur Excel de suivi : tableau de bord, onglets par élève, rapports imprimables. **Aucune macro.** |

## Chaîne de travail : saisie HTML → copier-coller → Excel

1. **Saisir** dans l'application HTML (onglet *Données* : export JSON régulier pour sauvegarde).
2. Dans l'onglet **Données** de l'application, cliquer sur **« 📋 Copier pour le classeur de suivi »**.
   Les évaluations sont copiées au format `Élève (NOM Prénom) | Période | Date | Code | Note | Commentaire`.
3. Dans le classeur Excel, feuille **Données**, cliquer en case **A2** puis **Ctrl+V**.
4. Les colonnes calculées (code, compétence, bloc) se remplissent seules : **onglets élèves,
   rapports et tableau de bord se mettent à jour automatiquement**.

Points d'attention :
- les **noms des élèves** doivent être identiques dans les deux outils (NOM puis prénom, cf. feuille `Liste`) ;
- la période exportée est **« PFMP N »** (numéro de la PFMP) ou **« Scénario N »** (position du scénario
  dans la liste de l'application) — ajuster la colonne B si nécessaire (liste déroulante) ;
- ne pas écrasez les colonnes G à K de la feuille `Données` (formules automatiques) ;
- un code non reconnu ou une ligne en doublon est signalé en rouge.

## Contenu du classeur (22 feuilles)

| Feuille | Rôle |
|---|---|
| **Tableau de bord** | Sélecteur d'élève : progression par bloc (6 blocs) avec barres de progression, graphique, répartition des niveaux. Vue classe comparative avec accès direct aux onglets élèves. |
| **Mode d'emploi** | Instructions détaillées (import HTML et saisie manuelle). |
| **Liste** | Paramètres : élèves, périodes (Scénario 1-8, PFMP 1-6), échelle 0 = Novice → 3 = Expertise. |
| **Données** | Saisie / collage des évaluations. Colonnes A-F à remplir, G-K calculées automatiquement. |
| **Referentiel** | Les 61 compétences des 6 blocs (alignées sur l'application HTML), avec indicateurs et descripteurs Novice → Expertise. |
| **Attitudes** | Libellés de la grille des attitudes professionnelles. |
| **16 onglets élèves** | Synthèse par bloc + graphique, rapport détaillé filtrable par période (cellule **C4**), attitudes professionnelles (PFMP 1 à 6 + bilan, score moyen), appréciation générale. |

## Impression des rapports par élève et par date

Onglet élève → choisir la période en **C4** (`Scénario 3`, `PFMP 2`, … ou `Toutes (dernière note)`) →
`Ctrl+P`. Zone d'impression, paysage, ajustement à la page et pagination sont pré-reglés.

## Notes techniques

- Classeur généré par script Python (`openpyxl`), sans macro VBA : compatible Excel et LibreOffice.
- Validé par recalcul automatisé (`formulas`) : saisie par code ou par libellé, tolérance à la casse
  des noms, filtrage par période, détection des codes inconnus, et **test d'intégration complet**
  du copier-coller produit par l'application HTML.
- Fonction d'export HTML testée avec Node.js (format TSV conforme).
- Capacité de saisie pré-formatée : 1 000 lignes dans `Données` (extensible en recopiant les formules).
