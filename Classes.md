### Position
```	
{	Coordonnées d'un point dans un espace
	x : l'abscisse du point
	y : l'ordonnée du point	}
Position : 
	{Attributs}
		x : réel 
		y : réel 
```

### Vecteur	
```			
{	Représentation d'un vecteur dans un espace
	a : le cap du vecteur
	n : la norme du vecteur	}
Vecteur : 
	{Attributs}
		a : réel 
		n : réel 
```

### Rectangle	
```			
{	Un rectangle
	largeur : la largeur du rectangle
	longueur : la longueur du rectangle	}
Rectangle :
	{Attributs}
		largeur : réel
		longueur : réel
```

### Boule		
```			
{	Une boule de billard
	centre : la position du centre de la boule sur la table de billard
	vitesse : la vitesse de la boule
	rayon : le rayon de la boule	}
Boule : 
	{Attributs}
		centre : Position
		vitesse : Vecteur
		rayon : réel
```

### JeuDeBoules		
```			
{	Un ensemble de boules de billard
	jdb : un tableau qui contient des boules de type Boule	}
JeuDeBoules :
	{Attributs}
		jdb : tableau de Boule
```
	
### TableDeBillard	
```			
{	La table de jeu du billard
	table : l'espace de jeu
	jeu : les boules présentes sur la table	}
TableDeBillard : 
	{Attributs}
		table : Rectangle
		jeu : JeuDeBoules
```
		
### Canne
```			
{	La queue qui sert à jouer
	blanche : la boule sur laquelle pointe la queue
	force : l'orientation et la force de frappe de la queue	}
Canne : 
	{Attributs}
		blanche : Boule
		force : Vecteur
```
	
### Billard	
```		
{	L'espace de jeu du billard
	tableDeJeu : l'espace sur lequel se déplacent les boules
	queue : la queue qui sert à jouer au billard	}
Billard :
	{Attributs}
		tableDeJeu : TableDeBillard
		Queue : Canne
```
		
### JeuDuBillard
```	
{	Lance le jeu du billard	}
JeuDuBillard 

```