# 📈 Dashboard Excel – Performance des ventes de KIN MARCHE USA

Tableau de bord **interactif** d'analyse des ventes réalisé avec **Excel** : tableaux croisés dynamiques, formules avancées et graphiques dynamiques. Le projet montre comment transformer des **données brutes de ventes** en **informations exploitables** pour la prise de décision stratégique : nettoyage des données, suivi des KPI et visualisation.

---

## 🚀 Fonctionnalités

- **Tableau de bord interactif** présentant les ventes en USD sur la période 2020 – 2021.
- **Évolution des ventes** par année et par trimestre (graphique en courbe).
- **Ventes par région** : carte des États-Unis avec dégradé de couleurs selon le total des ventes.
- **Méthode de vente** : répartition entre vente en ligne, en magasin et sortie (graphique en anneau).
- **Ventes par détaillant** : comparaison des détaillants (Amazon, Foot Locker, Kohl's, Ouest Gear, Sports Direct, Walmart).
- **Segments de filtrage** pour affiner l'analyse : années, régions et produits.
- **Base de données détaillée** : plus de 9 600 lignes de transactions (détaillant, région, état, ville, produit, prix unitaire, unités vendues, total des ventes, bénéfice d'exploitation et marge d'exploitation).

---

## 🛠️ Technologies et compétences mises en œuvre

| Outil / compétence | Rôle |
|--------------------|------|
| Microsoft Excel | Support du projet |
| Tableaux croisés dynamiques | Agrégation des ventes par détaillant, région, méthode et période |
| Segments (slicers) | Filtres interactifs du tableau de bord |
| Graphiques dynamiques | Courbe, anneau, barres et carte |
| Formules avancées | Calculs et indicateurs |
| Nettoyage de données | Préparation de la base de ventes |

---

## 📁 Structure du dépôt

```text
Dashboard-Excel/
├── DataVentesKinMarcheUSA.xlsx   # Classeur Excel (données + analyses + tableau de bord)
├── IMAGES/                       # Captures d'écran du README
└── README.md
```

---

## 🗂️ Feuilles du classeur

| Feuille | Rôle |
|---------|------|
| donneesVentes | Base de données brute des ventes |
| Dashbord | Tableau de bord interactif |
| Detaillant | Tableau croisé dynamique et graphique des ventes par détaillant |
| Methode De Vente | Analyse des ventes par méthode de vente |
| Vente par region | Analyse des ventes par région (carte) |
| Tendance… | Analyse de l'évolution des ventes dans le temps |

---

## 📊 Données utilisées

| Colonne | Description |
|---------|-------------|
| Détaillant / ID Détaillant | Nom et identifiant du détaillant |
| Date Facture | Date de la vente |
| Région / État / Ville | Localisation de la vente |
| Produit | Chaussures de rue ou de sport (hommes / femmes), vêtements (hommes / femmes) |
| Vente par unité | Prix de vente unitaire |
| Unité vendu | Quantité vendue |
| Total vente | Chiffre d'affaires de la transaction |
| Bénéfice d'exploitation | Bénéfice réalisé sur la transaction |
| Marge d'exploitation | Pourcentage de marge |

---

## 📸 Aperçu du projet

### Tableau de bord
![Tableau de bord](IMAGES/Dashboard.PNG)

### Base de données (début)
![Données - début](IMAGES/Data1.PNG)

### Base de données (fin)
![Données - fin](IMAGES/Data2.PNG)

### Analyse par détaillant
![Analyse par détaillant](IMAGES/Detaillant.PNG)

---

## ⚙️ Utilisation

1. **Téléchargez** le fichier `DataVentesKinMarcheUSA.xlsx` (bouton vert **Code** → **Download ZIP**, ou via `git clone`).
2. **Ouvrez-le avec Microsoft Excel**.
3. Allez dans la feuille **Dashbord** et utilisez les **segments** (Years, Région, Produit) pour filtrer les graphiques.
4. Consultez les feuilles d'analyse (**Detaillant**, **Methode De Vente**, **Vente par region**…) pour voir le détail des tableaux croisés dynamiques.
5. Pour actualiser les analyses après modification des données : onglet **Données** → **Actualiser tout**.

> ℹ️ La carte de la feuille *Vente par region* nécessite une version d'Excel compatible avec les graphiques cartographiques (Microsoft 365 / Excel 2019 ou plus récent).

> ⚠️ Les données ont été préparées à des fins de démonstration.

---

## 🎯 Compétences démontrées

- Nettoyage et préparation de données
- Création de tableaux croisés dynamiques
- Suivi d'indicateurs clés de performance (KPI)
- Conception d'un tableau de bord interactif
- Visualisation de données au service de la décision

---

## 🤝 Contribution

Les suggestions sont les bienvenues : ouvrez une *issue* ou proposez une *Pull Request*.

---

## 📧 Contact

**NGLITANG Ruben** – [GitHub](https://github.com/NGLITANG-Ruben)

---

⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !