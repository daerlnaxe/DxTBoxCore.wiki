### Examples (button to launch):
 * With class inheriting from I_ASBase:


```
	DxAsCollecProgress db2;

	private void test(object sender, System.Windows.RoutedEventArgs e)
	{
		db2 = new DxAsCollecProgress(DxTBLang.File)
		{
			TaskToRun = new TestProgressCollec()
			{                  
				// --- TaskToRun Properties
			},
		};

		db2.ShowDialog();        
        }

	// TaskToRun must implement I_ASBase interface from my library
```
 
 * With a method encapsuled into