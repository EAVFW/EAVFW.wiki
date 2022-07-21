Welcome to the EAVFW wiki!

## Create new EAV project
Following is an overview of the required steps needed to complete to create a new EAV solution.
<br>This involves a collection of instructions taken primarily from EAVFW.Templates, and some information is also available in READMEs found in the project files.

### Part 1: Creating the solution
**Status before:** An installed Integrated Development Environment (IDE) able build C# projects (e.g. Visual Studio (VS))
<br>**Status after:** A solution containing placeholder data, ready for further defining and customization.

- Step 1: Clone the EAVFW.Templates repository to your local file system. (e.g. in a directory named "dev")
- Step 2: Open a CLI in the root of the cloned EAVFW.Templates
- Step 3: Install framework using ```dotnet new --install .\templates\EAVFW\``` and then ```dotnet new --install .\templates\EAVFW.NextJS\```. This will allow the use of the framework at the same level as the folder containing the root of the repository. Meaning a folder in the File Explorer where the folder "EAVFW.Templates" (or whatever you changed the name to when cloning) is located.
- Step 4: Make a new directory at the same level as the cloned EAVFW.Templates. This directory will become the root directory for the generated EAV project. (e.g. a new directory called "MyEAV001" located in the "dev" directory)
- Step 5: Open a CLI in the root of the new directory.
- Step 6: Start the new project by using ```dotnet new eavfw --projectPrefix "<customerAcronym>" --mainAppReplace "<MyApp>" --databaseName "<DatabaseName>"``` . Where:
    - ```<customerAcronym>``` represents an acronym or short name for the customer for which the solution will be developed. 
    - ```<MyApp>``` represents the name of the app project in the solution.
    - ```<DatabaseName>``` represents the name of the main database.

(e.g. ```dotnet new eavfw --projectPrefix "MyOrg001" --mainAppReplace "MyEAVTestApp001" --databaseName "MyEAVTestAppDatabase001"```)
- Step 7: When applying the framework the CLI output will request confirmation for the usage of different tools and extensions. You most likely want to accept all of them (`y` and hit enter when prompted).
- Step 8: Open the project in an IDE (can be done simply be opening the .csproj file, from the newly created directory containing the solution, in VS).
- Step 9: After the project has completed opening. Rebuild the solution once. Then build the solution twice.

### Part 2: Setting up the web portal
**Status before:** Completed _Part 1: Creating the solution_
<br>**Status after:** A project that is able to be opened in the browser

- Step 1: Open a CLI in the root of the repository created in _Part 1_
- Step 2: Generate the web files using ```npm run eav-nextjs``` .
- Step 3: Install the needed dependencies using ```npm install --force```
- Step 4: Navigate to the web portal in the CLI. Can be done using ```cd .\apps\<customerAcronym>.<MyApp>``` where <customerAcronym> and <MyApp> is replaced by the names you chose in part 1 (you can click tab in most CLIs to get suggestions).
- Step 5: Build the web project with ```npm run build```. 

### Part 3: Readying runnable project
**Status before:** Completed _Part 2: Setting up the web portal_
<br>**Status after:** A project that is able to be opened in the browser

- Step 1: Navigate to the web portal in the CLI. Can be done using ```cd .\apps\<customerAcronym>.<MyApp>``` where <customerAcronym> and <MyApp> is replaced by the names you chose in part 1 (you can click tab in most CLIs to get suggestions).
- Step 2: Set the configuration for SMTP by running ```dotnet user-secrets set "Smtp:Port" "2500" ; dotnet user-secrets set "Smtp:Host" "127.0.0.1" ; dotnet user-secrets set "Smtp:EnableEmails" "true"``` .
- Step 3: Add connection string for establishing db connection locally by running ```dotnet user-secrets set "ConnectionStrings:ApplicationDb" "Server=localhost; Initial Catalog=databaseName; User ID=sa; Password=Bigs3cRet"``` .


### Part 4: Setup DB
**Status before:** Completed _Part 3: Readying runnable project_ , docker installed, Azure storage emulator installed and running
<br>**Status after:** A project with a underlying local database instance running in a docker container

(Following steps depend on npm scripts in the root projects package.json. To see the commands behind the defined scripts, view the package.json in the solution items folder)
- Step 1: In the root of your project, run ```npm run db-connection-string``` to setup user secret for connecting to the database, that will get setup in the following steps.
- Step 2: If you don't already have a container using the name you picked as `<customerAcronym>`, then run ```npm run db-create```. Otherwise, if you already have a container using that name, and you don't mind overwriting it, run ```npm run db-recreate```. This will start a running docker container with a database generated from a script made for initializing the starting point for the database in your project.
- If you wish to see the create



#### Setup DB:
```
docker run -v ${PWD}/../../scripts/DLF.ArbejdstidsRegistrering.HelperScripts/bin/Debug/netcoreapp3.1/dbinit/:/opt/dbinit/ -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Bigs3cRet' -e 'MSSQL_PID=Express' -p 1444:1433 --name dlf -d mcr.microsoft.com/mssql/server:2019-latest

