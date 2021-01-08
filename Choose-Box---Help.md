## Models:
* M_ChooseFolder:
_ Class with some default parameters to only select folders
* M_ChooseRaw:
    Basic inherit from the abstract class

## Examples:
* Window to choose only folder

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