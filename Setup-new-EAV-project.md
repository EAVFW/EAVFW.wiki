## Create new EAV project
Following is an overview of the required steps needed to complete to create a new EAV solution.
<br>This involves a collection of instructions taken primarily from EAVFW.Templates, and some information is also available in READMEs found in the project files.

### Recommended development tools
Following programs are recommended to use when working on the project:
- Windows Terminal : For running CLI commands, starting development server, etc.
- Visual Studio : Standard IDE for the projects development, building, running, debugging, etc.
- Docker desktop : Gives a clear overview of running containers, snapshots of containers, etc.
- Microsoft SQL Server Management Studio (SSMS) : Good for making database operations, and easily viewing data in tables, etc.
- Github : For version control. Especially makes it easier for multiple developers to work on the project concurrently.

For more information see [Development tools](https://github.com/EAVFW/EAVFW/wiki/Development-tools)

### Quick setup
**Status before:** An installed Integrated Development Environment (IDE) able build C# projects (e.g. Visual Studio (VS))
<br>**Status after:** A project that is able to be opened in the browser

- Step 1: Clone the EAVFW.Templates repository to your local file system. (e.g. in a directory named "dev")
- Step 2: Open a CLI in the root of the cloned EAVFW.Templates
- Step 3: Install framework using ```dotnet new --install .\templates\EAVFW\``` and then ```dotnet new --install .\templates\EAVFW.NextJS\```. This will allow the use of the framework at the same level as the folder containing the root of the repository. Meaning a folder in the File Explorer where the folder "EAVFW.Templates" (or whatever you changed the name to when cloning) is located.
- Step 4: Create the containing directory and enter it by running ```cd ..\ ; mkdir <NameOfContainingFolder> ; cd <NameOfContainingFolder>``` (Windows Terminal) or ```cd ..\ && mkdir <NameOfContainingFolder> && cd <NameOfContainingFolder>``` (Command prompt), where ```<NameOfContainingFolder>``` is the name of the root directory in the project that will be created. <br>(e.g. ```cd ..\ ; mkdir EAV002 ; cd EAV002```)
- Step 5: Start the new project by using 
```dotnet new eavfw --projectPrefix "<customerAcronym>" --mainAppReplace "<MyApp>" --databaseName "<DatabaseName>" --yourUserName "<YourName>" --yourUserEmail "<YourEmail>" --yourUserPrincipalName "<YourFullNameInPascalCase>``` . Where:
    - ```<customerAcronym>``` represents an acronym or short name for the customer for which the solution will be developed. 
    - ```<MyApp>``` represents the name of the app project in the solution.
    - ```<DatabaseName>``` represents the name of the main database.
    - ```<YourUserName>``` the name of the user, that gets added to the development database.
    - ```<YourEmail>``` the mail of the user, that gets added to the development database, and is used to get access to the web project.
    - ```<YourFullNameInPascalCase>``` the name of the user in PascalCaseFormat.<br>
<br>(e.g. ```dotnet new eavfw --projectPrefix "MyOrg002" --mainAppReplace "MyEAVTestApp002" --databaseName "MyEAVTestAppDatabase002" --yourUserName "Emil Lundqvist" --yourUserEmail "ejl@delegate.dk" --yourUserPrincipalName "EmilJohannesLundqvist"```)

- Step 6: When applying the framework the CLI output will request confirmation for the usage of different tools and extensions. You most likely want to accept all of them (`y` and hit enter when prompted).
- Step 7: Run the commands ```npm run gm ; npm run eav-nextjs ; npm install --force ; npm run buildforrun``` (Windows Terminal) or ```npm run gm && npm run eav-nextjs && npm install --force && npm run buildforrun``` (Command prompt). This will install dependencies and setup the web portal.
- Step 8: Open the solution file (can be done either from File explorer, your IDE or via the command ```npm run open-sln```).
- Step 9: Build the solution.
- Step 10: Run the command ```npm run set-user-secrets```. This will set the configuration variables for the mailserver in user-secrets, as well as the connection string to the data base. 
- Step 11: Run ```npm run mail-create ; npm run db-create``` (Windows Terminal) or ```npm run mail-create && npm run db-create``` (Command prompt). This will start a mailslurper and a database instance in separate docker containers. If an error is encountered during this follow the more in depth steps in _Part 3: Setup mailserver and database_. You might just have docker containers runnning on the same port, or using the same name. In that case run the command ```npm run db-recreate``` to stop and remove, and then recreate the database container. Same thing can be done for the mail container by running ```npm run mail-recreate```.
- Step 12 (TEMP): In the web application project (in the apps folder) expand the 'Infrastructure' folder, and open 'PasswordlessExtensions.cs' in a tab in the IDE. Then go to Line 90, set a breakpoint on the lambda function with "url".
  - (in Visual Studio) move the cursor inside the string after the lambda expression and press 'F9'. You can also choose to set 'watch' on the variable "url".
  - (in VSCODE) You can set a breakpoint on the line and choose to debup the lambda function.
- Step 13 (TEMP): Run the web application project in debug configuration. This will open up a browser window on [https://localhost:44390/Account/Login/?ReturnUrl=%2F](https://localhost:44390/Account/Login/?ReturnUrl=%2F).
- Step 14: Input your email (the one you created the project with, or defined in package.json npm script) and press 'Login'.
![image](https://user-images.githubusercontent.com/42939315/180197588-538c0f9c-24ad-425c-8025-f9f0612dedd4.png)
- Step 15 (TEMP): In the IDE, your code should be paused at the breakpoint you set earlier. Here you should hold your curser over the "url" variable, or from the 'watch' you set on "url, copy the value containing the url you need to login. Then press 'Continue' on the debugger.
![image](https://user-images.githubusercontent.com/42939315/180196347-3b25fe3a-3860-47bb-aa2d-5a632f1ac2d2.png)
- Step 16 (TEMP): To login just paste the copied url into the addressbar of a browser tab and remove the string literals at the start and end of the address. Going to this address will then login to the system as your user. Saving the address as a bookmark will make it easier to open again at a later point.
![image](https://user-images.githubusercontent.com/42939315/180199022-dfaaa3d1-0253-4327-b716-5859b3422bb5.png)
<br>v<br>
![image](https://user-images.githubusercontent.com/42939315/180199157-2986ff51-9b8c-4514-bf1e-9e92cae0caf9.png)

- Now you have successfully setup and opened the initial EAV project and are ready to develop.


<br>
<br>






### Part 1: Creating the solution
**Status before:** An installed Integrated Development Environment (IDE) able build C# projects (e.g. Visual Studio (VS))
<br>**Status after:** A solution containing placeholder data, ready for further defining and customization.

- Step 1: Clone the EAVFW.Templates repository to your local file system. (e.g. in a directory named "dev")
- Step 2: Open a CLI in the root of the cloned EAVFW.Templates
- Step 3: Install framework using ```dotnet new --install .\templates\EAVFW\``` and then ```dotnet new --install .\templates\EAVFW.NextJS\```. This will allow the use of the framework at the same level as the folder containing the root of the repository. Meaning a folder in the File Explorer where the folder "EAVFW.Templates" (or whatever you changed the name to when cloning) is located.
- Step 4: Make a new directory at the same level as the cloned EAVFW.Templates. This directory will become the root directory for the generated EAV project. (e.g. a new directory called "EAV002" located in the "dev" directory)
- Step 5: Open a CLI in the root of the new directory.
- Step 6: Start the new project by using 
```dotnet new eavfw --projectPrefix "<customerAcronym>" --mainAppReplace "<MyApp>" --databaseName "<DatabaseName>" --yourUserName "<YourName>" --yourUserEmail "<YourEmail>" --yourUserPrincipalName "<YourFullNameInPascalCase>``` . Where:
    - ```<customerAcronym>``` represents an acronym or short name for the customer for which the solution will be developed. 
    - ```<MyApp>``` represents the name of the app project in the solution.
    - ```<DatabaseName>``` represents the name of the main database.
    - ```<YourUserName>``` the name of the user, that gets added to the development database.
    - ```<YourEmail>``` the mail of the user, that gets added to the development database, and is used to get access to the web project.
    - ```<YourFullNameInPascalCase>``` the name of the user in PascalCaseFormat.<br>
<br>(e.g. ```dotnet new eavfw --projectPrefix "MyOrg002" --mainAppReplace "MyEAVTestApp002" --databaseName "MyEAVTestAppDatabase002" --yourUserName "Emil Lundqvist" --yourUserEmail "ejl@delegate.dk" --yourUserPrincipalName "EmilJohannesLundqvist"```)

- Step 7: When applying the framework the CLI output will request confirmation for the usage of different tools and extensions. You most likely want to accept all of them (`y` and hit enter when prompted).
- Step 8: Open the project in an IDE (can be done simply be opening the .csproj file, from the newly created directory containing the solution, in VS).
- Step 9: After the project has completed opening build the solution. The 'Generated' folder under the '.Models' project should now have been populated, if not then build again.

### Part 2: Setting up the web portal
**Status before:** Completed _Part 1: Creating the solution_, docker installed
<br>**Status after:** A project that is able to be opened in the browser

- Step 1: Open a CLI in the root of the repository created in _Part 1_
- Step 2: Generate the web files using ```npm run eav-nextjs``` .
- Step 3: Install the needed dependencies using ```npm install --force```
- Step 4: Build and export the files needed in the web portal by running ```npm run buildforrun```.

### Part 3: Setup mailserver and database
**Status before:** Completed _Part 2: Setting up the web portal_
<br>**Status after:** A project with a local database initially setup for the project
- Step 1: From the root of the project from _Part 1_ and _Part 2_ run the CLI command ```npm run set-user-secrets```. This will set up user secrets needed to run the mailserver, that will be used to get access to the system, as well as the needed variables for connecting to the local database.
- Step 2: Run the command ```npm run mail-create``` This will start the mailserver in a docker container. If encountering a problem see: [troubleshooting docker containers](https://github.com/EAVFW/EAVFW/wiki/Troubleshooting#docker-container-problems)
- Step 3: Run the command ```npm run db-create```. This will start a running docker container with a database generated from a script made for initializing the starting point for the database in your project.

### Part 4: Access the web portal
**Status before:** Completed _Part 3: Setup mailserver and database_
<br>**Status after:** Access to the webportal as the admin user setup in the local database
- Follow Step 12 though 16 in _Quick setup_

## Continued development
- For adding entities modify manifest.json in the root project, and run ```npm run gm``` to apply the changes to the generated manifest used in the web project and database. 
  - If changes modify underlying datamodel, the database needs to be recreated. To do this run ```npm run db-recreate``` from the root of the project.
- For running development server and getting instant feedback on changes (or quick feedback on manifest changes requiring an ```npm run gm```). Start the development server on port 3000 by running ```npm run localdev``` from the project root or ```npm run start``` from the web project. Then the it should be accessible on https://localhost:3000/ in a browser tab in the same window sharing a running instance of the project with a signed in user. The development server also gives better feedback in errors, so use it when testing and expecting an error on which you need more information.
- For getting overview and possibly making SQL calls it is recommended to use SQL Server Management Studio, see: [SSMS](https://github.com/EAVFW/EAVFW/wiki/Development-tools#microsoft-sql-server-management-studio-ssms). Connect using the credentials from the scripts in package.json. Default is:<br>
![image](https://user-images.githubusercontent.com/42939315/181011316-7096597d-8bc9-4138-b756-2a3e07b22394.png)
With the password Bigs3cRet
- For adding custom components write them as TypeScript or JavaScript in the web application project's components/CustomControls folder. Then reference the affected entity in manifest using ```"control": "<NameOfControl>"```, and export and reference in components/CustomControls/index.ts. ... ToDo more explaination ...
- For adding plugins (operational logic running in the backend, e.g. filtering, serching, ommitting, automatic naming, etc.) ... ToDo explaination ...
- 
