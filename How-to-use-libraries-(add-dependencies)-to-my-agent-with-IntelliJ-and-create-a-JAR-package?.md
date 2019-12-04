_Before following these steps, alternatively, you can use Maven to manage dependencies (i.e. libraries). For this have a look at [this repository](https://github.com/tdgunes/MavenExampleAgent)._

This process in IntelliJ is called `Building Artifacts`.  In my local setup, the project structure I set up is:

`ProjectFolder/`  
`ProjectFolder/out`  <- This folder will be for compiled/built items from IntelliJ  
`ProjectFolder/src/group<number>/` <- The source code of the agent is here  
`ProjectFolder/src/deps/` <- all the dependencies (i.e. libraries) used in the project are here.  
`ProjectFolder/genius-<version>/` <- The extracted genius files from the downloaded Genius zip.  

**To test your agent during development**, you need to do:

1. Follow from the user interface: `File -> Project Structure -> Project Settings -> Libraries`
2. Add `genius-<version>.jar` and your all dependencies
3. Follow from the user interface: `Run -> Edit Configurations`
4. Add new configuration: `Application`
5. Name this configuration as `Genius`.
6. Set Main class as `genius.Application`
7. Set working directory as `ProjectFolder/genius-<version>/`
8. Click `OK`

At this point every time when you run or build this new configuration, your agent will be built (i.e. class file will be generated) under `ProjectFolder/out/production/`.

**To create the jar packages with IntelliJ:**


1. Follow from the user interface: `File -> Project Structure -> Project Settings -> Artifacts`
2. Add artifact by `JAR -> Empty`
2. Set name of the artifact with your group name, for instance `group1` (This will be the name of the jar package.)
3. Select the `Output Layout` tab
4. From `Available Elements` tab, drag and drop the compile output, your agents code to the left tab. This adds your agent's compiled code to the project.
5. To add the source code, right click the added compile output, `Add copy of -> Module Sources` to add the source code of your agent.
6. To add the dependencies (i.e. libraries), that are used, from the right tab (Output Layout Tab), for each dependency: Right click the dependency and click `Extract into output root`
7. Click OK to finish the specification of the jar package.
8. To create the package, follow from the user interface `Build -> Build Artifacts -> <ArtifactName> -> Build`
9. Find the generated jar package in `ProjectFolder/out/artifact/<ArtifactName>/<ArtifactName>.jar`

**To test if you correctly generated the jar package:**

1. Copy this file to `ProjectFolder/genius-<version>` folder
2. Edit `multilateraltournament.xml` file by adding your agent as a party. For instance;
```
...
<party
        classPath="group1.Group1">
    <properties />
</party>
...
```
3. Then execute the following command from terminal:
```
java -cp genius-9.1.12.jar:group1.jar genius.cli.Runner multilateraltournament.xml
```

4. Verify that tournament setup works without any exceptions

**If you are getting exceptions, because of your default Java compiler's version is not 1.8**, in Ubuntu you can simply switch between default Java compiler by executing these commands:

```
java -version
update-java-alternatives --list
sudo update-java-alternatives --set /usr/lib/jvm/java-1.8.0-openjdk-amd64
java -version
```