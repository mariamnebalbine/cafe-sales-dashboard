# Cafe Sales — Nettoyage de données & Dashboard Power BI

## Le projet en une phrase

À partir d'un jeu de données volontairement corrompu (10 000 ventes d'un café), ce projet nettoie les données puis construit un dashboard Power BI permettant d'analyser le chiffre d'affaires, les produits les plus vendus et les habitudes de paiement.

## Origine des données

Le dataset utilisé, **"Cafe Sales - Dirty Data for Cleaning Training"**, provient de Kaggle. Il rassemble 10 000 transactions générées volontairement avec des défauts : valeurs manquantes, cellules marquées `ERROR` ou `UNKNOWN`, et diverses incohérences destinées à simuler un cas réel de nettoyage de données.

## Démarche suivie, étape par étape

### 1. Exploration initiale des données (Python)

Avant tout nettoyage, l'ampleur des problèmes est d'abord évaluée : nombre de valeurs manquantes, colonnes concernées, et nature de ces valeurs (véritablement vides, ou marquées `ERROR`/`UNKNOWN`).

Ce diagnostic révèle une situation contrastée selon les colonnes : certaines, comme `Location`, comptent jusqu'à 40 % de données manquantes ou invalides, tandis que les colonnes numériques et `Item` restent en dessous de 10 %.

### 2. Recalcul des valeurs manquantes quand c'est possible (Python)

Trois colonnes sont liées par une relation mathématique simple : `Total dépensé = Quantité × Prix unitaire`. Lorsque deux de ces trois valeurs sont connues, la troisième est recalculée automatiquement, plutôt que laissée vide ou supprimée.

Cette méthode permet de récupérer plus de 90 % des valeurs manquantes sur ces trois colonnes.

### 3. Imputation par la médiane pour les cas restants (Power Query)

Une fois le recalcul effectué, il reste un petit nombre de lignes (environ 40 par colonne) où aucune des trois valeurs n'est disponible, rendant tout recalcul impossible. Pour ces cas, chaque valeur manquante est remplacée par la **médiane** de sa colonne :
- Quantité : médiane de 3
- Prix unitaire : médiane de 3
- Total dépensé : médiane de 8

La médiane est préférée à la moyenne car elle reste peu sensible aux valeurs extrêmes, ce qui en fait un choix plus robuste pour ce type d'imputation.

### 4. Traitement des colonnes textuelles (Power Query)

Les colonnes `Item`, mode de paiement et lieu de vente contiennent également des valeurs `ERROR`, `UNKNOWN` ou vides. Plutôt que de supprimer ces lignes — ce qui aurait entraîné une perte de 10 à 40 % des transactions selon la colonne — ces valeurs sont regroupées sous un unique libellé : `"Non renseigné"`.

### 5. Traitement des dates invalides (Power Query)

Les lignes sans date valide (environ 4,6 % du total) sont supprimées, plutôt qu'imputées. Une date approximative aurait faussé l'analyse des tendances dans le temps, alors que la perte de volume associée reste marginale.

**À l'issue de ce nettoyage, le jeu de données final compte 9 540 transactions propres**, prêtes pour l'analyse.

### 6. Construction du dashboard (Power BI)

Le tableau de bord final présente :
- Le chiffre d'affaires total, le nombre de transactions et le panier moyen
- Les produits générant le plus de chiffre d'affaires
- La répartition des transactions par mode de paiement
- La répartition des transactions par lieu de vente
- L'évolution du chiffre d'affaires mois par mois

## Résultats de l'analyse

- Le chiffre d'affaires total s'élève à **85 100 €**, pour un panier moyen d'environ **8,92 €**.
- Une part importante des transactions ne précise ni mode de paiement (~32 %) ni lieu de vente (~40 %), ce qui suggère un possible défaut de saisie en caisse plutôt qu'un simple hasard.
- Le produit "Salad" génère à lui seul le plus de chiffre d'affaires du menu.


![Dashboard Cafe Sales](captures/vue_globale.png)
## Fichiers du projet

- `cafe_sales_exploration.ipynb` — exploration et recalcul des valeurs manquantes en Python
- `cafe_sales_partiellement_nettoye.csv` — données issues de l'étape Python
- `dashboard_cafe_sales.pbix` — dashboard Power BI final
