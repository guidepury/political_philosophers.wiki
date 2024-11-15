##  Person
Tout être humain

### Propriétés
Nom, notes, genre, origines sociales (métiers des parents), date de mort, nationalité. Il s'agit d'une classe objet (persistent item).

## Publications
Les principaux écrits des philosophes politiques.

### Propriétés
Titre, définition, date de publication.

### Relations
Cela permet d'intégrer les écrits principaux des philosophes dans la réflexion. Les publications relient les classes personnes et doctrine philosophique.

## Philosophal doctrine
Courants philosophiques dans lesquels peuvent être classés les philosophes politiques.

### Propriétés
Nom, définition, période d'apparition (la plus précise possible). Il s'agit d'une classe objet (persistent item).

### Relations
La _philosophical doctrine_ est pensée pour être en relation les personnes et les lieux géographiques où se sont développée les doctrine. Il peut donc y avoir n personnes adeptes d'une doctrine, qui s'est au minimum développée dans un seul lieu, mais peut en comprendre plusieurs.

## Organisations
Les organisations sont les entités où, non seulement, les personnes se forment mais également par lesquelles elles sont engagées. 

### Propriétés
Nom, définition. Il s'agit d'une classe objet (persistent item).

### Relations
Cela permet de faire le lien entre les philosophes politiques, leur formation, leur engagement (et leur rôle), ainsi qu'avec les lieux géographiques.

## Education
Le cursus de formation des philosophes.

### Propriétés
Type, date de début, date de fin.

### Relations
Une formation concerne une seule personne, dans une organisation. C'est une classe temporalité (temporal entity).

## Embodiement
L'engagement d'un.e philosophe auprès d'une organisation.

### Propriétés
Date de début, date de fin.

### Relations
Un engagement concerne une seule personne, dans une organisation. Le rôle est définie par une classe distincte reliée. C'est une classe temporalité (temporal entity).

## Role
Le rôle d'un.e philosophe au cours de son engagement.

### Propriétés
Date de début, date de fin.

### Relations
La classe rôle est en relation uniquement avec la classe embodiement/engagement. Elle ne concerne donc également qu'un.e seul.e philosophe, auprès d'une seule organisation. Elle a pour but de préciser le changement de statut d'un.e philosophe au cours de son engagement auprès d'une organisation. Il s'agit d'une classe temporalité (temporal entity).

## Membership
Le fait d'être membre d'une organisation.

### Propriétés
Date de début, date de fin.

### Relations
La classe membership marque l'appartenance d'un.e philosophe à une organisation, elle ne concerne donc qu'une personne et une seule organisation. Elle est plus large que la classe embodiement, qui parle elle de l'engagement professionnel. Il s'agit d'une classe temporalité (temporal entity).


