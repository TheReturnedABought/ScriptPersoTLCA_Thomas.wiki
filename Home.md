# Documentation

## 1. Fonctionnalités du programme

Le système de gestion automatisée des stocks comprend les fonctionnalités SMART suivantes :

### Consolidation des fichiers :

Combine plusieurs fichiers CSV d'un répertoire spécifié en un seul fichier consolidé.

Il traite les fichiers vides ou corrompus avec élégance.

### Recherche d'inventaire :

Permet aux utilisateurs de rechercher des informations spécifiques sur un produit dans un fichier d'inventaire en fonction d'une colonne et d'une requête.

Les résultats de la recherche sont détaillés et insensibles à la casse.

### Génération de rapports :

Crée un résumé statistique (par exemple, moyenne, nombre, valeurs uniques) des données d'inventaire et l'enregistre sous la forme d'un rapport CSV.

### Interface de ligne de commande (CLI) :

Les utilisateurs peuvent exécuter toutes les fonctionnalités directement via des commandes en ligne, ce qui garantit simplicité et rapidité.

## 2. Rapport sur l'utilisation des outils d'IA

### Outils utilisés :

ChatGPT : A aidé à générer la structure de base du programme, y compris les fonctions pour la manipulation CSV, la gestion des erreurs et la configuration CLI.

### Comment ChatGPT a aidé :

Génération d'un code Python réutilisable pour les fonctionnalités de base (par exemple, consolidate_csv, search_inventory).

Fourni des conseils sur les meilleures pratiques pour la gestion des erreurs et la modularité.

Il a proposé des exemples de mise en place de tests unitaires à l'aide du cadre Unittest de Python.

### Observations :

Points forts :

Les suggestions de ChatGPT étaient bien organisées et faciles à adapter.

Le code était modulaire et suivait de près les conventions Python.

Faiblesses :

Certains codes ont nécessité des modifications pour gérer les cas limites (par exemple, les fichiers vides, les colonnes invalides).

Des efforts supplémentaires ont été nécessaires pour intégrer les extraits générés dans un programme CLI cohérent.
