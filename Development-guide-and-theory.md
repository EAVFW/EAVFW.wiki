Guide for the developer working on defining and making a tailored solution using the EAVFW.

## Continued development
- For adding entities modify manifest.json in the root project, and run ```npm run gm``` to apply the changes to the generated manifest used in the web project and database. 
  - If changes modify underlying datamodel, the database needs to be recreated. To do this run ```npm run db-recreate``` from the root of the project.
- For running development server and getting instant feedback on changes (or quick feedback on manifest changes requiring an ```npm run gm```). Start the development server on port 3000 by running ```npm run localdev``` from the project root or ```npm run start``` from the web project. Then the it should be accessible on https://localhost:3000/ in a browser tab in the same window sharing a running instance of the project with a signed in user. The development server also gives better feedback in errors, so use it when testing and expecting an error on which you need more information.
- For getting overview and possibly making SQL calls it is recommended to use SQL Server Management Studio, see: [SSMS](https://github.com/EAVFW/EAVFW/wiki/Development-tools#microsoft-sql-server-management-studio-ssms). Connect using the credentials from the scripts in package.json. Default is:<br>
![image](https://user-images.githubusercontent.com/42939315/181011316-7096597d-8bc9-4138-b756-2a3e07b22394.png)
With the password Bigs3cRet
- If working on different branches using different underlying datamodels, it is probably easier to create docker containers for each data model. To do this change the name of the container in the root project's package.json in the script "db-docker". You can change it be changing the parameter after ```--name``` (maybe change it to something similar to the name of the branch to make it easier to keep track of), and then run ```npm run db-create```. This will create based on the current branch's manifest. Then just stop and start each container when switching between working with different data models. This will spare you from recreating the database every time. Be aware that
- For adding custom components write them as TypeScript or JavaScript in the web application project's components/CustomControls folder. Then reference the affected entity in manifest using ```"control": "<NameOfControl>"```, and export and reference in components/CustomControls/index.ts. ... ToDo more explaination ...
- For adding plugins (operational logic running in the backend, e.g. filtering, serching, ommitting, automatic naming, etc.) ... ToDo explaination ...

## Theory
The project is inspired by the functionalities in Microsoft Dynamics, and uses frameworks React and NextJS.
### List of used technologies and frameworks
#### React Json form schema
https://react-jsonschema-form.readthedocs.io/en/latest/
#### React
https://reactjs.org/
#### NextJS
https://nextjs.org/
#### Fluent UI
https://developer.microsoft.com/en-us/fluentui#/
