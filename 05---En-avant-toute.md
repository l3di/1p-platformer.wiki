# Concepts de programmation
## Les conditions
Afin de pouvoir éxécuter ou non un bout de code dans certain cas, on peut utiliser un condition.<br>
La condition est composé:
- du mot clé **if** (_si_ en anglais),<br>
- suivi, entre parenthèses, de la condition qui doit avoir comme réponse un booléen **true/false**.
- suivi du code impacté par la condition.
   - en règle général, ce code est entouré d'accolades (ce qui est obligatoire si vous avez plusieurs lignes de code<br>
`if(speed.x > 0)`<br>
`{`<br>
`   facingRight = true;`<br>
`}`<br>
   - si le code impacté est un ligne unique, vous pouvez éventuellement omettre les accolades. Dans ce cas la condition se porte jusqu'au premier point-virgule rencontré.<br>
`if(speed.x > 0) facingRight = true;`<br>

## Opérateurs
### NOT
Vous pouvez inverser la valeur d'un booléen en le précédent d'un point d'exclamation<br>
ex. `flipX = !FacingRight` lit. `flipX` est égale à PAS/NOT `FacingRight`<br>
Si `FacingRight` était `true`, cela résulte en un `false` qui sera sauvegardé dans `FlipX`.

### COMPARATEURS
- "égale"
Vous pouvez comparer deux valeurs, effectuer un "est égale", avec 2 signes = qui se suivent "==".<br>
`if(horizontalInput == 0)`<br>
`{`<br>
`}`

_Attention, si vous vous trompez et utiliser que un signe égale, cela ne génèrera pas d'erreur._
_En effet `horizontalInput = 0` est une attribution qui génère un retour `true`!<br>_
_Vous attribuerai donc la valeur 0 à horizontalInput et exécuterai le code lié à votre condition._

- "pas égale/différent de"
Vous pouvez comparer deux valeurs, effectuer un "n'est pas égale", en précédent un égale d'un point d'exclamation.<br>
`if(horizontalInput != 0)`<br>
`{`<br>
`}`<br>
La on exécutera le code entre parenthèses si notre `horizontalInput` **n'est pas** 0.

- "plus petit" et "plus grand"<br>
`if(horizontalInput > 0)`<br>
`{`<br>
`}`<br>
`if(horizontalInput < 0)`<br>
`{`<br>
`}`
# Concepts de Unity
## Classes
###  **SpriteRenderer**
Permet de controler l'affichage du sprite.

`spriteRenderer.flipX` permet de faire un mirroir horizontal sur le sprite (existe en vertical aussi)<br> 
ex. `spriteRenderer.flipX = true;`<br>
ex. `spriteRenderer.flipX = FacingLeft;`