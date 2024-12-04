Précision : Dans ce commentaire, je n'explique les relations qu'une seule fois, lorsqu'elle "pointe" vers une autre classe.

##  Person
Tout être humain

### Propriétés
Nom, notes, genre, origines sociales (métiers des parents), date de mort, nationalité. Il s'agit d'une classe objet (persistent item).

### Relations
La classe person se trouve au centre du modèle conceptuel, car nous menons une réflexion prosopographique. Tout y est donc relié. Elle est en relation directe avec les classes philosophical doctrine, publication, education, membership, embodiement, event, persons relationship et birth. Elle "pointe" uniquement vers la classe philosophical doctrine ("is adept"), avec une cardinalité 1..n, une personne ayant minimum une doctrine philosophique pour être intégrée dans la réflexion, et pouvant en avoir n nombre. A l'inverse, une doctrine philosophique a minimum un.e adepte, et peut en avoir n nombre.

## Publications
Les principaux écrits des philosophes politiques.

### Propriétés
Titre, définition, date de publication. Il s'agit d'une classe objet (persistent item).

### Relations
Cela permet d'intégrer les écrits principaux des philosophes dans la réflexion. La classe publication "pointe" vers les classes person et philosophical doctrine. 
Pour la première, elle "pointe" avec une cardinalité 1 ("has been published by"), car dans un but de simplication, je considère qu'une publication a un.e auteurice principal.e, malgré le fait que la réflexion pourrait être complexifiée en s'interrogeant sur les différentes personnes ayant contribué à la publication (autres auteurices qui font par exemple le préface, imprimeur, éditeur etc.). A l'inverse, la cardinalité est 0..n, une personne ayant pu ne rien publier, tout comme publier n nombre de publications.
Pour la seconde, elle "pointe" avec une cardinalité de 1..n ("refers to"), car une publication est minimum reliée à une doctrine philosophique pour être intégrée dans le réflexion, et peut se référer à n nombre de doctrines philosophiques. A l'inverse, la cardinalité est de 0..n, une doctrine philosophique pouvant ne pas avoir de publications s'y référant, ou n nombre.

## Philosophal doctrine
Doctrines philosophiques dans lesquels peuvent être classés les philosophes politiques.

### Propriétés
Nom, définition, période d'apparition (la plus précise possible). Il s'agit d'une classe objet (persistent item).

### Relations
La classe philosophical doctrine est en relation avec les classes person, publication et geographical place. Elle "pointe" vers la classe geographical place avec une cardinalité 1..n ("has been developped in"). Une doctrine philosophique s'est au minimum développée dans un lieu géographique, et peut s'être développée dans n nombre. A l'inverse, un lieu géographique intégré dans la réflexion peut n'avoir aucune doctrine philosophique s'y étant développée, tout comme n nombre. La cardinalité est donc de 0..n.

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

## Event
Les évènements.

### Propriétés
Name, date de début, date de fin.

### Relations
Il met en relation au moins une personne et au moins un lieu géographique. Il est précisé par la classe events type. C'est une classe temporalité (temporal entity).

## Events type
Le type d'événement.

### Propriétés
Nom, définition

### Relations
Cette classe n'est en relation qu'avec la classe event, dont elle précise le type. C'est donc un seul événement qui est concerné, lui même d'un seul type. C'est une classe temporalité (temporal entity).

## Person's relationship
La relation personnelle d'une personne.

### Propriétés
Date de début, date de fin.

### Relations
Cette classe met en relation une personne avec une autre. C'est une relation qui concerne une personne. Elle est précisée par la classe person's relationship type. C'est une classe temporalité (temporal entity).

## Person's relationship type
Le type de relation personnel.

### Propriétés
Nom, définition.

### Relations
Cette classe précise le type de relation personnel. Elle peut concerner n relations personnelles, mais une relation personnel a un seul type. C'est une classe temporalité (temporal entity).

## Birth
La naissance d'une personne.

### Propriétés
Date.

### Relations
Elle met en en relation les philosophes et le lieu géographique de naissance. Elle permet aussi de préciser qui sont les parents, qui appartiennent également à la classe person. Une person a une seule naissance, une date de naissance peut concerner n personnes. C'est une classe temporalité (temporal entity).

## Geographical place
Un lieu géographique.

### Propriétés
Nom, longitude, latitude.

### Relations
Est en relation avec les classes person, organisation, philosophical doctrine et event. Elle est précisée par la classe geographical place's type. C'est une classe objet (persistent item).

## Geographical place's type
Le type de lieu géographique.

### Propriétés
Nom, définition.

### Relations
Elle précise la classe geographical place. Elle est relation uniquement avec cette dernière.


