## Menu:
 - [Description](#Description)
 - [Features](#Features)
 - [Changelog](#Changelog)
 - [Help](#Help)

***

## Description
 Contains everything you need to show a progress box with a task behind launched by the box itselves (you don't have to create the task)

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsSimpleProgress_tmp.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsDoubleProgress_tmp.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

[Retour menu](#Menu)

## Fonctions
 Les fonctions ne concernent que les deux dernières boites de progression 'DxAsCollecProgress' et 'DxAsProgress'

- Basé sur un système avec modèle/code à part.
- Systeme d'interfaces et classes abstraites afin de permettre l'utilisation avec d'autres modeles.
     * Le système d'interface I_ASBase a un token pour clore la tâche.
     * Le système d'interface I_ASBase a un booléen pour mettre en pause si vous l'intégrez à votre algorithme.
- Au sujet des fenêtres:
     * Elles utilisent le booléen pause lorsque l'utilisateur clique sur fermer afin de permettre la mise en pause de l'algorithme.
     * Elles fonctionnement avec tâche en fond.
     * Elles se terminent seules en passant leur méthode de fermeture à la tâche.
     * Elles se ferment en thread-safe mode si l'utilisateur appuie sur le bouton de fermeture (demande avant)
- Au sujet de la classe asbtraite:
     * La méthode de lancement de la tâche incorpore un délais de 50ms avant de lancer la tâche
     * La méthode de lancement ajoute la fermeture de la fenêtre à la fin de la tâche.

[Retour menu](#Menu)

***

***
## Help

<details open>
  <summary>Classes</summary>
<p>
-  WOIK
</p>
</details>

<details open>
  <summary><b>Example 1 (Class):</b></summary>
<p>
  With a class inheriting from I_ASBase (TestProgressCollec is a provided example you can find in the library):

```
DxAsCollecProgress db2;
// Example with a button to launch
// TaskToRun must implement I_ASBase interface from my library
private void test(object sender, System.Windows.RoutedEventArgs e)
{
    db2 = new DxAsCollecProgress(DxTBLang.File)
    {
	TaskToRun = new TestProgressCollec()    // TestProgressCollec is a sample given 
        {
        	// --- TaskToRun Properties
	},
    };
    db2.ShowDialog();        
}
``` 
</p>
</details>

<details open>
  <summary><b>Example 2 (Method):</b></summary>
<p>
    With a method encapsuled into the class "Maou" (a generic class to avoid to create a class if not needed)

```
DxAsCollecProgress db2;
// Example with a button to launch
// TaskToRun must implement I_ASBase interface from my library
private void test(object sender, System.Windows.RoutedEventArgs e)
{
    db2 = new DxAsCollecProgress(DxTBLang.File)
    {
        TaskToRun = new Maou<object>()
        {
            ToRun = Foo
        },                    
    };
    db2.ShowDialog();        
}
```
</p>
</details>


<details open>
  <summary><b>Annex method used by example 2:</b></summary>
<p>
  An example of method to use with Maou

```
        /// <summary>
        /// A method just to show
        /// </summary>
        /// <param name="tP">Used by the model implemented</param>
        /// <returns>
        /// What you need, Maou is generic, if you need void let it on 'object'
        /// </returns
        private object Foo(I_ASBase tP)
        {
            while (!tP.CancelToken.IsCancellationRequested)   // Stop program if cancel is requested
            {
                while (tP.IsPaused) // Pause task when user click to close window
                {
                    Debug.WriteLine("I stop the world and melt with you");
                    Thread.Sleep(100);
                }
                Debug.WriteLine("Moving forward using all my breath");
                Thread.Sleep(100);
            }

            Debug.WriteLine("Dream of better lives the kind which never hates");
            return null;
        }

```
</p>
</details>

### _Credits for lyrics to "Modern English" for the excellent song "Melt with you"_

[Retour menu](#Menu)