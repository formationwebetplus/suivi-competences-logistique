# Suivi des compétences — BAC PRO Métiers de la Logistique

Classeur Excel de suivi des compétences par élève, avec tableau de bord, saisie centralisée
et rapports imprimables par élève et par période (scénarios / PFMP).

**Fichier : [`Suivi_competences_BACPRO_Logistique.xlsx`](Suivi_competences_BACPRO_Logistique.xlsx)**
(télécharger via le bouton *Download* de GitHub, puis ouvrir dans Excel — aucune macro requise).

## Contenu du classeur (22 feuilles)

| Feuille | Rôle |
|---|---|
| **Tableau de bord** | Sélecteur d'élève : progression par bloc avec barres de progression, graphique, répartition des niveaux. Vue classe comparative avec accès direct aux onglets élèves. |
| **Mode d'emploi** | Instructions détaillées d'utilisation. |
| **Liste** | Paramètres : élèves, périodes (Scénario 1-8, PFMP 1-6), échelle de notation (0 = Novice → 3 = Expertise). Modifiables. |
| **Données** | **Saisie centralisée** : une ligne par évaluation (élève, période, date, indicateur, note, commentaire), avec listes déroulantes. La liste « Indicateur » affiche **code \| nom de la compétence \| indicateur** ; le code et le bloc se remplissent automatiquement. Doublons signalés en rouge. |
| **Referentiel** | Les 138 indicateurs des 4 blocs de compétences, avec leurs codes (ex. `C1.2.1.1`) et les libellés de la liste de saisie. |
| **Attitudes** | Libellés de la grille des attitudes professionnelles. |
| **16 onglets élèves** | Synthèse par bloc + graphique, rapport détaillé filtrable par période (cellule **C4**), attitudes professionnelles (PFMP 1 à 6 + bilan, score moyen automatique), appréciation générale. |

## Utilisation

1. **Paramétrer** la feuille `Liste` (noms, périodes).
2. **Saisir** dans `Données` : une ligne par indicateur évalué. Dans la colonne **Indicateur**,
   choisissez dans la liste déroulante qui affiche `code | compétence | indicateur` :
   le code (colonne E) et le bloc (colonne F) se remplissent seuls. En cas de réévaluation,
   ajouter une ligne : la note la plus récente est affichée.
3. **Consulter** le `Tableau de bord` ou l'onglet de l'élève.
4. **Imprimer un rapport par élève et par date** : onglet élève → choisir la période en **C4**
   (`Scénario 3`, `PFMP 1`, … ou `Toutes (dernière note)`) → `Ctrl+P`.
   La zone d'impression, le paysage, l'ajustement à la page et la pagination sont pré-reglés.

## Notes techniques

- Classeur généré par script Python (`openpyxl`), **sans macro VBA** : compatible Excel et LibreOffice.
- Formules validées par recalcul automatisé sur un jeu de saisies de démonstration
  (recherche de la dernière note, moyennes et comptages multi-critères, filtrage par période).
- Pour ajouter un élève : l'ajouter dans `Liste` puis régénérer le classeur
  (la création dynamique d'onglets nécessiterait une macro, volontairement exclue).
- Capacité de saisie pré-formatée : 1 000 lignes dans `Données` (extensible en recopiant les formules).
