


# Settings
- Create a folder in your **C Drive**, Name this folder as **'MigrationClassGenerator'**
- In this folder, there will contain three text file.
  1. **destinationLocation.txt**
      - Where your class file will be created.
      - **Ex:** ''D:\EcoHubProcess-Backend\src\Modules\Migrations\Migrations\Domain\MigrationFiles\''
  2. **ProjectNameSpace.txt**
     - Where contains your project Namespace name.
     - **Ex:** Selise.Ecap.Business.Giraffe.Modules.Migrations.Domain.MigrationFiles
  3. **SampleClass.txt**
     - There is a class format , using this type your class will be created at destinationLocation.txt wise
     **Ex**: Here is your class template.

 ``` 
 using Selise.Ecap.Business.Giraffe.Modules.Migrations.Domain.Migrations;
using Selise.Ecap.Business.Giraffe.SharedKernel.Domain.GiraffeSecurityContextAggregate;
using Selise.Ecap.Infrastructure;

namespace {{ProjectName}};

    public class {{EntityName}} : IMigration
    {
    private readonly IGiraffeSecurityContext _giraffeSecurityContext;
    private readonly IEcapMongoDbDataContextProvider _ecapMongoDbDataContextProvider;

    public {{EntityName}}(
        IEcapMongoDbDataContextProvider ecapMongoDbDataContextProvider,
        IGiraffeSecurityContext giraffeSecurityContext)
    {
        _ecapMongoDbDataContextProvider = ecapMongoDbDataContextProvider;
        _giraffeSecurityContext = giraffeSecurityContext;
    }

    public string Migrationtype => typeof({{EntityName}}).Name.ToString();

    public async Task UpAsync()
    {
       var collection = _ecapMongoDbDataContextProvider
            .GetTenantDataContext(_giraffeSecurityContext.TenantId)
            .GetCollection<TestMigration>(typeof(TestMigration).Name + "s");

       await collection.InsertOneAsync(new TestMigration
        {
            Name = Migrationtype + "-Test1",
        });
    }
}
  ```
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
  