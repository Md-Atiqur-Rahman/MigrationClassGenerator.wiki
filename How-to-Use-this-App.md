- Before doing this you need to [Settings](/Md-Atiqur-Rahman/MigrationClassGenerator/wiki/1.-Settings)

  ### Install global tool

  - Find out where is your nupkg ,or to find your nupkg type this command
  - `dir` or `dir Foldername debug`

   **To install, Type this command**

   - `dotnet tool install --global --add-source ./nupkg MigrationClassGenerator`
or
   - `dotnet tool install --global --add-source ./bin/debug MigrationClassGenerator`
or
   - `dotnet tool install --global --add-source ./bin/Release MigrationClassGenerator`

### To get the final output as your own command

   - `migrate-mongo --create <classname>`

 ### Uninstall global tool

   - `dotnet tool uninstall --global MigrationClassGenerator`
  
