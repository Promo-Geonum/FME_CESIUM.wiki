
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

En cliquant sur le bouton **General Parameters** <img width="50" alt="img1" src="https://user-images.githubusercontent.com/76110199/103703342-addce600-4fa7-11eb-9d4b-13507fb0510a.JPG">  du fichier des données en sortie, on peut modifier, ajouter, renommer, supprimer des attributs au niveau de la table de destination.****

<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103703717-57bc7280-4fa8-11eb-820c-4abc07dc2a8d.JPG"></div>

Ici l’utilisateur peut renseigner alors le nom du fichier de sortie. Dans l’onglet « User Attributes » on peut créer les champs du fichier de sortie.

<div align=center><img width="600" alt="img1" src="https://user-images.githubusercontent.com/76110199/103703863-9d793b00-4fa8-11eb-90bb-32692168dc83.JPG"></div>


### **Utilisation de l’inspector**.

**-inspector:** Envoie des fonctionnalités à l'inspecteur de données FME pour affichage.

Dans FME Workbench, l’utilisateur peut visualiser à tout moment du processus les données, en  insérant le Transformer "inspecteur"<img width="100" alt="img1" src="https://user-images.githubusercontent.com/76110199/103704185-2bedbc80-4fa9-11eb-9539-7ae5e9a0ff4b.JPG">. Pour cela il suffit d’ajouter l’Inspecteur” au canevas en tapant les premières lettres du Transformer pour afficher la liste des transformateurs FME dans la recherche d’ajout rapide. Un fenêtre comme celle-ci apparaît : 

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103704381-7c651a00-4fa9-11eb-93d5-cb7f08167436.JPG"></div>

Cet Inspector permet de lire tous les types de données et d’afficher des renseignements. Pour visualiser les données, l'utilisateur devra cliquer sur le bouton recherche(loupe) en vert et voilà ce que ça donne :

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103704930-73287d00-4faa-11eb-8659-38de2899022d.JPG"></div>

### -changement de système de coordonnées

<div align=center><img width="700" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694378-2e491a00-4f9b-11eb-8150-4a0f1c4564b7.JPG"></div>

Pour l’instant la projection des fichiers de destination n’est pas encore défini ( not set)
Il ne reste plus qu’à préciser le nouveau système de projection pour les données en sortie . Pour cela l’utilisateur doit double-cliquer sur le « Coordinate System » des fichiers de destination et choisir le type de projection. Si l'utilisateur  ne trouve pas le système de coordonnées désiré, il peut alors cliquer sur _**More Coordinate Systems**_ pour trouver le système de coordonnées auquel il souhaite utiliser dans la liste que propose FME. 

<div align=center><img width="700" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694379-2f7a4700-4f9b-11eb-80ac-83d711e36e1f.JPG"></div>

dans notre on a plus besoin de cliquer sur More Coordinate Systems car le système de coordonnées souhaité figure dans la fenêtre principale. Il ne reste qu'à le sélectionner et cliquer sur ok pour valider. 

<div align=center><img width="700" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694380-2f7a4700-4f9b-11eb-9377-106029c72722.JPG"></div>

Ensuite, un simple clic sur <img width="70" alt="img1" src="https://user-images.githubusercontent.com/76110199/103744926-e1972a80-4ffe-11eb-9019-6098c41fb300.JPG"> lancera le changement de projection. 
Cependant il y une autre méthode pour changer le système de projection : l’utilisation du Transformer Reprojector (...)

<div align=center><img width="700" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694381-3012dd80-4f9b-11eb-9515-04f305bd5ae2.JPG"></div>


### Exemple d’application sur des données 3D: utilisation d’un cityGML en entrée

## Qu’est un cityGML?

CityGML est un modèle de données normalisé ouvertes et un format basé sur XML pour le stockage et l'échange de modèles de villes 3D virtuelles. La particularité du CityGML est qu'il s'agit d'un modèle de ville sémantique qui contient des données d'attributs et de géométrie.  Pour plus de détails sur cityGML,(source:https://www.ogc.org/standards/citygml)

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694386-30ab7400-4f9b-11eb-9181-a7a0870ce553.JPG"></div>

