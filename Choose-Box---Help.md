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