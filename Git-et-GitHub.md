## _Git_

[_Git_](https://git-scm.com/) est un système libre (_open source_) de contrôle de version qui permet de gérer rigoureusement les fichiers sources d'un projet et de conserver le récit complet des modifications. Dans un projet _git_, l'historique des versions est maintenu à travers un principe de détection de différences (dit _diffing_ en anglais) permettant d'enregistrer uniquement les modifications qui distinguent les versions plutôt que les fichiers complets propres à chacune des versions.
À l'origine, ce système a été conçu et développé par le créateur de Linux [Linus Torvalds](https://fr.wikipedia.org/wiki/Linus_Torvalds).

### Dépôt

Le «&nbsp;dépôt&nbsp;» (ou plus souvent «&nbsp;_repo_&nbsp;» de l'anglais «&nbsp;_repository_&nbsp;») est la base de tous les projets adoptant le système _git_.
Il s'agit essentiellement d'un répertoire qui contient, en plus des dossiers et documents que nous créons, un dossier `.git` servant entre autres à conserver l'historique des modifications.
Typiquement, en tant qu'utilisateur nous n'intervenons jamais directement sur le contenu de ce dossier, mais utiliserons plutôt des commandes ou des interfaces pour déclencher les fonctionnalités ou ajuster les configurations souhaitées.

:file_folder: `Mon-dépôt`

  ↳ :file_folder: `.git`
  
  ↳ ...

### Branches

#### Branche principale

Cette branche portant typiquement le nom `main` ou `master` est celle utilisée par défaut. Elle représente l'état de référence du projet. Par exemple, dans le cas d'un projet de développement (site web ou logiciel), le contenu de cette branche correspond généralement aux fichiers sources de la plus récente version stable diffusée.

#### Branches secondaires

Les participants d'un projet peuvent créer leur propre(s) branche(s) pour diverger temporairement du flux principal des activités. Il devient alors possible de travailler sur le projet avec un récit de modification indépendant des autres activités pour la durée de vie de la branche. Une fois que l'état souhaité des modifications est atteint, nous pouvons réintégrer le travail de cette branche secondaire en le fusionnant à la branche principale.

### Fonctionnement et commandes

Traditionnellement, _git_ prescrit aux utilisateurs un [ensemble de commandes](https://git-scm.com/docs) à exécuter dans une console (par exemple, _Terminal_ sur MacOS ou _CMD_ sur Windows), à partir de l'intérieur d'un dépôt, pour produire des effets spécifiques. Si vous désirez utiliser _git_ localement, sur votre propre ordinateur plutôt que via un fureteur, votre ordinateur aura besoin d'une interface afin d'interpréter les commandes. Les utilisateurs qui ne cherchent qu'à utiliser des fonctionnalités de base de _git_ peuvent aujourd'hui profiter d'interfaces graphiques qui simplifient l'utilisation de _git_ via des boutons et des champs d'entrée de texte (voir plus bas). Si vous désirez quand même explorer l'interface de ligne de commande, vous devrez [télécharger la version adéquate pour votre système d'exploitation](https://git-scm.com/download).

Quelques liens utiles pour commencer:
- [init](https://git-scm.com/docs/git-init/fr)
- [add](https://git-scm.com/docs/git-add/fr)
- [status](https://git-scm.com/docs/git-status/fr)
- [commit](https://git-scm.com/docs/git-commit/fr)
- [push](https://git-scm.com/docs/git-push/fr)

## _GitHub_ à la chaire UNESCO

GitHub constitue une plateforme où nous pouvons héberger gratuitement des projets qui utilisent le système _git_.
Qui plus est, le site propose un ensemble d'outils et de canaux de communications supplémentaires qui s'articulent autour du fonctionnement de _git_
pour gérer plus largement les projets et pour faciliter un pont plus directe entre le contenu des projets, les discussions, et la contribution des collaborateurs.

Pour simplifier l'expérience des utilisateurs moins familiers avec les interactions par lignes de commandes,
GitHub offre une [interface graphique pour bureau](https://desktop.github.com/) :sparkles: en plus du site ci-présent.

### _Projects_

_À venir_

### _Issues_

_À venir_

### _Discussions_

_À venir_

### _Wiki_

_À venir_