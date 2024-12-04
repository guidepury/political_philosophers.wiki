Précision : Dans ce commentaire, je n'explique les relations qu'une seule fois, lorsqu'elle "pointe" vers une autre classe.

##  Person
Tout être humain.

### Propriétés
Nom, notes, genre, date de mort, nationalité. Il s'agit d'une classe objet (persistent item).

### Relations
La classe person se trouve au centre du modèle conceptuel, car nous menons une réflexion prosopographique. Tout y est donc relié. Elle est en relation directe avec les classes philosophical doctrine, publication, education, membership, embodiement, event, persons relationship et birth. Elle "pointe" uniquement vers la classe philosophical doctrine ("is adept"), avec une cardinalité 1..n, une personne ayant minimum une doctrine philosophique pour être intégrée dans la réflexion, et pouvant en avoir n nombre. A l'inverse, une doctrine philosophique a minimum un.e adepte, et peut en avoir n nombre.

## Publication
Les principaux écrits des philosophes politiques.

### Propriétés
Titre, définition, date de publication. Il s'agit d'une classe objet (persistent item).

### Relations
Cela permet d'intégrer les écrits principaux des philosophes dans la réflexion. La classe publication "pointe" vers les classes person et philosophical doctrine. 
Pour la première, elle "pointe" avec une cardinalité 1 ("has been published by"), car dans un but de simplication, je considère qu'une publication a un.e auteurice principal.e, malgré le fait que la réflexion pourrait être complexifiée en s'interrogeant sur les différentes personnes ayant contribué à la publication (autres auteurices qui font par exemple le préface, imprimeur, éditeur etc.). A l'inverse, la cardinalité est 0..n, une personne ayant pu ne rien publier, tout comme publier n nombre de publications.
Pour la seconde, elle "pointe" avec une cardinalité de 1..n ("refers to"), car une publication est minimum reliée à une doctrine philosophique pour être intégrée dans le réflexion, et peut se référer à n nombre de doctrines philosophiques. A l'inverse, la cardinalité est de 0..n, une doctrine philosophique pouvant ne pas avoir de publications s'y référant, ou n nombre.

## Philosophal doctrine
Doctrines philosophiques auxquelles peuvent être rattaché.e.s les philosophes politiques.

### Propriétés
Nom, définition, période d'apparition (la plus précise possible). Il s'agit d'une classe objet (persistent item).

### Relations
La classe philosophical doctrine est en relation avec les classes person, publication et geographical place. Elle "pointe" vers la classe geographical place avec une cardinalité 1..n ("has been developped in"). Une doctrine philosophique s'est au minimum développée dans un lieu géographique, et peut s'être développée dans n nombre. A l'inverse, un lieu géographique intégré dans la réflexion peut n'avoir aucune doctrine philosophique s'y étant développée, tout comme n nombre. La cardinalité est donc de 0..n.

## Organisation
Les organisations sont les entités où, non seulement, les personnes se forment mais également par lesquelles elles sont engagées. 

### Propriétés
Nom, définition. Il s'agit d'une classe objet (persistent item).

### Relations
La classe organisation est en relation avec les classes embodiement, membership, education et geographical place. Elle "pointe" vers la classe geographical place avec une cardinalité 1 ("is located in"). Même s'il est envisageable qu'une organisation ait plusieurs lieux d'implantation, je vais retenir uniquement le principal. A l'inverse, un lieu géographique intégré dans la réflexion peut n'avoir aucune organisation, tout comme n nombre (0..n).

## Education
Le cursus de formation des philosophes.

### Propriétés
Type, date de début, date de fin. Il s'agit d'une classe temporalité (temporal entity).

### Relations
La classe education est reliée aux classes person et organisation. Elle "pointe" vers les deux. Pour la première, la cardinalité est 1 ("is followed by"), une formation concernant une seule personne à la fois. A l'inverse, la cardinalité est 0..n, une personne ayant pu suivre 0 formation, ou n nombre. La classe education pointe également vers la classe organisation avec une cardinalité 1 ("took place in"), car elle a pris place dans une organisation uniquement. A l'inverse, la cardinalité est 0..n, car une organisation peut n'avoir vu aucune formation listée dans réflexion prendre place en son sein, tout comme n nombre.

## Embodiement
L'engagement d'un.e philosophe auprès d'une organisation.

### Propriétés
Date de début, date de fin. Il s'agit d'une classe temporalité (temporal entity).

### Relations
La classe embodiement est en relation avec les classes person, organisation et role. Un engagement concerne une seule personne, dans une organisation. Ainsi, comme pour la classe education, les deux relations avec les classes person et organisation ont des cardinalité 1/0..n. De plus, il y a une relation avec la classe role, défini par une classe distincte. La classe embodiement "pointe" vers cette dernière avec une cardinalité 1 ("has the role"), un engagement ayant un seul rôle relié. A l'inverse, un rôle peut avoir au minimum un engagement (sinon il ne se trouverait pas dans la classe), tout comme n engagement reliés. La cardinalité est donc 1..n.

## Role
Le rôle d'un.e philosophe au cours de son engagement.

### Propriétés
Date de début, date de fin. C'est une classe temporalité (temporal entity).

