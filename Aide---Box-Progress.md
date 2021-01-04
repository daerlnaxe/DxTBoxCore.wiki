### Examples (button to launch):
 * With class inheriting from I_ASBase (TestProgressCollec):


```
	DxAsCollecProgress db2;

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

	// TaskToRun must implement I_ASBase interface from my library
``` 

 * With a method encapsuled into the class "Maou" (a generic class to avoid to create a class if not needed)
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