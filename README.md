# Prévision de l’affluence d’un café avec Python

## Présentation du projet

Ce projet est un notebook pédagogique de science des données consacré à la prévision de l’affluence dans un café à partir de variables simples comme le jour de la semaine, la météo et la température.

L’objectif est de montrer, de manière progressive et didactique, comment transformer une question métier en problème de régression avec Python. Le notebook illustre aussi une leçon importante en science des données : le choix de la bonne granularité d’analyse peut changer complètement la pertinence d’un modèle.

Le projet utilise le dataset Kaggle `Global Coffee Sales vs Weather & Dynamic Pricing`, chargé avec `kagglehub`, afin d’analyser la relation entre les ventes de cafés, les conditions météorologiques et le comportement des clients.

## Objectif

Le projet répond à la question suivante :

> Peut-on prédire l’affluence d’un café en fonction du jour de la semaine et de la météo ?

Le notebook vise à expliquer :

- comment importer un dataset réel depuis Kaggle ;
- comment préparer des données commerciales pour une analyse prédictive ;
- comment convertir des variables catégorielles en variables numériques ;
- comment entraîner un modèle de régression linéaire ;
- comment évaluer un modèle avec la MAE et le R² ;
- pourquoi une analyse au niveau transactionnel peut être insuffisante ;
- comment l’agrégation quotidienne améliore la lecture métier des données.

## Contexte

Dans un café, l’affluence ne dépend pas uniquement du hasard. Elle peut varier selon plusieurs facteurs :

- le jour de la semaine ;
- les conditions météorologiques ;
- la température ;
- les habitudes de consommation ;
- la période de la journée ;
- les comportements collectifs des clients.

À partir de ces éléments, le projet cherche à construire un modèle simple capable d’estimer l’affluence observée. L’objectif n’est pas de produire une prévision commerciale parfaite, mais de démontrer une démarche claire de science des données, depuis le chargement des données jusqu’à l’interprétation des résultats.

## Licence

Ce projet est distribué sous licence MIT.

La licence MIT autorise l’utilisation, la modification, la distribution et la réutilisation du code, à condition de conserver l’avis de copyright et le texte de la licence.

Voir le fichier [LICENSE](LICENSE) pour plus de détails.

Cette licence s’applique au code source du projet. Les données externes utilisées restent soumises aux conditions d’utilisation de leur source d’origine, notamment Kaggle.

## Auteur

Projet développé par `aidatamodels`.

Ce projet s’inscrit dans une démarche pédagogique de science des données, d’apprentissage automatique et de vulgarisation avec Python.

Il vise à montrer comment transformer une question métier simple — prévoir l’affluence d’un café selon la météo et le jour de la semaine — en une analyse structurée avec préparation des données, modélisation, évaluation et interprétation des résultats.

## Source des données

Le projet utilise le dataset Kaggle :

```text
Global Coffee Sales vs Weather & Dynamic Pricing
