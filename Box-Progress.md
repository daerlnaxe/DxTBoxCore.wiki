## Menu:
 - [Description](#Description)
 - [Features](#Features)
 - [Changelog](#Changelog)
 - [Help](#Help)

***

## Description
 Contains everything you need to show a progress box with a task behind launched by the box it selves (you don't have to create the task)

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsSimpleProgress_tmp.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

<img src="https://raw.githubusercontent.com/daerlnaxe/DxTBoxCore/main/Screenshots/AsDoubleProgress.png" alt="Screenshot(s)"
	title="Temporary Screenshot" width="800" />

[Back to menu](#Menu)

## Features
the Functions only concern the last two progress boxes 'DxAsCollecProgress' and 'DxAsProgress'.

- Based on system with split model/code.
- System of interfaces and abstract classes in order to permit using with different models.
     * Interface system 'I_ASBase' has a token to stop the task.
     * Interface system 'I_ASBase' has a boolean to pause task if you integrate it to your algorithm.
- About the windows:
     * Use pause boolean when user click on close in order to permit pause for the algorithm.
     * Work with a task behind.
     * Closing by itselves by passing a method to the task (auto).
     * Closing in thread-safe mode if user click on close button (ask if close)
- About the abstract class:
     * Launch method of the task integrate a 50ms delay before to launch the task.
     * Launch method add the closing method of the window at the end of the task.

[Back to menu](#Menu)

## Changelog:

<details open>

  <summary><b>Version 2.0.1.4 (Work In Progress):</b></summary>
<p> A little correction on DxProgressB1</p>
</details>

<details open>
  <summary><b>Version 2.0.0.1 (Work In Progress):</b></summary>

<p> 
  
- Add: A generic class inheriting 'I_ASBase' encapsulating any method in order to make it compatible for the windows.
- MaouEvo complements the Maou class to allow you to pass a parameter, modifying the behavior. You can use it as inspiration to create a class for your own use.
- Bugfix: The collec box had a bug relative to the closing.
</p>
</details>

<details>
  <summary><b>Version 2.0.0.0 (04/01/2021):</b></summary>

<p>   

- Migration from .Net FrameWork to .Net Core
- Creation of a box progress system managing by itself a method in background by using Task.
- System based on a total split pattern, with code and windows totally separated.
- A system of interfaces and abstract classes has been created to provide a base and a pattern in order to all will be managed with a less intervention.
- Two classes to test box progress
- To avoid problems, a lock has been installed on Collections (thread-safe)
</p>
</details>

[Back to menu](#Menu)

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
    With a method encapsulated into the class "Maou" (a generic class to avoid to create a class if not needed)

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

[Back to menu](#Menu)