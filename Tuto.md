
# FME_CESIUM
# Modifier des fichiers 3D avec FME pour une utilisation dans Cesium
## Introduction
Ce tutoriel explique comment modifier des fichiers 3D avec **FME** pour une utilisation dans **Cesium**.  Lors de la création d'un espace de travail dans **FME**, l'utilisateur doit ajouter des données source (d'entrée). Dans la première partie de ce tutoriel, fait une découverte de l’outil **FME**  **Workbench**. Vous apprenez à lire et à écrire des données dans **FME**. Vous apprendrez également ce qu'est un lecteur et comment en configurer un. A l’issue de ce tutoriel, vous serez capables de travailler avec les données en **3D** dans **FME**.
Ce tutoriel est organisé en trois parties : 
* **Première Partie** : Prise en  main du logiciel FME Workbench 2020.2 à travers un exemple très simple sur des données vectorielles.
* **Deuxième Partie** : Utilisation des données en CityGML pour essayer de  sortir des OBJ (formats où il y a des points et des triangles) 
* **Troisième Partie**: Test sur des autres formats 3D avec les données 3D Tiles. Ces formats seront ouverts sous MeshLab.

### Les données mobilisées
Toutes les données géospatiales 3D sources ont été téléchargées à partir du site du data grand lyon du métropole de Lyon
### Données vectorielles:
* Equipements sportifs de la Métropole Grand Lyon
### Données 3D 
* CityGML
* Maquette 3D texturée de la commune de Poleymieux-au-Mont-d'Or - Métropole de Lyon 
### 3D Tiles
* Nuage de points LIDAR 2015 de la Métropole de Lyon
## 1. Découverte de FME
<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103686796-a3aeed80-4f8f-11eb-9ed6-5d491478c1ae.JPG"></div>
FME (Feature Manipulation Engine)  est un ETL spatial : un outil d’Extraction, Transformation et Chargement des données géographiques vectorielles et images.

FME Desktop consiste en plusieurs outils et applications. Les deux applications-clés sont FME Workbench et FME Data Inspector.
Dans ce travail nous avons utilisé la version étudiante de FME Workbench 2020.2 que vous pouvez télécharger sur le lien suivant (https://www.veremes.com/telecharger-fme) sous demande d’une licence d’évaluation.
<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694067-94816d00-4f9a-11eb-935f-ddd2892e0c06.JPG"></div>
Espace de travail vide FME Workbench 2020.2 avec la fenêtre Translation Log (console).

## 2. Prise en main sur un exemple simple 
Nous avons pris comme exemple la visualisation des équipements sportifs du Grand Lyon.

**_Comment démarrer dans FME WORKBENCH ?_**

**Les données en entrée (Reader)**.

A l’ouverture de FME WORKBENCH, il faut sélectionner le fichier de données. Pour cela, il faut cliquer sur le bouton « Reader» ou sur Ctrl+Alt+R. On sélectionne alors le format souhaité (parmi 300 formats disponibles actuellement) ainsi que le chemin d’accès. FME reconnaît le système de coordonnées du fichier (s’il en possède un).
<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103698531-c3e7a800-4fa1-11eb-943d-cbea0b5dc5d1.JPG"></div>

Présentation de la boîte de dialogue Ajouter un lecteur

### Remarque: Cette interface ne permet pas de modifier le système de projection.
Nous verrons par la suite les manipulations nécessaires pour cela.

On clique sur **OK** pour valider.
<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103699180-d7dfd980-4fa2-11eb-8225-9a3c0ad38b1e.JPG"></div>

**voilà ce que ça donne**

<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103699579-72d8b380-4fa3-11eb-82fa-c8db07c0b066.JPG"></div>

Un simple clic sur l’un de ces deux boutons <img width="50" alt="img1" src="https://user-images.githubusercontent.com/76110199/103700597-ffd03c80-4fa4-11eb-83cc-349609d24573.JPG"> permet à FME de compter le nombre d’objets contenus dans le jeux de données en entrée.

<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103700212-715bbb00-4fa4-11eb-9dbb-9bd615aadbef.JPG"></div>

FME analyse alors les données et affiche leurs caractéristiques (source, projection,
champs) dans l’onglet Workspace présent dans la partie gauche de l’interface.

### **L’écriture des données (Writer)**

Pour choisir le fichier de sortie, après traitement des données d’entrée,
l’utilisateur devra cliquer sur le bouton « Writer » ou sur Ctrl+Alt+W. Il sélectionne le
format (qui peut être différent du format d’entrée), ainsi que le répertoire de sortie.

<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103701675-b97bdd00-4fa6-11eb-8733-5329417bd4a4.JPG"></div>

après avoir validé, la fenêtre suivante apparaît : 
<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103702424-f3e57a00-4fa6-11eb-9e2c-5dd36ded6d71.JPG"></div>

### **Modifier des attributs des données en sortie**

En cliquant sur le bouton **General Parameters** <img width="50" alt="img1" src="https://user-images.githubusercontent.com/76110199/103703342-addce600-4fa7-11eb-9d4b-13507fb0510a.JPG">  du fichier des données en sortie, on peut modifier, ajouter, renommer, supprimer des attributs au niveau de la table de destination.