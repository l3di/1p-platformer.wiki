# Concepts de programmation
## Structure conditionnelle (suite)
### La condition
On a déjà précédemment vu comment utiliser des déclarations conditionnelles. Et jusqu'à présent on a plutot effectué une comparaison en utilisant un opérateur (==,!=,>,<,<=,>=).
Une  déclaration conditionnelle, n'attend pourtant qu'un booléen. On est donc pas obligé de faire une comparaison dans la condition, un simple booléen suffit. Il peut être issu d'un comparaison effectué au préalable ou de toute autre origine.
Ce qui compte c'est qu'on ait une valeur true ou false qui permet d'indiquer qu'on doit exécuter ou non ce bout de code.

On peut donc tout à fait directement utiliser une variable booléenne comme paramètre de la condition.

Il est donc pas utile de faire
```csharp
if(spriteRenderer.flipX == true)
{
}
```
On peut directement utiliser ce booléen. En effet:
Le résultat de `spriteRenderer.flipX == true` sera `true` ou `false`<br>
et spriteRenderer.flipX est déjà `true` ou `false`
```csharp
if(spriteRenderer.flipX)
{
}
```
### Gérer les 2 cas: true/false
Si nous ne souhaitons pas seulement gérer le cas ou notre condition est vrai, mais également exécuter un autre code si elle est fausse, nous pouvons utiliser la structure IF-ELSE (lit. Si-SINON).

Elle est identique à ce que nous avons déjà abordé:<br>
un if suivi de sa condition et du code conditionné,<br>
sauf que celui-ci sera encore suivi d'un mot clé `else` et du code à exécuter au cas contraire.
```csharp
if(la_condition)
{
   //insérer code à exécuter si la condition est vrai
}
else
{
   //insérer code a exécuter si la condition est fausse
}
```
exemple:
```csharp
if(spriteRenderer.flipX)
{
   pos.x = pos.x - firePosition.x;
}
else
{
   pos.x = pos.x + firePosition.x;
}
```

# Concepts de Unity
## Principes
### Prefabs
![Prefabs](https://blog.nobreakpoints.com/wp-content/uploads/2020/12/Unity-Prefabs_nobreakpoints-1024x576.jpg)

Les prefabs sont des assemblages, des préfabriqués qu'on va pouvoir composer dans Unity et sauvegarder dans nos ressources comme nouvelle ressource.
Vous pouvez donc préparer un objet dans votre scène et le glisser-dépôser dans votre onglet projet pour sauvegarder cette composition comme ressource.
Ce qui vous permet par la suite d'instancier cette assemblage quand vous le souhaitez.

Ceci pourrait être un projectile (ayant déjà son mesh, son script de déplacement et collider pour détecter une collision), tout comme un ennemi à spawner ou des powerups, des collectables,...

## Classes
### Input
`GetMouseButtonDown(int)`<br>
**entée**: L'index du bouton de la souris (0 pour gauche, 1 pour droite)<br>
**sortie**: booléen `true`/`false`<br>

### GameObject
`Instantiate(gameObject)`   
`Instantiate(gameObject, pos, rot)` (il existe différentes façon d'appeler cette méthode, avec plus ou moins de paramètres)<br>                                                                                                                          
**entée(s)**: <br>
- gameObject = L'objet à copier et spawner dans la scène (peut être un objet de la scène ou un prefab de vos ressources)<br>
- pos = position ou spawner l'objet, à défaut (voir premier moyen d'appeler Instantiate) la position sera celle du gameObject indiqué ci-dessus<br>
- rot = rotation de l'objet spawné, à défaut (voir premier moyen d'appeler Instantiate) la rotation sera celle du gameObject indiqué ci-dessus

**sortie**: la copie de l'objet, spawné dans la scène<br>

`GetComponent<CLASSE>()`<br>
**entée**: le type (=la classe) du composant recherché, indiqué avant les paramètres entre < et ><br>
**sortie**: un composant du type indiqué si présent sur l'objet, sinon `null`<br>

exemple:
```csharp
//préférez sauvegarder le composant récupéré avant de l'utiliser. Ceci vous permettra aussi de vérifier si vous en avez bien trouvé un !
SpriteRenderer spriteRenderer = GetComponent<SpriteRenderer>();
spriteRenderer.flipX = true;
```

```csharp
//un usage directe est autorisé à vos propres risques et périls, et à condition de n'avoir besoin que 1x du composant SpriteRenderer, sinon à bannir !
GetComponent<SpriteRenderer>().flipX = true; 
```