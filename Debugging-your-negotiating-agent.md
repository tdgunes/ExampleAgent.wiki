Rather than using `System.out.println(someVariable)` or logging variables to a text file, you can use the debug mode of your IDE. 

## Using Intellij CE/IDEA

Specifically in Intellij, you need to add a new `run configuration` to your project:

1. Click `Select Run/Debug Configuration`, then `Edit Configuration`.

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/debug/1.png)

2. Add a new `Application` configuration.

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/debug/2.png)

3. You need to fill out `Main class` and `Working directory` fields. For `Main class`, search for `NegoGUIApp` and pick main class.  

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/debug/3.png)

4. Working directory must be where your `negosimulator.jar` file is located at (i.e. `genius` folder). 

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/debug/4.png)

5. After adding breakpoints (or/and debugging rules), run Genius in debug mode as shown below:

![](https://raw.githubusercontent.com/tdgunes/ExampleAgent/master/wiki/debug/5.png)

## Using Eclipse (Neon or higher)

You can find the steps in the [official GENIUS manual](https://ii.tudelft.nl/genius/sites/default/files/userguide.pdf) in the appendix section. 
