## Java-Version
As of the current version of the repository, JDK1.8 is mandatory to setup the project properly.

## Setup
1. Pull the code
2. Open existing project in pulled folder. (There should be a .project file already)
3. Add all lib/(slick|nifty)/*.jar files to the Libraries in the Build Path of the project.
4. Add the native-*.jar for your OS from the Libraries to the Build Path of the project
5. Unroll the added native-*.jar you just added and select "Native library location: ..."
6. There, click "Edit..." and then "Workspace" to select the folder lib/slick/natives-*/ depending on your OS as the path to the native libraries.
6. Add rsc/ and src/ to the Source in the Build Path of the project.
