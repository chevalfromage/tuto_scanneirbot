# Tuto : Comment nettoyer et préparer à l’impression un fichier .stl

Dans ce tutoriel, nous voyons les étapes pour rendre imprimable un fichier .stl capturé avec une Kinect V1 via [ReconstructMe](https://www.reconstructme.net/).
Ce tutoriel s’applique aux logiciels [Blender](https://www.blender.org/) pour le nettoyage et [BambuStudio](https://bambulab.com/en/download/studio) pour le slicing.  
Il ne constitue pas un tutoriel d’utilisation de Blender.  
Il n’explique pas non plus comment réparer les fichiers non manifold, car nous utilisons le réparateur intégré du slicer pour rendre les objets manifold.

---

## Nettoyer le fichier avec Blender

Blender est un logiciel 3D permettant de nettoyer les fichiers .stl dans notre cas d’usage.  
Ce logiciel est très vaste et possède une quantité immense de possibilités pouvant être appliquées au contexte du scan d’humains (modifier la position, les proportions, ajouter un accessoire à la figurine…).

---

### Importer le fichier .stl dans Blender

J’ouvre Blender, je supprime le cube généralement présent à l’ouverture d’un nouveau fichier, puis je glisse-dépose (drag and drop) le fichier dans la fenêtre graphique.  
Une fenêtre s’ouvre et permet le choix de l’échelle. Je choisis **0.05** pour obtenir des figurines en **1/200ᵉ**.  
C’est une échelle qui permet une bonne qualité d’impression et une bonne solidité des figurines.

![Logo](images_tuto/tuto1.png)

---

### Déplacer l’origine de l’objet

Pour une plus grande précision au moment du nettoyage de la base, je déplace l’origine de l’objet au niveau des pieds.  
Lors de l’importation, celle-ci se trouve dans mon cas au niveau du cœur.

![Logo](images_tuto/tuto2.png)

---

### Redresser la figurine

Je déplace donc mon objet pour placer l’origine du repère de l’environnement (axes vert, bleu et rouge) à l’endroit où je souhaite placer le repère de mon objet.

![Logo](images_tuto/tuto3.png)

Une fois l’objet placé, je fais un clic droit sur l’objet puis je sélectionne **Set Origin → To 3D Cursor**.

![Logo](images_tuto/tuto4.png)

J’utilise ensuite ce nouveau repère pour redresser la figurine.  
Il faut aligner le plateau de scan avec le plan XY (lignes verte et rouge).  
Cette opération doit être précise, car elle détermine la capacité de la figurine à tenir sur ses deux pieds une fois imprimée.  
Toute personne scannée, quelle que soit sa position, est capable de tenir sur ses pieds une fois imprimée si cette étape est réalisée correctement.

![Logo](images_tuto/tuto5.png)

---

### Nettoyer la pièce

#### Supprimer le plateau

Je passe en mode Édition et je bascule la vue en **Wireframe**.

![Logo](images_tuto/tuto6.png)

Je sélectionne le plateau de scan en suivant le plan XY.

![Logo](images_tuto/tuto7.png)

Je supprime le plateau de scan (**Suppr → Vertices**).

![Logo](images_tuto/tuto8.png)

---

#### Supprimer les déchets non attachés à la pièce

Je sélectionne une des arêtes de la pièce, puis **Select Linked** afin de sélectionner toute la pièce.

![Logo](images_tuto/tuto9.png)

J’inverse la sélection (**Select Invert**).

![Logo](images_tuto/tuto10.png)

Je supprime les déchets (**Suppr → Vertices**).

![Logo](images_tuto/tuto11.png)

La pièce est désormais nettoyée. Il faut maintenant l’exporter en .stl pour l’impression.

![Logo](images_tuto/tuto12.png)

---

## Préparer le fichier pour l’impression

Je glisse-dépose le fichier nettoyé dans BambuStudio, puis j’utilise l’option **Réparation** pour remplir la pièce.

![Logo](images_tuto/tuto13.png)

À cette étape, la pièce est un objet solide, mais la semelle des chaussures a été rebouchée par l’outil du slicer, ce qui crée plusieurs faces.  
Pour aplatir la semelle, j’utilise l’outil de coupe.  
Je réalise une coupe au plus proche du sol tout en conservant les empreintes des chaussures sur une seule face.

![Logo](images_tuto/tuto14.png)

Pour finir, j’active les **supports en Arborescence**.

![Logo](images_tuto/tuto15.png)

L’impression d’une figurine au 1/200ᵉ ne devrait pas prendre plus d’1h30 sur une BambuLab P1P et coûter moins de 0,50 €.  
Vous pouvez maintenant exporter le fichier tranché ou imprimer directement sur votre imprimante.

![Logo](images_tuto/tuto16.png)
