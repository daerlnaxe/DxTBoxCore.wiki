## Models / Modèles:
* M_ChooseFolder:  
  Class with some default settings to select only folders.
  Classe avec des paramètres par défaut pour ne choisir que des dossiers.

* M_ChooseRaw:  
  Basic inherit from the abstract class.
  Basique héritage de la classe abstraite

## Examples:
* Window to choose only folders
* Fenêtre pour ne choisir que des dosssiers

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