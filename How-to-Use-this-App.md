
# Use this app as a global tool.

  ***Install global tool***

  - Find out where is your nupkg ,or to find your nupkg type this command
  - `dir` or `dir Foldername debug`

   **To install, Type this command**

   - `dotnet tool install --global --add-source ./nupkg MigrationClassGenerator`
or
   - `dotnet tool install --global --add-source ./bin/debug MigrationClassGenerator`
or
   - `dotnet tool install --global --add-source ./bin/Release MigrationClassGenerator`

***To get the final output as your own command***
   - `migrate-mongo --create <classname>`

 ***Uninstall global tool***

   - `dotnet tool uninstall --global MigrationClassGenerator`
  