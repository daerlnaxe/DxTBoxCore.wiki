## Menu:
 - [Features](#Fonctions)
 - [Changements](#Changements)
 - [Aide](#Aide)

## Fonctions:

[Retour menu](#Menu)


## Changements:

<details open>
  <summary>Version 2.0.0.1 (En cours):   </summary>
 
***

- Actualisation graphique et migration vers un système avec modèle
- Correction des bugs relatifs aux images suite au passage vers .net Core
- Dissociation code du model du reste + classe abstraite + classe héritée
- Ajout: récupérations des dossiers spéciaux via une dll c++ managée
- Remplacement de la recherche temps réel par une recherche lancée via Ctrl+G, moins gourmand en ressources
- Mode alternatif fichier/dossier pour empêcher la selection de fichiers si l'on souhaite les afficher mais jamais pouvoir les sélectionner
- Correction mise à jour du dossier en collapsant/développant un dossier en cas de modification par l'explorer
- Correction diverses dont l'algorithme de recherche
- Correction : Erreur sur les dossiers dont l'accès est refusé par l'OS
- Correction : Blocage du développement quand il n'y a pas d'enfants
- Portage de la recherche dans l'arborescence quand on remplit une textbox ou en initialisant le chemin à la création

</details>

[Retour menu](#Menu)


## Aide:
### Classes
## Models:
* M_ChooseFolder:  
  Class with some default settings to select only folders.

* M_ChooseRaw:  
  Basic inherit from the abstract class.

## Examples:
* Window to choose only folders

```
TreeChoose cfe = new TreeChoose()
{  
    Model = new M_ChooseFolder()
    {
        StartingFolder = @"C:",
        HideWindowsFolder = true,
        PathCompareason = StringComparison.CurrentCultureIgnoreCase,
    }                 
};

cfe.ShowDialog();
```

[Retour menu](#Menu)


