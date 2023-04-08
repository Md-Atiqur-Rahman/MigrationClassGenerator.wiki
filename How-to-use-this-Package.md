

### To Download this Package
- Now add your Package settings-->**Tools**>**Manager Nuget Manage for solution**>**Settings**> **Add button** >**Name** and **source** > **Update**
 
 - `Name : Migrate`
 - `Source: https://nuget.pkg.github.com/<USERNAME>/index.json`

 ***Adding then  pop  up dialogue will come***
  - `userName - <USERNAME>`
  - `Password - <TOKEN>`

   or this shortcut help you 

 ` - dotnet nuget add source https://nuget.pkg.github.com/<USERNAME>/index.json --name <NAME> --username <USERNAME> --password <PAT>`
 
### Add this code into csproj

    <ItemGroup>
        <DotNetCliToolReference Include="MigrationClassGenerator" Version="0.0.1" />
      </ItemGroup>


### Then

 - `dotnet restore`
 - `dotnet tool install --global MigrationClassGenerator`

  or 

 - `dotnet tool install -g MigrationClassGenerator --version 1.0.0`

 ### Finally

 - `migrate-mongo --create <classname>`

 ### Uninstall
 - `dotnet tool uninstall --global MigrationClassGenerator`
 



