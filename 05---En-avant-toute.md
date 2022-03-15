# Concepts de programmation
## La structure conditionnelle
Afin de pouvoir éxécuter ou non un bout de code dans certain cas, on peut utiliser une déclaration conditionnelle.<br>
La déclaration conditionnelle est composé:
- du mot clé **if** (_si_ en anglais),<br>
- suivi, entre parenthèses, d'un booléen ou de la condition qui doit avoir comme réponse un booléen **true/false**.
- suivi du code impacté par la condition, code qui ne sera exécuté que si la condition est `true`.
   - en règle général, ce code est entouré d'accolades (ce qui est obligatoire si vous avez plusieurs lignes de code<br>
```csharp
if(la_condition)
{
   //insérer ici le code a exécuter si la condition est vrai
}
```
exemple:
```csharp
if(speed.x > 0)
{
   facingRight = true;
}
```
   - si le code impacté est un ligne unique, vous pouvez éventuellement omettre les accolades. Dans ce cas la condition se porte jusqu'au premier point-virgule rencontré.<br>
```csharp
if(speed.x > 0)
   facingRight = true;
```

## Opérateurs
### NOT
Vous pouvez inverser la valeur d'un booléen en le précédent d'un point d'exclamation<br>
ex. `flipX = !FacingRight` lit. `flipX` est égale à PAS/NOT `FacingRight`<br>
Si `FacingRight` était `true`, cela résulte en un `false` qui sera sauvegardé dans `FlipX`.

### COMPARATEURS
- "égale"
Vous pouvez comparer deux valeurs, effectuer un "est égale", avec 2 signes = qui se suivent "==".<br>
```csharp
if(horizontalInput == 0)
{
}
```

_Attention, si vous vous trompez et utiliser que un signe égale, cela ne génèrera pas d'erreur._
_En effet `horizontalInput = 0` est une attribution qui génère un retour `true`!<br>_
_Vous attribuerai donc la valeur 0 à horizontalInput et exécuterai le code lié à votre condition._

- "pas égale/différent de"
Vous pouvez comparer deux valeurs, effectuer un "n'est pas égale", en précédent un égale d'un point d'exclamation.<br>
```csharp
if(horizontalInput != 0)
{
}
```
La on exécutera le code entre parenthèses si notre `horizontalInput` **n'est pas** 0.

- "plus petit" et "plus grand"<br>
```csharp
if(horizontalInput > 0)
{
}
```
```csharp
if(horizontalInput < 0)
{
}
```
# Concepts de Unity
## Classes
###  **SpriteRenderer**
Permet de controler l'affichage du sprite.

`spriteRenderer.flipX` permet de faire un mirroir horizontal sur le sprite (existe en vertical aussi)<br> 
ex. `spriteRenderer.flipX = true;`<br>
ex. `spriteRenderer.flipX = FacingLeft;`