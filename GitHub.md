## What is GitHub

[to do: translate...]
GitHub constitue une plateforme web centralisée où nous pouvons héberger gratuitement des projets archivés à l'aide du système _git_.
Qui plus est, le site propose un ensemble d'outils et de canaux de communications supplémentaires qui s'articulent autour du fonctionnement de _git_ pour gérer plus largement les projets et pour faciliter un pont plus directe entre le contenu des projets, les discussions, et la contribution des collaborateurs.

### First of all, what is _Git_?

[to do: translate...]
[_Git_](https://git-scm.com/) est un système libre (_open source_) de contrôle de version qui permet de gérer rigoureusement les fichiers sources d'un projet et de conserver le récit complet des modifications. Dans un projet _git_, l'historique des versions est maintenu à travers un principe de détection de différences (dit _diffing_ en anglais) permettant d'enregistrer uniquement les modifications qui distinguent les versions plutôt que les fichiers complets propres à chacune des versions.
À l'origine, ce système a été conçu et développé par le créateur de Linux [Linus Torvalds](https://fr.wikipedia.org/wiki/Linus_Torvalds).

#### Repositories (_repos_)

[to do: translate...]
Le «&nbsp;dépôt&nbsp;» (ou plus souvent «&nbsp;_repo_&nbsp;» de l'anglais «&nbsp;_repository_&nbsp;») est la base de tous les projets adoptant le système _git_.
Il s'agit essentiellement d'un répertoire qui contient, en plus des dossiers et documents que nous créons, un dossier `.git` servant entre autres à conserver l'historique des modifications.
Typiquement, en tant qu'utilisateur nous n'intervenons jamais directement sur le contenu de ce dossier, mais utiliserons plutôt des commandes ou des interfaces pour déclencher les fonctionnalités ou ajuster les configurations souhaitées.

:file_folder: `the-repository-name`

  ↳ :file_folder: `.git`
  
  ↳ ..._the repository's contents_

#### A few useful links on git

The _Git_ archiving system comes with a rather dry command language. As we will see below, as a user you can use different tools to interact with git using higher-level and simplified interfaces (more human-readable commands, graphical interfaces, etc.). In these cases, the tools will generally handle the lower-level _Git_ commands themselves, but it can still be useful and interesting to know what these underlying building blocks are, or at least have an idea of what they look like. Here are a few documentation links on some of the most commonly used git commands:

- [init](https://git-scm.com/docs/git-init/fr)
- [add](https://git-scm.com/docs/git-add/fr)
- [status](https://git-scm.com/docs/git-status/fr)
- [commit](https://git-scm.com/docs/git-commit/fr)
- [push](https://git-scm.com/docs/git-push/fr)

While these can look simple after some time familiarising yourself with them, it is worth noting that there also are some more complex ones used to handle a variety of situations (ex.: to resolve conflicts when users are trying to merge two different states of a repository branch).


> ℹ️ __Documentations__
> 
> As a more general note, notice above we shared links to [Git's website](https://git-scm.com/) where pages present in details some commands. Such sections of a tool's website are usually referred to as _docs_ (short for documentation). It is a very common practice in the digital world to offer an exhaustive public documentation to users to ensure they can learn how to use their tools in-depth. For example, GitHub also has its own docs, with articles on wide variety of subjects: https://docs.github.com/en.


### Working with GitHub: interfaces

To use github:

#### Website

If you are reading this wiki, you most likely are doing so on [GitHub's website](www.github.com).

#### GUI / Desktop app

[to do: translate...]
Pour simplifier l'expérience des utilisateurs moins familiers avec les interactions par lignes de commandes,
GitHub offre une [interface graphique pour bureau](https://desktop.github.com/) :sparkles: en plus du site ci-présent.

#### CLI

## Why are we using GitHub?

- Équipe grandissante
- formalisation des procédés internes, communications, archivage
- compatibilité / proximité avec ressources de programmation des projets numériques
- Accroitre alphabétisme numérique

## Common procedures

### Creating an issue

(How to create an issue from start to finish (including adding assignees, description and creation of tasks, dynamic of assigning/un-assigning tasks to someone, use of hashtag numbers (!!), adding direct links to files, closing of issue…) )

### Creating a discussion

### Tagging someone

### Tagging an issue

### Creating/managing files

(How to create an .md file for direct editing?)

### Add

#### Commmit

#### Push

### Customizing a project view




### Branches

#### Branche principale

Cette branche portant typiquement le nom `main` ou `master` est celle utilisée par défaut. Elle représente l'état de référence du projet. Par exemple, dans le cas d'un projet de développement (site web ou logiciel), le contenu de cette branche correspond généralement aux fichiers sources de la plus récente version stable diffusée.

#### Branches secondaires

Les participants d'un projet peuvent créer leur propre(s) branche(s) pour diverger temporairement du flux principal des activités. Il devient alors possible de travailler sur le projet avec un récit de modification indépendant des autres activités pour la durée de vie de la branche. Une fois que l'état souhaité des modifications est atteint, nous pouvons réintégrer le travail de cette branche secondaire en le fusionnant à la branche principale.

### Fonctionnement et commandes

Traditionnellement, _git_ prescrit aux utilisateurs un [ensemble de commandes](https://git-scm.com/docs) à exécuter dans une console (par exemple, _Terminal_ sur MacOS ou _CMD_ sur Windows), à partir de l'intérieur d'un dépôt, pour produire des effets spécifiques. Si vous désirez utiliser _git_ localement, sur votre propre ordinateur plutôt que via un fureteur, votre ordinateur aura besoin d'une interface afin d'interpréter les commandes. Les utilisateurs qui ne cherchent qu'à utiliser des fonctionnalités de base de _git_ peuvent aujourd'hui profiter d'interfaces graphiques qui simplifient l'utilisation de _git_ via des boutons et des champs d'entrée de texte (voir plus bas). Si vous désirez quand même explorer l'interface de ligne de commande, vous devrez [télécharger la version adéquate pour votre système d'exploitation](https://git-scm.com/download).



## _GitHub_ à la chaire UNESCO