### Relations
La classe rôle est en relation uniquement avec la classe embodiement. Elle ne concerne qu'un seul engagement. Elle a pour but de préciser le changement de statut d'un.e philosophe au cours de son engagement auprès d'une organisation.

## Membership
Le fait d'être membre d'une organisation.

### Propriétés
Date de début, date de fin. C'est une classe temporalité (temporal entity).

### Relations
La classe membership marque l'appartenance d'un.e philosophe à une organisation, elle ne concerne donc qu'une personne et une seule organisation. Elle est en relation avec les classes person et organisation. Elle est donc les cardinalités 1/0..n "pointant" vers ces dernières, comme les classes education et embodiement.

## Event
Les évènements d'une importance que l'on pourrait qualifier de "macro-conjoncturelle". Ce ne sont pas les évènements privés vécus par les personnes. Le but est d'intégrer dans la réflexion l'influence de certains évènements vécus par les personnes sur leur pensée.

### Propriétés
Nom, date de début, date de fin. C'est une classe objet (persistent item).

### Relations
La classe event est en relation avec les classes person, geographical place et event's type. Elle "pointe" vers les trois. En ce qui concerne la relation avec la classe person, elle a pour cardinalité 1..n ("has been lived by"). Un évènement doit au minimum être vécu par une personne pour se trouver dans la réflexion, il peut aussi être vécu par n nombre. En ce qui concerne la relation avec la classe geographical place ("took place in"), la cardinalité est de type 1..n, un évènement ayant au minimum eu lieu dans un lieu géographique, au maximum dans n lieux. A l'inverse, la cardinalité est 0..n. Un lieu géographique intégré dans la réflexion peut n'avoir connu aucun des évènements pris en considération. Il peut aussi en avoir connu n nombre. Enfin, vis-à-vis de la classe event's type, la cardinalité est de 1 ("has type"), un évènement ayant un seul type. A l'inverse, un type peut concerner minimum un évènement (sinon il n'est pas intégré à la réflexion), et au maximum n nombre (1..n).

## Event's type
Précision du type d'événement.

### Propriétés
Nom, définition. C'est une classe objet (persistent item).

### Relations
Cette classe n'est en relation qu'avec la classe event, dont elle précise le type.

## Persons' relationship
Les relations personnelles entre les personnes.

### Propriétés
Date de début, date de fin. Il s'agit d'une classe temporalité (temporal entity).

### Relations
La classe persons' relationship est en relation avec les classes person et persons' relationship type. 
La relation avec la classe person se divise en deux. Une relation personnel a en effet deux acteurices, ce qu'il faut illustrer dans le modèle conceptuel. Ainsi, une relation personnel a pour cible une certaine personne, et comme source une autre. Dans un cas comme dans l'autre, la cardinalité est de 1. Une relation personnelle a une seule personne pour cible et une seule personne comme source. A l'inverse, la cardinalité est dans les deux cas 0..n. Une personne peut être la cible d'aucune relation personnelle prise en compte dans la réflexion et n'être la source d'aucune autre. Par contre, elle peut être la source ou la cible de n relations personnelles.
La relation avec la classe persons' relationship type a une cardinalité de 1 ("has type"), une relation personnelle ayant un seul type. A l'inverse, un type de relation personnelle concerne minimum une relation (sinon il ne serait pas pris en compte) et maximum n relations. Cela donne 1..n.

## Person's relationship type
Le type de relation personnel.

### Propriétés
Nom, définition. C'est une classe objet (persistent item).

### Relations
Cette classe précise le type de relation personnelle. Elle n'est relation qu'avec cette classe.

## Birth
La naissance d'une personne.

### Propriétés
Date. C'est une classe objet (persistent item).

### Relations
La classe birth est en relation avec les classes person et geographical place. La première relation se divise en trois, afin de mettre en lumière l'origine sociale des philosophes au travers de leurs parents. Ainsi, deux "sous-relations" sont "from mother" et "from father". Elles ont pour cardinalité 1, car il y a une mère et un père. A l'inverse, la cardinalité est 0..n, car une personne listée peut n'avoir donné naissance à aucune autre, ou à n personnes. La troisième relation a une cardinalité de 1..n, car une date de naissance concerne moins une personne, mais peut en concerner n nombre. Enfin, la classe birth "pointe" sur la classe geographical place, avec une cardinalité de 1 ("took place in"). Elle a eu lieu dans un seul endroit. A l'inverse, un lieu géographique peut avoir concerné 0 naissance, ou n naissances. Cela donne 0..n.

## Geographical place
Un lieu géographique.

### Propriétés
Nom, longitude, latitude. C'est une classe objet (persistent item).

### Relations
La classe geographical place est en relation avec les classes person, organisation, philosophical doctrine, event et geographical place's type. Elle ne "pointe" que sur la classe geographical place's type, qui sert à la préciser. Ainsi, la cardinalité est de 1, car un lieu géographique a un seul type. A l'inverse, un type de lieu géographique peut concerner au minimum un lieu (sinon il ne serait pas pris en compte) ou n lieu. Cela donne 1..n.

## Geographical place's type
Le type de lieu géographique.

### Propriétés
Nom, définition. C'est une classe objet (persistent item).

### Relations
Elle précise la classe geographical place. Elle est relation uniquement avec cette dernière.


