Welcome to the EAVFW wiki!

## Create new EAV project
Following is an overview of the required steps needed to complete to create a new EAV solution.
<br>This involves a collection of instructions taken primarily from EAVFW.Templates, and some information is also available in READMEs found in the project files.

### Part 1: Creating the solution
**Status before:** None
<br>**Status after:** A solution containing placeholder data, ready for further defining and customization.

- Step 1: Clone the EAVFW.Templates repository to your local file system. (e.g. in a directory named "dev")
- Step 2: Open a CLI in the root of the cloned EAVFW.Templates
- Step 3: Install framework using ```dotnet new --install .\templates\EAVFW\``` . This will allow the use of the framework at the same level as the folder containing the root of the repository. Meaning a folder in the File Explorer where the folder "EAVFW.Templates" (or whatever you changed the name to when cloning) is located.
- Step 4: Make a new directory at the same level as the cloned EAVFW.Templates. (e.g. a new directory called "MyEAV001" located in the "dev" directory)