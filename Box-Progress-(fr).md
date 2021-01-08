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

Crédit pour les paroles au groupe "Modern English" pour l'excellente chanson "Melt with you"