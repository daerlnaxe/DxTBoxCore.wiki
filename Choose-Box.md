## Description
 Contains everything you need to select files or folders in a window (English version by default).

![French Version](https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/TreeView2.png)

***

## Menu:
 - [Features](#Features)
 - [Changelog](#Changelog)
 - [Help](#Help)

***

## Features:
 - The algorithm concerning the list of files and folders is completely separate from the window, reusable for any window.
 - Possibility to display the files or not.
 - Possibility to not allowing file selection (speeds up navigation for the user).
 - English/French (depends on the OS language, see in DxTBLang to add a language).
 - Branch search function to find a path, stops at the last valid part of the path.
 - Possibility to mask some directories.
 - Two classes already implemented allow you to quickly set the parameters of the model to be passed (One is dedicated to select only folders)
 - Contains an abstract class containing the main algorithm, common for files and folders.

[Back to menu](#Menu)

***

## Changelog:

<details open>
  <summary><b>Version 2.0.0.1 (En cours):   </b></summary>

<p>
   
- Choose Folder: Graphic Actualization & migration to a model system
- Bugfix: bugs related to pictures after migrated from .Net Framework to .Net Core
- Split code from window to a model system + abstract class + inherited classes
- Add: retrieving special folders via a managed c++ dll
- Replacement of the real-time search by a search launched via Ctrl+G, less resource-intensive
- Alternative file/folder mode to prevent files from being selected if you want to view them but without select them.
- Bugfix: upadting problem to refresh folder when collapse/expandt in case of modification by the window explorer
- Bugfix: various including search algorithm
- Bugfix: Error on folder dinied by OS
- Bugfix: Crash when expanding and no children
- Migration of research into three datas when fill a textbox or by initializing it at the creation
</p>
</details>


<details>
  <summary><b>Version 2.0.0.0:   </b></summary>
<p>   
- Migration from .net Framework to .Net Core
</p>
</details>

[Back to menu](#Menu)

***

## Help:
<details open>
  <summary>Classes</summary>
<p>
-  Models:
    * M_ChooseFolder:  
    Classe avec des paramètres par défaut pour ne selectionner que les dossiers.

    * M_ChooseRaw: 
    Classe basique directement héritée de la classe abstraite
</p>
</details>
  

<details open>
  <summary>Exemples:</summary>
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

[Back to menu](#Menu)