dotnet user-secrets set "ConnectionString" "Server=127.0.0.1,1444; Initial Catalog=<customerAcronym>; User ID=sa; Password=Bigs3cRet;TrustServerCertificate=true"

```

#### generate .cert files:
**Status before:** openssl installed

- Step 1: In the .\apps\<customerAcronym>.<MyApp> folder, create a .cert open a terminal in that folder (from the .\apps\<customerAcronym>.<MyApp>, run ```mkdir .cert ; cd .cert```
- Step 2: from the CLI in the .cert directory, run ```<locationForOpenSSLInstallation>\OpenSSL\bin\openssl.exe req -x509 -nodes -new -sha256 -days 1024 -newkey rsa:2048 -keyout RootCA.key -out RootCA.pem -subj "/C=US/CN=Example-Root-CA" -config <locationForOpenSSLInstallation>\OpenSSL\bin\openssl.cnf```








### Part 1 & 2 - Quick setup
**Status before:** An installed Integrated Development Environment (IDE) able build C# projects (e.g. Visual Studio (VS))
<br>**Status after:** A project that is able to be opened in the browser

- Step 1: Clone the EAVFW.Templates repository to your local file system. (e.g. in a directory named "dev")
- Step 2: Open a CLI in the root of the cloned EAVFW.Templates
- Step 3: Install framework using ```dotnet new --install .\templates\EAVFW\``` and then ```dotnet new --install .\templates\EAVFW.NextJS\```. This will allow the use of the framework at the same level as the folder containing the root of the repository. Meaning a folder in the File Explorer where the folder "EAVFW.Templates" (or whatever you changed the name to when cloning) is located.
- step 4: Run the commands ```cd ..\ ; mkdir EAV002 ; cd EAV002 ; dotnet new eavfw --projectPrefix "MyOrg002" --mainAppReplace "MyEAVTestApp002" --databaseName "MyEAVTestAppDatabase002"```
- Step 5: When applying the framework the CLI output will request confirmation for the usage of different tools and extensions. You most likely want to accept all of them (`y` and hit enter when prompted).
- Step 6: Run the commands ```npm run gm ; npm run eav-nextjs ; npm install --force ; npm run buildforrun```. This will install dependencies and setup the web portal.
- Step 7: Run the commands ```npm run mail-server-config ; npm run db-create ; npm run mail-create```. This will start a mailslurper in and a database instance in separate docker containers. If an error is encountered during this follow the more in depth steps in _Setup DB_ and _Setup mailslurper_. You might just have docker containers runnning on the same port, or using the same name. In that case run the command ```npm run db-recreate``` to stop and remove, and then recreate the database container. Same thing can be done for the mail container by running ```npm run mail-recreate```. 