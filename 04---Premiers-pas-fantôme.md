# Concepts de programmation
## Attribution
L'attribution d'une valeur se fait avec un signe **=** et opère toujours une attribution de droite à gauche.
C'est donc la valeur/variable à droite du signe égal, qui est attribué à la variable à gauche.<br>
`isOnGround = true;` : la valeur true est attribuée/sauvegardé dans isOnGround<br>
`speed = rb.velocity;` : la vélocité du rigidbody est sauvegardé dans la variable speed<br>


# Concepts de Unity
## Principes
### Gestion des variables moteur
On peut différentier les variables qu'on utilise entre les variables moteur (crée et géré par Unity) et celles que nous créons.<br>

- **crée par nous:** aucune limitation, ex `Vector2 speed`<br>
   - qu'un composant: **OK**<br>
   ```csharp
   speed.x = 0f;
   speed.y = 1f;
   ```
   - totalité: **OK**<br>
   ```csharp
   speed = rb.velocity;
   ```
- **variable moteur:** on ne peut pas que changé un élément de la variable, il faut toujours l'attribuer dans son entièreté.<br>
   - qu'un composant: **PAS POSSIBLE**<br>
   ```csharp
   rb.velocity.x = 0f;
   ```
   - totalité: **OK**<br>
   ```csharp
   rb.velocity = speed;
   ```

   - Si on veut ne changer qu'un composant, il faut sauvegarder la variable moteur dans une variable qu'on crée, modifier la valeur voulue et réattribuer la variable.<br>
   ```csharp
   speed = rb.velocity;
   speed.x = 0f;
   rb.velocity = speed;
   ```


## Classes
###  **Input** & principe de l'Input Manager
permets de récupérer les interactions de l'utilisateur

`Input.GetAxis("Horizontal")`<br>
**sortie**: float entre -1 (gauche) et 1 (droite), 0 (aucune touche enfoncée)<br>
**entée**: nom de l'axe défini dans la Input Manager



### Rigidbody
permet de controler le comportement physique d'un gameObject

`rigidBody2D.velocity`<br>
**sortie**: float<br>
**entée**: nom de l'axe défini dans la Input Manager