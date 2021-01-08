## Menu:
 - [Description](#Description)
 - [Fonctions](#Fonctions)
 - [Changements](#Changements)
 - [Aide](#Aide)

***

## Description
 Contains everything you need to show a progress box with a task behind launched by the box itselves (you don't have to create the task)

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsSimpleProgress_tmp.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsDoubleProgress_tmp.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

[Retour menu](#Menu)

***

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
## Changements:

<details open>
  <summary><b>Version 2.0.0.1 (En cours):</b></summary>

<p>   
- Ajout: Une classe générique dérivée d'I_ASBase en charge d'encapsuler n'importe quelle méthode passée afin de rendre compatible avec le système.
- Correction: La box de collec avait un bug relatif à la fermeture
</p>
</details>

<details open>
  <summary><b>Version 2.0.0.0:</b></summary>

<p>   
- Migration de .Net FrameWork à .Net Core
</p>
</details>


[Retour menu](#Menu)


[Retour menu](#Menu)


## Aide
 ### Exemples (lancement par un bouton):
  * Exemple 1: Avec une classe héritant de 'I_ASBase' (TestProgressCollec est un exemple fournit que vous pouvez trouver dans la librairie):


```
	DxAsCollecProgress db2;

	private void test(object sender, System.Windows.RoutedEventArgs e)
	{
		db2 = new DxAsCollecProgress(DxTBLang.File)
		{
			TaskToRun = new TestProgressCollec()    // TestProgressCollec est un exemple donné 
			{                  
				// --- TaskToRun Properties
			},
		};

		db2.ShowDialog();        
        }

	// TaskToRun must implement I_ASBase interface from my library
``` 

 * Exemple 2: Avec une méthode encapsulée dans la classe "Maou" (une classe générique pour éviter d'avoir l'obligation de créer une classe)
```
        DxAsCollecProgress db2;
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
 * Annexe: un exemple de la méthode utilisant 'Maou'
```
        /// <summary>
        /// Une méthode juste pour montrer
        /// </summary>
        /// <param name="tP">Utilisée par le model implémenté</param>
        /// <returns>
        /// Ce que vous voulez, Maou est generique, si vous devez retourner 'void' laissez sur 'object'
        /// </returns
        private object Foo(I_ASBase tP)
        {
            while (!tP.CancelToken.IsCancellationRequested)   // Stop le programme si l'annulation est requise
            {
                while (tP.IsPaused) // Pause la tâche lorsque l'utiilsateur appuie sur le bouton de fermeture de la fenêtre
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

## _Crédit pour les paroles au groupe "Modern English" pour l'excellente chanson "Melt with you"_
[Retour menu](#Menu)