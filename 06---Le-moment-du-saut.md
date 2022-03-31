# Concepts de programmation
## Un Mask
Un mask, ou **bitMask**, est une structure binaire ou chaque bit correspond à quelque chose (un layer, une option, ...).<br>
ex. 0000 0000<br>
En indiquant un 1 pour se bit, on l'active (le layer, l'option, ...), et avec un 0 on le désactive.

Dans le cas d'un `layerMask`, qui est un **bitMask** pour les layers. Chaque layer correspond à un bit.<br>
Il nous faut donc indiquer des 1 pour les layers qui nous intéressent et un 0 pour les autres. <br>
ex. 0001 pour ne prendre en compte que le premier layer<br>
ex. 0011 pour prendre en compte les layers 1 et 2<br>
ex. 0101 pour prendre en compte les layers 1 et 3<br>

Ceci peut être défini par des opérations binaire, mais pour l'instant créez plutôt un variable de type LayerMask que vous venez paramétrer dans l'éditeur.

## Refactorisation
Pour rendre plus lisible notre code, on va essayer de regrouper des lignes ayant un même objectif, dans une méthode qu'on pourra nommer pour refléter l'objet global des toutes ces lignes. (ça nous évite d'écrire des commentaires).

Cela peut se penser à l'avance (et donc directement créer les méthodes dont vous allez avoir besoin) ou au fur et à mesure de votre développement pour rendre plus lisible votre code ou si vous avez besoin d'un même bout de code autre part.

Dans la vidéo on va par exemple prendre toutes nos lignes présent dans notre Update, lié à la vérification si on touche le sol.
On mets tout cela dans une méthode qu'on appelles `CheckIfGrounded()`.
Ayant besoin d'une réponse true/false cette méthode va devoir inclure un `return true;` ou `return false;`

Cela nous permet d'une part de rendre **plus lisible** notre Update<br>
ET nous permet de **réutiliser ce bout de code autrepart** si nécessaire.


# Concepts de Unity
## Principes
### Layers
Il existe 2 types de layers:
- les **sorting layers** spécifique aux Sprite, qui permette de gérer l'ordre d'affichage de ceux-ci
- les **layers** utilisé pour filtrer nos objets par groupe (pour la caméra, l'éclairage et la physique)
ceux-ci permettant par exemple:
   - de ne pas afficher des objets qui font partie d'un layer (pensez "Luigi's ghost mansion" ou ceux qui jouent sur la télé ne voient pas le fantôme).
   - de vérifier si on rentre en collision avec un group d'objets précis


## Classes
###  **Input**
permets de récupérer les interactions de l'utilisateur

`Input.GetKeyDown(KeyCode)`<br>
**sortie**: booléen `true`/`false`<br>
**entée**: Le `KeyCode` de la touche recherchée (ex. `KeyCode.Space`)



### Rigidbody
permet de contrôler le comportement physique d'un gameObject

`rigidBody2D.IsTouchingLayers(layerMask)`<br>
**entée**: le mask indiquant quels layers doivent être pris en compte<br>
**sortie**: booléen true/false<br>

`rigidBody2D.GetContacts(ContactPoint2D[] contacts)`<br>
**entée**: le tableau avec un taille prédéfinie à remplir par la méthode.<br>
**sortie**: `int` correspondant au nombre de points de contact<br>
/!\ Attention, une particularité: le détail des points de contacts est présente dans le tableau transmis dans les paramètres, après appel à cette méthode.<br>
La méthode prend le tableau transmis et le remplis avec les informations disponibles. 
- Il ne remplis pas nécessairement tout le tableau si il détecte moins d'objets qu'il y a d'emplacements dans le tableau. Il ne faut donc que regarder les emplacement avec un index inférieur à la valeur de sortie de `GetContacts()`. Si 3 contacts, il faut vérifier les emplacement 0, 1 et 2.
- Il n'indique pas nécessairement tous les objets détectés, si le nombre d'objets détectés est supérieur au nombre d'emplacements prévus dans le tableau.

`ContactFilter` : Permet de filtrer les points de contact en fonction d'un layerMask ou de l'angle des normales des faces de collision<br>
- `useLayerMask` = booléen;<br>
- `SetLayerMask(layerMask)`<br>
- `useNormalAngle` = booléen;<br>
- `SetNormalAngle(minAngle,maxAngle)`<br>
