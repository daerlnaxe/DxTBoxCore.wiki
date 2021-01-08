## Modèles:
* M_ChooseFolder:  
  Classe avec des paramètres par défaut pour ne choisir que des dossiers.

* M_ChooseRaw:  
  Basique héritage de la classe abstraite

## Examples:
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