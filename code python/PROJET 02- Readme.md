📊 Analyse des Ventes E-commerce
📌 Contexte du projet

Dans ce projet, nous jouons le rôle d'un Data Analyst junior pour une entreprise e-commerce.
L'objectif est d'analyser les performances des ventes afin d'identifier les produits et les régions les plus performants et de détecter d'éventuelles anomalies.

L'analyse est réalisée avec Python, Pandas et Plotly dans un notebook d'analyse de données.

🎯 Objectifs de l'analyse

L'analyse vise à répondre aux questions business suivantes :

Quels produits génèrent le plus de chiffre d'affaires ?
Quelles régions sont les plus performantes ?
Existe-t-il des pics saisonniers dans les ventes ?
Peut-on détecter des anomalies ou ventes exceptionnelles ?

🗂 Dataset

Le dataset contient des transactions e-commerce avec les variables suivantes :

Colonne Description
id_commande Identifiant de la commande
date Date de la commande
produit Produit vendu
categorie Catégorie du produit
region Région du client
prix_unitaire Prix du produit
quantité Nombre d'unités vendues
coût_total Coût de production
canal_vente Canal de vente
statut_commande Statut de la commande

Des colonnes supplémentaires ont été créées pour l'analyse :
CA : chiffre d'affaires
marge : profit réalisé

🧹 Préparation des données

Les étapes suivantes ont été réalisées :
Importation du dataset avec Pandas
Conversion des dates

Création des variables financières :
CA = prix_unitaire × quantité
marge = CA − coût_total
Suppression des doublons
Gestion des valeurs manquantes
Création des variables temporelles (mois, année)

📊 Analyse Exploratoire (EDA)

L'analyse exploratoire comprend :

Statistiques descriptives (mean, median, std)
Analyse des distributions
Corrélations entre variables
Identification des anomalies avec la méthode IQR

📈 Visualisations

Plusieurs graphiques ont été utilisés pour explorer les données :
Histogramme du chiffre d'affaires
Boxplot pour détecter les anomalies
Bar chart du CA par produit
Bar chart du CA par région
Line chart du CA par mois
Heatmap produit × région

Les visualisations interactives ont été réalisées avec Plotly.

🔎 Insights clés

Les résultats de l'analyse montrent que :

Certains produits génèrent une part importante du chiffre d'affaires.
Certaines régions sont nettement plus performantes que d'autres.
Des ventes exceptionnellement élevées ont été identifiées.
Une possible saisonnalité des ventes est observable.

💡 Recommandations Business

Suite à l'analyse, plusieurs recommandations peuvent être formulées :
Concentrer les efforts marketing sur les produits les plus rentables
Renforcer la présence commerciale dans les régions les plus performantes
Surveiller les anomalies pour détecter d'éventuelles erreurs de données
Analyser les périodes de forte activité pour optimiser les campagnes marketing

🛠 Technologies utilisées

Python
Pandas
NumPy
Matplotlib
Seaborn
Plotly

📁 Structure du projet
ecommerce-sales-analysis
│
├── data
│   └── ventes_ecommerce.csv
│
├── notebook
│   └── analyse_ventes.ipynb
│
├── images
│   └── visualisations.png
│
└── README.md
📌 Conclusion

Ce projet démontre une analyse complète des données e-commerce allant de la préparation des données jusqu'à la visualisation et aux recommandations business.

Il illustre l'utilisation de Python pour résoudre un problème réel d'analyse de données.

👨‍💻 Auteur
Ange N'GUESSAN
Projet réalisé dans le cadre d'un apprentissage de Data Analysis avec Python.
