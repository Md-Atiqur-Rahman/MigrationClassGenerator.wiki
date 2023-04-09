 - Before using this package you need to [Settings](/Md-Atiqur-Rahman/MigrationClassGenerator/wiki/1.-Settings)

### Add Package into Nuget Package Manager 

 - Now add your Package settings-->**Tools**>**Manager Nuget Manage for solution**>**Settings**> **Add button** >**Name** and **source** > **Update**
 
 - `Name : Migrate`
 - `Source: https://nuget.pkg.github.com/Md-Atiqur-Rahman/index.json`
 
 _Adding then  pop  up dialogue will come_

  - `userName - Md-Atiqur-Rahman`
  - `Password - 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`

   _or this shortcut help you must_

   - ` dotnet nuget add source https://nuget.pkg.github.com/Md-Atiqur-Rahman/index.json --name Migrate --username Md-Atiqur-Rahman --password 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`
  
_This is the format given below._

   - `dotnet nuget add source https://nuget.pkg.github.com/<USERNAME>/index.json --name <NAME> --username <USERNAME> --password <PAT>`
 
 _Note:_

 - `<USERNAME> is : Md-Atiqur-Rahman`
 - `<TOKEN> is : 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`
 - `<NAME> is AnyName`

### Add this code into csproj

    <ItemGroup>
        <DotNetCliToolReference Include="MigrationClassGenerator" Version="0.0.1" />
      </ItemGroup>


### Install Package

 - `dotnet restore`
 - `dotnet tool install --global MigrationClassGenerator`

  or 

 - `dotnet tool install -g MigrationClassGenerator --version 1.0.0`

 ### To get Final output

 - `migrate-mongo --create <classname>`

 ### Uninstall Pckage
 - `dotnet tool uninstall --global MigrationClassGenerator`
 



