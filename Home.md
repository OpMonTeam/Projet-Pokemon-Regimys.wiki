# Bienvenue sur le Projet Regimys

Regimys est un projet de fan-game pokémon débuté en septembre 2016 et imaginé en 2012. Ce fan-game est totalement open-source, ce qui permet aux plus grands fans de venir realiser leurs rêves les plus fous! Vous pouvez ajouter des pokémon, des attaques, des talents, et autres! Ce wiki sert plus d'une javadoc que d'un guide du jeu, mais après chacun pourra le modifier! Sur ce, bonne visite!

Jlppc, créateur du projet Regimys.

## Arborescence des classes

jlppc  
___    regimys  
___        objects  
___            [Attaque](https://bitbucket.org/jlppc/regimys/wiki/Attaque)  

La suite de cette page est une sorte de F.A.Q

## A quoi sert ce wiki ?

Comme dit plus haut, ce wiki sert surtout de Javadoc. Il y aura une page par classe (sauf classes récurentes comme les attaques) et autres choses que je n'ai pas encore prévues.

## Comment avoir le code?

Si vous ne savez pas utiliser Git, c'est le moment d'apprendre. Désolé, mais je fonctionne exclusivement sur Git. Vous pouvez cloner le dépot ici:

$ git clone https://jlppc@bitbucket.org/jlppc/regimys.git

## Je peux modifier le code comme je veux?

Alors... oui et non. D'abord, il faut bien sur modifier le code dans la limite du raisonnable. Il ne faut pas que cela soit totalement inutile ou rende le jeu trop facile. Ensuite, vos modifications doivent être dans une branche séparée de Master, que je fusionnerai avec la branche principale si je trouve les modifications interessantes.

## Vous êtes combien?

Sur ce projet, nous ne sommes que 2:
Moi, Jlppc, je m'occupe de la musique, de l'histoire et de la programmation.
Mon coequipier, qui n'a pas encore trouvé de pseudo, s'occupe de tous les graphismes hors nintendo!

## Ma façon de programmer

Je ne vous oblige pas à la suivres, mais c'est surtout pour que vous compreniez quelques constantes de ma manière de programmer:
* Les chaînes de caractères récurrentes sont enregistrées dans la classe StringKey
* Les getteurs retournant un booleen s'appellent le plus souvent isNomDeLaVariable et non pas getNomDeLaVariable
* Je trie rarement mes methodes (Je devrais)
* J'utilise la regle camelCase (Je ne mets pas d'underscore)
* Je déclare le plus souvent possible mes classes final
* J'ajoute l'annotation @Static du package jlppc.utils pour les classes ne contenant que des methodes ou variables statiques
* Je n'utilise que très rarement l'annotation SupressWarnings

