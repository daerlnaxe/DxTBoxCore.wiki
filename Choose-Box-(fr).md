## Menu:
 - [Description](#Description)
 - [Fonctions](#Fonctions)
 - [Changements](#Changements)
 - [Aide](#Aide)


[Retour menu](#Menu)

***

## Description
 Contient le nécessaire pour sélectionner des fichiers ou des dossiers dans une fenêtre

![](https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/TreeView2.png)



***

## Fonctions:
 - L'algorithme concernant la liste des fichiers et dossiers est totalement séparé de la fenêtre, réutilisable pour n'importe quelle fenêtre
 - Possibilité d'afficher les fichiers ou non.
 - Possibilité de ne pas permettre la sélection des fichiers (accélère la navigation pour l'utilisateur)
 - Anglais/Français (dépend du langage de l'os, voir dans DxTBLang pour ajouter une langue)
 - Fonction de recherche dans les branches pour retrouver un chemin, stoppe à la dernière partie valable du chemin
 - Possibilité de masquer des dossiers
 - Deux classes déjà implémentées permettent de rapidement paramétrer le model à passer
 - Contient une classe abstract contenant le principal algorithme, commun pour les fichiers et dossiers.

[Retour menu](#Menu)

***

## Changements:

<details open>
  <summary><b>Version 2.0.0.1 (En cours):   </b></summary>

<p>
   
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
</p>
</details>


<details>
  <summary><b>Version 2.0.0.0:   </b></summary>
<p>   
- Migration de .net Framework à .Net Core
</p>
</details>

[Retour menu](#Menu)

***

## Aide:
<details open>
  <summary><b>Classes</b></summary>
<p>
-  Models:
    * M_ChooseFolder:  
    Classe avec des paramètres par défaut pour ne selectionner que les dossiers.

    * M_ChooseRaw: 
    Classe basique directement héritée de la classe abstraite
</p>
</details>
  

<details open>
  <summary><b>Exemples:</b></summary>
<p>
- Fenêtre pour ne choisir que les dossiers:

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
</p>
</details>

[Retour menu](#Menu)