**cityGML** (commune Poleymieux-au-Mont-d'Or ) to **obj** et **3ds**


**Inspection des données dans FME Data Inspector**: permet d’afficher et de visualiser les données. Pour cela, il suffit d'ouvrir le fichier CityGML avec FME Data Inspector ou de le glisser-déposer directement dans l’espace de travail. 

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694389-30ab7400-4f9b-11eb-9452-8709b9354b05.JPG"></div>

visualisation des bâtiments de la commune de Poleymieux-au-Mont-d'Or avec FME Data Inspector

**Etape1**: lecture  et écriture des données
La démarche pour lire et écrire les données dans FME a été bien expliquée en  détail dans la première partie du tutoriel. 
A l’ouverture de FME Workbench, en cliquant sur le bouton <img width="70" alt="img1" src="https://user-images.githubusercontent.com/76110199/103746367-49e70b80-5001-11eb-8f7e-d2a969359439.JPG">,la fenêtre suivante
s’ouvre :

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694392-31440a80-4f9b-11eb-9dca-9a5bd58515a2.JPG"></div>

On sélectionne alors le format et les données sources (CityGML), ainsi que le format du
fichier en écriture (**OBJ**).

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694395-31dca100-4f9b-11eb-87df-68121f40921b.JPG"></div>

Ici l’utilisateur a le choix de  sélectionner le type de données qu’il souhaite utiliser dans son projet. Dans notre cas, on s'intéresse uniquement aux bâtiments (_**BuildingPart**_) de la commune. Puis  cliquer sur **ok** pour valider. Après validation, la fenêtre suivant apparaît : 

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694399-31dca100-4f9b-11eb-9d4e-b8b3aac8c4e4.JPG"></div>


Il suffit alors de lancer l’espace de travail  en cliquant sur le bouton   .
FME lit les données en les décomptant. Voilà ce que ça donne :

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694401-32753780-4f9b-11eb-9daa-8f9c1fc33b6c.JPG"></div>

ici on peut visualiser les erreurs dans le console

### Utilisation de quelques Transformer
**-Ajouter un Triangulator**     
<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694403-34d79180-4f9b-11eb-8a29-39bcc49e53f9.JPG"></div>

-Triangulator :  Découpe les géométries entrant dans le Transformer en triangles qui ressortent par le port _**Triangles**_. (Catégorie Opérateurs géométriques)

**Ajout d'un _GeometryFilter_**

<div align=center><img width="1000" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694405-34d79180-4f9b-11eb-809a-8a9f978e2216.JPG"></div>


  -GeometryFilter a été utilisé pour filtrer les différents types de géométrie et choisir le type que l’on souhaite filtrer. Les types de géométrie sélectionnés et qui sont filtrés sortent par les ports (Area,  Surface, Solid). Dans notre on a que des géométries de type **Solid **dans le jeux de données en entrée. 


Espace de travail terminé (**_CityGML to OBJ_**) : 


<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103755547-49a13d00-500e-11eb-878a-adfc02d5339d.PNG"></div>

### Ouverture des Bâtiments sous Meshlab
**MeshLab** est un logiciel libre de traitement de maillages 3D.

 <div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103755803-b583a580-500e-11eb-9a12-1a6b92100a95.PNG"></div>

## 3-Test sur des donnée 3D Tiles : 
### Nuage de points Lidar 2015 de la **Métropole de Lyon** 

                                       **CityGML to 3d**

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103755803-b583a580-500e-11eb-9a12-1a6b92100a95.PNG"></div>

### -GeometryFilter : notre Transformer montre qu’on que Area comme  type de géométries. 
 
_**Espace de travail terminé (CityGML to 3d)**_ :

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103755803-b583a580-500e-11eb-9a12-1a6b92100a95.PNG"></div>
 
### Ouverture du fichier 3d lidar sous  Meshlab

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103694407-35702800-4f9b-11eb-89bb-98167d6184bd.JPG"></div>

Affichage du Lidar 3d dans MeshLab

<div align=center><img width="1500" alt="img1" src="https://user-images.githubusercontent.com/76110199/103756808-2a0b1400-5010-11eb-86c1-cf6a7542ff25.JPG"></div>

Suivez cette vidéo(https://www.youtube.com/watch?v=t7D1WK8n1fA) pour une prise en main sous MeshLab


## Bibliographie 

### -sur FME

https://www.safe.com/
https://docs.safe.com/fme/2020.2/html/FME_Desktop_Documentation/FME_Transformers/FME-Transformer-Reference-Guide.pdf

https://docs.safe.com/fme/2020.2/html/FME_Desktop_Documentation/FME_Transformers/Transformers/triangulator.htm

### -sur Meshlab
https://www.youtube.com/watch?v=t7D1WK8n1fA

### -sur Cesium
https://www.safe.com/blog/2018/08/bring-2d-data-cesiumjs/
https://www.safe.com/integrate/cesium-3d-tiles/
http://osgl.ethz.ch/training/Tutorial_FME_Cesium_3D_Tiles.pdf
https://github.com/CesiumGS/3d-tiles/releases/tag/1.0 
 
### Transformation de données géospatiales 3D en CityGML - un cas de Prague
https://content.sciendo.com/configurable/contentpage/journals$002frgg$002f107$002f1$002
farticle-p41.xml

