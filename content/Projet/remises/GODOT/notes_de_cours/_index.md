+++
title = "Notes de cours"
weight = 2
+++

![Godot_logo](Godot.svg)

## Qu'est-ce que GODOT?

Godot est un moteur de jeu vidéo gratuit et open source sous la license MIT pour bâtire des jeux 2D, 3D et XR pour PC, console et mobile. Godot supporte officiellement plusieurs language de programmation, comme C/C++ et C#, mais comprend aussi son propre language de programmation basé sur une forme de Python simplifié; GDScript. Mais contrairement à la programmation d'application traditionnelle, un moteur de jeu vidéo va simplifié la création et le dévellopemment, et la programmation traditionnelle ne touche qu'entre 20 et 40% d'un jeu simple bâtis avec un moteur de jeu. La gestion de mouvement, d'intéraction complexe et de sauvegarde est inplémenté avec du code, alors que le reste du jeu, comme le terrain 2D ou 3D, les *sprites*, les *props*, les éléments *ui* et les éléments interactifs son bâtis et gérés avec des **Nodes**.

![node_exemple](node.png)

## Qu'est-ce qu'un Node?

Les nodes sont les blocs de construction de Godot. Un node ne peut gérer qu'**un élément** du jeu à la fois, liés ensembles ils forment une **Scène**. Une scène représente un objet Godot complexe, comme le personnage joueur, qui peut être ajouter à un autre scène, comme notre niveau, avec d'autre scène, comme des piques dangeureus et une fraise collectible. *(voir ci-dessus)*

> [!info]- La logique d'une scène simple Godot
> Dans un jeu vidéo, une balle est plus qu'un simple objet. Pour son bon fonctionnement, une balle comprend plusieurs éléments, plusieurs **nodes** qui forment la scène de notre balle:
>
> - Un **sprite** qui contient la vue de la ball
> - Une **collition box** qui délimite l'espace que la ball utilise dans le monde et qui gère les intéractions avec ce monde
>    - (Si on veut ajouter un son quand notre balle fait impact le sol, un **audioStreamPlayer node** dois être appelé)
>
> La collition box détermine qu'est-ce que l'objet est, et le sprite détermine son apparence. Un objet, **2 nodes**. Mais 2 n'est pas la limite, une scène complex comme un enemie peut contenir **50+ nodes** pour son fonctionnement.

![scene_referencing_exemple](scene_reference.png)

Une scène peut être copier et rappeller dans d'autre scène comme un ennemie ou la fraise collectible mentionné. Chaque exemple de cette fraise on leur propre ID et leur propres variables indépendantes, si une fraise est collecté, les autres fraises ne sont pas automatiquement collecté aussi. **MAIS** si la **scène** de la fraise est modifié, **TOUTES** les fraises seront modifiés de la même façon, parce que chaque instance d'une fraise fait appelle à la même **scène**.

Si on cherche a modifié un seule exemple d'une scène, il faut se rappeller qu'une scène peut être ajouter à **d'autre scène**.

![scene_inside_of_scenes_exemple](scene_in_scene.webp)

L'image ci-dessus 

[Documentation Godot](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/nodes_and_scenes.html) (en anglais, pas disponible en français)