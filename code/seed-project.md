# POS_exam_dotnet_seed: komplette Ordnerstruktur und alle Dateien

Das ist das exakte Prüfungsprojekt (Snapshot). So sieht der Seed aus, bevor du etwas schreibst. Baue genau in diese Struktur, behalte die vorhandenen Dateien, Namespaces und Signaturen, und ersetze den Demo-Code (Person/People, DemoService/DemosController) durch deine Lösung.

## Ordnerstruktur (ohne bin/obj/.vs)

```
POS_exam_dotnet_seed/
|-- .gitattributes
|-- .gitignore
|-- Directory.Build.props
|-- Directory.Packages.props
|-- POS_exam_dotnet_seed.slnx
|-- YOUR-CLASS_YOUR-NAME.txt
|-- YOUR-NAME-answers-to-theory-questions.adoc
|-- YOUR-NAME-answers-to-theory-questions.md
|-- cleanSolution.cmd
|-- nuget.config.nexus
|-- readme.adoc
|-- restore.cmd
|-- src/
|   |-- Aufgabe1_ORMapping/
|   |   |-- Aufgabe1_ORMapping.csproj
|   |   |-- Infrastructure/
|   |   |   `-- AppDbContext.cs
|   |   `-- Model/
|   |       |-- .gitkeep
|   |       `-- Entities.cs
|   |-- Aufgabe2_BusinessServices/
|   |   |-- Aufgabe2_BusinessServices.csproj
|   |   |-- Cmds/
|   |   |   `-- .gitkeep
|   |   |-- DTOs/
|   |   |   `-- .gitkeep
|   |   |-- Exceptions/
|   |   |   `-- .gitkeep
|   |   |-- Model/
|   |   |   `-- .gitkeep
|   |   `-- Services/
|   |       `-- .gitkeep
|   |-- Aufgabe3_RestfulApi/
|   |   |-- Aufgabe3_RestfulApi.csproj
|   |   |-- Aufgabe3_RestfulApi.http
|   |   |-- Controllers/
|   |   |   |-- .gitkeep
|   |   |   `-- DemosController.cs
|   |   |-- Program.cs
|   |   |-- Properties/
|   |   |   `-- launchSettings.json
|   |   |-- Services/
|   |   |   |-- .gitkeep
|   |   |   `-- DemoService.cs
|   |   |-- appsettings.Development.json
|   |   `-- appsettings.json
|   `-- SPG_Helper/
|       |-- SPG_Helper.csproj
|       `-- SpgHelperRequestExtensions.cs
|-- startSolution.cmd
|-- tests/
|   |-- Aufgabe1_ORMapping.Test/
|   |   |-- Aufgabe1Test.cs
|   |   |-- Aufgabe1_ORMapping.Test.csproj
|   |   `-- GlobalUsings.cs
|   |-- Aufgabe2_BusinessServices.Test/
|   |   |-- Aufgabe2_BusinessServices.Test.csproj
|   |   |-- Services/
|   |   |   `-- .gitkeep
|   |   `-- UnitTest1.cs
|   `-- Aufgabe3_RestfulApi.Test/
|       |-- Aufgabe3Tests.cs
|       |-- Aufgabe3_RestfulApi.Test.csproj
|       `-- TestWebApplicationFactory.cs
`-- zip-exclude.lst
```

Leere Ordner mit `.gitkeep` zeigen, wohin welche Dateien gehoeren: z.B. Model/, Cmds/, DTOs/, Exceptions/, Services/ in Aufgabe2; Controllers/, Services/ in Aufgabe3.

## Dateien

### Directory.Build.props

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

### Directory.Packages.props

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Bogus" Version="35.6.5" />
    <PackageVersion Include="FluentValidation" Version="12.2.0" />
    <PackageVersion Include="FluentValidation.DependencyInjectionExtensions" Version="12.2.0" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.14" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Tools" Version="10.0.14" />
    <PackageVersion Include="Swashbuckle.AspNetCore" Version="10.3.1" />
    <PackageVersion Include="Microsoft.AspNetCore.OpenApi" Version="10.0.14" />
    <PackageVersion Include="Scalar.AspNetCore" Version="2.19.0" />
    <!-- Testing stuff -->
    <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="18.11.0" />
    <PackageVersion Include="xunit.v3" Version="4.0.3" />
    <PackageVersion Include="Shouldly" Version="4.3.0" />
    <PackageVersion Include="xunit.runner.visualstudio" Version="4.0.1" />
    <PackageVersion Include="coverlet.collector" Version="10.1.0" />
    <PackageVersion Include="NSubstitute" Version="6.2.0" />
    <PackageVersion Include="MockQueryable.NSubstitute" Version="8.0.1" />
    <PackageVersion Include="Microsoft.Extensions.TimeProvider.Testing" Version="10.4.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.14" />
  </ItemGroup>
</Project>
```

### POS_exam_dotnet_seed.slnx

```xml
<Solution>
  <Configurations>
    <Platform Name="Any CPU" />
    <Platform Name="x64" />
    <Platform Name="x86" />
    <Platform Name="arch64" />
  </Configurations>
  <Folder Name="/src/">
    <Project Path="src/Aufgabe1_ORMapping/Aufgabe1_ORMapping.csproj" />
    <Project Path="src/Aufgabe2_BusinessServices/Aufgabe2_BusinessServices.csproj" />
    <Project Path="src/Aufgabe3_RestfulApi/Aufgabe3_RestfulApi.csproj" />
    <Project Path="src/SPG_Helper/SPG_Helper.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Aufgabe1_ORMapping.Test/Aufgabe1_ORMapping.Test.csproj" />
    <Project Path="tests/Aufgabe2_BusinessServices.Test/Aufgabe2_BusinessServices.Test.csproj" />
    <Project Path="tests/Aufgabe3_RestfulApi.Test/Aufgabe3_RestfulApi.Test.csproj" />
  </Folder>
</Solution>
```

### YOUR-CLASS_YOUR-NAME.txt

```
Please rename accordingly and add any relevant notes, remarks here
```

### YOUR-NAME-answers-to-theory-questions.adoc

```text
= Your Course - Your Name

== Answer to theory questions 1: xxx

...

== Answer to theory questions 2: xxx

...

== Answer to theory questions 3: xxx

...
```

### YOUR-NAME-answers-to-theory-questions.md

```text
# Your Course - Your Name

## Answer to theory question 1: ...

...

## Answer to theory question 2: ...

...

## Answer to theory question 3: ...

...
```

### cleanSolution.cmd

```bat
@echo off
echo Loesche bin, obj, .vs und .vscode aus allen Ordnern...
rd /S /Q ".vs" > nul 2>&1
rd /S /Q ".vscode" > nul 2>&1
  
FOR /D /R %%d IN (*) DO (
  rd /S /Q "%%d\bin" > nul 2>&1
  rd /S /Q "%%d\obj" > nul 2>&1
  rd /S /Q "%%d\.vs" > nul 2>&1
  rd /S /Q "%%d\.vscode" > nul 2>&1
)
```

### nuget.config.nexus

```xml
<?xml version="1.0" encoding="utf-8"?>

<configuration>
    <packageSources>
        <clear />
        <add key="Nexus" value="https://artifactory.htl-wien5.schule/repository/nuget-group/index.json" />
    </packageSources>
</configuration>
```

### readme.adoc

```text

= POS Exams Seed Java

A seed project to be used for
POS examinations when using the **C#** and
**.NET** stack to implement the
solutions.


The exam project has multiple-parts (subprojects),
those starting with `Aufgabe` are meant for you to put
your solutions into. The parts are:

|===
| Subproject                      | Description
| `src/Aufgabe1_ORMapping`        | Put your **Aufgabe 1** solution here.
| `test/Aufgabe1_ORMapping`       | Put your **Aufgabe 1** tests here.
| `src/Aufgabe2_BusinessService`  | Put your **Aufgabe 2** solution here.
| `test/Aufgabe2_BusinessService` | Put your **Aufgabe 2** tests here.
| `src/Aufgabe3_RestfulApi`       | Put your **Aufgabe 3** solution here.
| `test/Aufgabe3_RestfulApi`      | Put your **Aufgabe 3** tests here.
| `src/SPG_Helper`                | **ingore**
|===

## First Step!

Rename file `YOUR-CLASS_YOUR-NAME.txt` with your class and name!

## Theory Questions

Rename and use `YOUR-NAME-answers-to-theory-questions.adoc`
or `YOUR-NAME-answers-to-theory-questions.md` to hand-in/write
your answers for theory questions.


## Part 1 / Aufgabe 1

Is about implementing a class model which is mapped into a relational database.

[frame=none]
|===
| Directory  | link:src/Aufgabe1_ORMapping[src/Aufgabe1_ORMapping]
| Project definition  | link:src/Aufgabe1_ORMapping/Aufgabe1_ORMapping.csproj[src/Aufgabe1_ORMapping/Aufgabe1_ORMapping.csproj]
| Project namespace  | `Aufgabe1_ORMapping`
| Test project  | link:tests/Aufgabe1_ORMapping.Test[tests/Aufgabe1_ORMapping.Test]
| Test project definition  | link:tests/Aufgabe1_ORMapping.Test/Aufgabe1_ORMapping.Test.csproj[tests/Aufgabe1_ORMapping.Test/Aufgabe1_ORMapping.Test.csproj]
| Test namespace  | `Aufgabe1_ORMapping.Test`
|===


Mind the resulting database model.

Implement tests to ensure your solution is correct and works.


## Part 2 / Aufgabe 2

Is about implementing some business logic calculations using mostly C# language features.

[frame=none]
|===
| Directory  | link:src/Aufgabe2_BusinessService[src/Aufgabe2_BusinessService]
| Project definition  | link:src/Aufgabe2_BusinessService/Aufgabe2_BusinessService.csproj[src/Aufgabe2_BusinessService/Aufgabe2_BusinessService.csproj]
| Project namespace  | `Aufgabe2_BusinessService`
| Test project  | link:tests/Aufgabe2_BusinessService.Test[tests/Aufgabe2_BusinessService.Test]
| Test project definition  | link:tests/Aufgabe2_BusinessService.Test/Aufgabe2_BusinessService.Test.csproj[tests/Aufgabe2_BusinessService.Test/Aufgabe2_BusinessService.Test.csproj]
| Test namespace  | `Aufgabe2_BusinessService.Test`
|===

No persistence and no frontend needs to be implemented.

Generate the required test data inside your tests.


## Part 3 / Aufgabe 3

A RESTful API implementation. Showcase your skills in implementing and testing a RESTful API.

[frame=none]
|===
| Directory  | link:src/Aufgabe3_RestfulApi[src/Aufgabe3_RestfulApi]
| Project definition  | link:src/Aufgabe3_RestfulApi/Aufgabe3_RestfulApi.csproj[src/Aufgabe3_RestfulApi/Aufgabe3_RestfulApi.csproj]
| Project namespace  | `Aufgabe3_RestfulApi`
| Test project  | link:tests/Aufgabe3_RestfulApi.Test[tests/Aufgabe3_RestfulApi.Test]
| Test project definition  | link:tests/Aufgabe3_RestfulApi.Test/Aufgabe3_RestfulApi.Test.csproj[tests/Aufgabe3_RestfulApi.Test/Aufgabe3_RestfulApi.Test.csproj]
| Test namespace  | `Aufgabe3_RestfulApi.Test`
|===

No persistence implementation is expected.

Generate the required test data inside your tests.


## Good luck!
```

### restore.cmd

```bat
@echo off
dotnet restore --no-cache
IF ERRORLEVEL 1 GOTO error
IF EXIST nuget.config.intern (
    ren nuget.config.intern nuget.config
)
dotnet restore --no-cache
IF ERRORLEVEL 1 GOTO error
dotnet build
IF ERRORLEVEL 1 GOTO error

GOTO end

:error
        echo ❌ Restore fehlgeschlagen. Abbruch.
pause
:end
```

### src/Aufgabe1_ORMapping/Aufgabe1_ORMapping.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
		<BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\src\Aufgabe1</BaseOutputPath>
	</PropertyGroup>

	<ItemGroup>
    <PackageReference Include="Bogus" />
    <PackageReference Include="FluentValidation.DependencyInjectionExtensions" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
  </ItemGroup>

</Project>
```

### src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs

```csharp
using Aufgabe1_ORMapping.Model;
using Bogus;
using Bogus.DataSets;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Query.Internal;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Aufgabe1_ORMapping.Infrastructure;


public class AppDbContext : DbContext {
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    // Todo: only for demonstration, should be replaced!
    public DbSet<Model.Person> People => Set<Model.Person>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        //modelBuilder.Entity<Person>()...

        base.OnModelCreating(modelBuilder);
    }

    // Todo: implement queries
}
```

### src/Aufgabe1_ORMapping/Model/Entities.cs

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace Aufgabe1_ORMapping.Model;

// Todo: Entity Person only for demonstration, should be replaced with actual entities!
public class Person {
    public int Id { get; set; }
    public string? Name { get; set; }
}
```

### src/Aufgabe2_BusinessServices/Aufgabe2_BusinessServices.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
        <BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\src\Aufgabe2_BusinessServices</BaseOutputPath>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Bogus"/>
    </ItemGroup>

    <ItemGroup>
        <Folder Include="Cmds\"/>
        <Folder Include="DTOs\"/>
        <Folder Include="Exceptions\"/>
        <Folder Include="Model\"/>
        <Folder Include="Services\"/>
    </ItemGroup>

</Project>
```

### src/Aufgabe3_RestfulApi/Aufgabe3_RestfulApi.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

    <PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
        <BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\src\Aufgabe3_RestfulApi</BaseOutputPath>
    </PropertyGroup>

    <ItemGroup>
		<PackageReference Include="Bogus" />
		<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" />
		<PackageReference Include="Microsoft.EntityFrameworkCore.Tools">
			<PrivateAssets>all</PrivateAssets>
			<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
		</PackageReference>
		<PackageReference Include="Microsoft.AspNetCore.OpenApi" />
		<PackageReference Include="Swashbuckle.AspNetCore" />
		<PackageReference Include="FluentValidation" />
		<PackageReference Include="FluentValidation.DependencyInjectionExtensions" />
		<PackageReference Include="Scalar.AspNetCore" />
	</ItemGroup>



</Project>
```

### src/Aufgabe3_RestfulApi/Aufgabe3_RestfulApi.http

```http
@Aufgabe3_RestfulApi_HostAddress = http://localhost:5278

GET {{Aufgabe3_RestfulApi_HostAddress}}/api/demos/
Accept: application/json

###
```

### src/Aufgabe3_RestfulApi/Controllers/DemosController.cs

```csharp
using Aufgabe3_RestfulApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace Aufgabe4_RestfulApi.Controllers;


// Todo: Only for demonstration, should be replaced with actual controller!
[Route("api/[controller]")]
[ApiController]
public class DemosController(IDemoService service) : ControllerBase {
    [HttpGet]
    public ActionResult<List<string>> GetAllValues()
    {
        return Ok(service.GetAll());
    }
}
```

### src/Aufgabe3_RestfulApi/Program.cs

```csharp

using Aufgabe3_RestfulApi.Services;
using FluentValidation;

namespace Aufgabe3_RestfulApi;

public class Program {
    public static void Main(string[] args)
    {
        // STEP 1: Configuring ASP.NET Core Services
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddEndpointsApiExplorer();
        builder.Services.AddSwaggerGen();

        // (A) No controllers are needed for this task, but if you want to use them, just uncomment the line below.
        builder.Services.AddControllers(); // Uncomment for controllers

        builder.Services.AddValidation();
        builder.Services.AddScoped<IDemoService, DemoService>();

        // STEP 2: Configuring ASP.NET Core request pipeline
        var app = builder.Build();
        if (app.Environment.IsDevelopment() || app.Environment.IsEnvironment("Testing"))
        {
            app.UseSwagger();
            app.UseSwaggerUI();
        }

        // Assign controllers to routes.
        // (A) No controllers are needed for this task, but if you want to use them, just uncomment the line below.
        app.MapControllers(); // Uncomment for controllers.


        // (B) Comment the code below if you want to use controllers instead of minimal APIs.
        //app.MapGet("/api/demos", (IDemoService service) =>
        //{
        //    return Results.Ok(service.GetAll());
        //});

        app.Run();
    }
}
```

### src/Aufgabe3_RestfulApi/Properties/launchSettings.json

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "http://localhost:5278",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### src/Aufgabe3_RestfulApi/Services/DemoService.cs

```csharp

namespace Aufgabe3_RestfulApi.Services;
// Todo: only for demonstration, should be replaced/removed!
public interface IDemoService {
    List<string> GetAll();

}

// Todo: only for demonstration, should be replaced/removed!
public class DemoService : IDemoService {
    public List<string> GetAll()
    {
        return ["Response", "from", "demo", "Aufgabe 3!"];
    }
}
```

### src/Aufgabe3_RestfulApi/appsettings.Development.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

### src/Aufgabe3_RestfulApi/appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

### src/SPG_Helper/SPG_Helper.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
		<BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\src\spg_helper</BaseOutputPath>
	</PropertyGroup>

</Project>
```

### src/SPG_Helper/SpgHelperRequestExtensions.cs

```csharp
// =================================================================================================
// Helperclass for integration tests with ASP.NET Core.
// =================================================================================================
using System.Text;
using System.Text.Json;

namespace SPG_Helper;

public static class SpgHelperRequestExtensions {
    private static readonly JsonSerializerOptions _jsonOptions = new()
    {
        PropertyNameCaseInsensitive = true
    };

    extension(HttpClient client) {
        /// <summary>
        /// Send a GET Request and return the deserialized response.
        /// Useful for strongly typed JSON data with DTOs.
        /// </summary>
        public async Task<(HttpResponseMessage, T?)> GetHttpContent<T>(string requestUrl) where T : class
        {
            var response = await client.GetAsync(requestUrl);
            if (!response.IsSuccessStatusCode) return (response, default);
            var dataString = await response.Content.ReadAsStringAsync();
            var data = JsonSerializer.Deserialize<T>(dataString, _jsonOptions);
            if (data is null) throw new Exception("Deserialization failed");
            return (response, data);
        }

        /// <summary>
        /// Send a GET Request and return the response as a JsonElement. Useful for dynamic JSON data without DTOs.
        /// </summary>
        /// <param name="requestUrl"></param>
        /// <returns></returns>
        public async Task<(HttpResponseMessage, JsonElement)> GetHttpContent(string requestUrl)
        {
            var response = await client.GetAsync(requestUrl);
            if (!response.IsSuccessStatusCode) return (response, new JsonElement());
            var dataString = await response.Content.ReadAsStringAsync();
            var data = JsonDocument.Parse(dataString);
            return (response, data.RootElement);
        }

        /// <summary>
        /// Send a POST Request with a strongly typed payload and return the deserialized response.
        /// </summary>
        public async Task<(HttpResponseMessage, JsonElement)> PostHttpContent<Tcmd>(string requestUrl, Tcmd payload) where Tcmd : class
        {
            var jsonBody = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
            var response = await client.PostAsync(requestUrl, jsonBody);
            var dataString = await response.Content.ReadAsStringAsync();
            if (string.IsNullOrEmpty(dataString)) return (response, new JsonElement());
            var data = JsonDocument.Parse(dataString);
            return (response, data.RootElement);
        }

        /// <summary>
        /// Send a PATCH Request with a strongly typed payload and return the deserialized response.
        /// </summary>
        public async Task<(HttpResponseMessage, JsonElement)> PatchHttpContent<Tcmd>(string requestUrl, Tcmd payload) where Tcmd : class
        {
            var jsonBody = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
            var response = await client.PatchAsync(requestUrl, jsonBody);
            var dataString = await response.Content.ReadAsStringAsync();
            if (string.IsNullOrEmpty(dataString)) return (response, new JsonElement());
            var data = JsonDocument.Parse(dataString);
            return (response, data.RootElement);
        }

        /// <summary>
        /// Send a PUT Request with a strongly typed payload and return the deserialized response.
        /// </summary>
        public async Task<(HttpResponseMessage, JsonElement)> PutHttpContent<Tcmd>(string requestUrl, Tcmd payload) where Tcmd : class
        {
            var jsonBody = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
            var response = await client.PutAsync(requestUrl, jsonBody);
            var dataString = await response.Content.ReadAsStringAsync();
            if (string.IsNullOrEmpty(dataString)) return (response, new JsonElement());
            var data = JsonDocument.Parse(dataString);
            return (response, data.RootElement);
        }

        /// <summary>
        /// Send a DELETE Request with a strongly typed payload and return the deserialized response.
        /// </summary>
        public async Task<(HttpResponseMessage, JsonElement)> DeleteHttpContent(string requestUrl)
        {
            var response = await client.DeleteAsync(requestUrl);
            var dataString = await response.Content.ReadAsStringAsync();
            if (string.IsNullOrEmpty(dataString)) return (response, new JsonElement());
            var data = JsonDocument.Parse(dataString);
            return (response, data.RootElement);
        }
        /// <summary>
        /// Liest einen rfc problem detail aus. Dieser kann aus 2 Arten bestehen:
        /// { "detail": "Error message" } bei Servicefehlern
        /// { "errors": "MyProperty": ["Validation message" ] } bei Validierungsfehlern
        /// </summary>
        /// <param name="content"></param>
        /// <returns></returns>
        public bool ContentContainsErrorMessage(JsonElement content, string message) =>
            content.TryGetProperty("errors", out var errors)
            ? errors.EnumerateObject()
                .Any(obj => obj.Value.EnumerateArray()
                    .Any(item => item.GetString()?.Contains(message, StringComparison.OrdinalIgnoreCase) == true))
            : content.TryGetProperty("detail", out var detail)
                ? detail.GetString()?.Contains(message, StringComparison.OrdinalIgnoreCase) == true
                : false;

    }
}
```

### startSolution.cmd

```bat
@echo off
call restore.cmd
IF ERRORLEVEL 1 GOTO error
start POS_exam_dotnet_seed.slnx
GOTO end

:error
pause
:end
```

### tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs

```csharp
using Aufgabe1_ORMapping.Infrastructure;
using Microsoft.EntityFrameworkCore;

namespace Aufgabe1_ORMapping.Test;

[CollectionDefinition("Sequential")]
public class SequentialCollection {
    // Intentionally empty. Using a fixture type is optional here.
    // The presence of this definition allows using [Collection("Sequential")] on test classes.
}

// Tests within the same collection never run in parallel!
[Collection("Sequential")]
public class Aufgabe1Test
{
    private readonly ITestOutputHelper output;

    public Aufgabe1Test(ITestOutputHelper output)
    {
        this.output = output;
    }

    private AppDbContext GetEmptyDbContext()
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlite(@"Data Source=app.db")
            .LogTo(output.WriteLine)
            .EnableSensitiveDataLogging()
            .EnableDetailedErrors()
            .Options;

        var db = new AppDbContext(options);
        db.Database.EnsureDeleted();
        db.Database.EnsureCreated();
        return db;
    }

    [Fact]
    public void CreateDatabaseTest()
    {
        using var db = GetEmptyDbContext();
    }
}
```

### tests/Aufgabe1_ORMapping.Test/Aufgabe1_ORMapping.Test.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <IsPackable>false</IsPackable>
        <IsTestProject>true</IsTestProject>
    </PropertyGroup>

	<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
		<BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\tests\Aufgabe1_ORMapping.Test</BaseOutputPath>
	</PropertyGroup>
    
    <ItemGroup>
        <PackageReference Include="Bogus" />
        <PackageReference Include="Microsoft.NET.Test.Sdk"/>
        <PackageReference Include="NSubstitute"/>
        <PackageReference Include="xunit.v3"/>
        <PackageReference Include="xunit.runner.visualstudio">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
        <PackageReference Include="coverlet.collector">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
    </ItemGroup>

    <ItemGroup>
        <Using Include="Xunit"/>
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\..\src\Aufgabe1_ORMapping\Aufgabe1_ORMapping.csproj"/>
    </ItemGroup>

</Project>
```

### tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs

```csharp
global using Xunit;
```

### tests/Aufgabe2_BusinessServices.Test/Aufgabe2_BusinessServices.Test.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <IsPackable>false</IsPackable>
        <IsTestProject>true</IsTestProject>
    </PropertyGroup>

	<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
		<BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\tests\Aufgabe2_BusinessServices.Test</BaseOutputPath>
	</PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.NET.Test.Sdk"/>
        <PackageReference Include="NSubstitute"/>
        <PackageReference Include="xunit.v3"/>
        <PackageReference Include="xunit.runner.visualstudio">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
        <PackageReference Include="coverlet.collector">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
    </ItemGroup>

    <ItemGroup>
        <Using Include="Xunit"/>
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\..\src\Aufgabe2_BusinessServices\Aufgabe2_BusinessServices.csproj"/>
    </ItemGroup>

</Project>
```

### tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs

```csharp
namespace Aufgabe2_BusinessServices.Test;

public class UnitTest1
{
    [Fact]
    public void Test1()
    {

    }
}
```

### tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs

```csharp
using Aufgabe3_RestfulApi;
using NSubstitute;
using SPG_Helper;
using System.Net;
using System.Text.Json;

namespace Aufgabe3_RestfulApi.Test;

[CollectionDefinition("Sequential")]
public class SequentialCollection {
    // Intentionally empty. Using a fixture type is optional here.
    // The presence of this definition allows using [Collection("Sequential")] on test classes.
}

[Collection("Sequential")]
public class Aufgabe3Tests : IDisposable {
    private readonly TestWebApplicationFactory _factory;

    public Aufgabe3Tests()
    {
        _factory = new TestWebApplicationFactory();
    }

    public void Dispose()
    {
        _factory?.Dispose();
    }


    [Fact]
    public async Task Get_ReturnsAll()
    {
        List<string> data = ["Test", "Aufgabe3"];
        _factory.DemoServiceMock.GetAll().Returns(data);

        // Act
        using HttpClient client = _factory.Client;
        var (status, result) = await client.GetHttpContent<string[]>("/api/demos");

        // Assert
        Assert.Equal(HttpStatusCode.OK, status.StatusCode);
    }
}
```

### tests/Aufgabe3_RestfulApi.Test/Aufgabe3_RestfulApi.Test.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <IsPackable>false</IsPackable>
        <IsTestProject>true</IsTestProject>
    </PropertyGroup>

	<PropertyGroup Condition="$([MSBuild]::IsOSPlatform('Windows'))">
		<BaseOutputPath>C:\Scratch\POS_exam_dotnet_seed\tests\Aufgabe3_RestfulApi.Test</BaseOutputPath>
	</PropertyGroup>
	
    <ItemGroup>
        <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
        <PackageReference Include="Microsoft.NET.Test.Sdk" />
        <PackageReference Include="NSubstitute" />
        <PackageReference Include="xunit.v3" />
        <PackageReference Include="xunit.runner.visualstudio">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
        <PackageReference Include="coverlet.collector">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
    </ItemGroup>

    <ItemGroup>
        <Using Include="Xunit" />
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\..\src\Aufgabe3_RestfulApi\Aufgabe3_RestfulApi.csproj" />
        <ProjectReference Include="..\..\src\SPG_Helper\SPG_Helper.csproj" />
    </ItemGroup>

</Project>
```

### tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs

```csharp
using Aufgabe3_RestfulApi.Services;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using NSubstitute;
using System;
using System.Collections.Generic;
using System.Net;
using System.Text;
using System.Text.Json;

namespace Aufgabe3_RestfulApi.Test;


public class TestWebApplicationFactory : WebApplicationFactory<Program> {
    

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // remove service
            var descriptor = services.First(d => d.ServiceType == typeof(IDemoService));
            services.Remove(descriptor);
            // Add service mock
            services.AddSingleton(DemoServiceMock);

        });
        builder.UseEnvironment("Testing");
    }

    public HttpClient Client => CreateClient();

    // Expose the mock so tests can configure it
    public IDemoService DemoServiceMock { get; private set; } = Substitute.For<IDemoService>();
}
```

### zip-exclude.lst

```
artifacts/
artifacts/**
**/C\:/**
**/C\:/
**/bin/**
**/obj/**
**/bin
**/obj
.idea/
.idea/**
.git/
.git/**
.github/
.github/**
zip-exclude.lst
POS_exam_dotnet_seed-to-zip.sh
POS_exam_dotnet_seed-to-zip.ps1
nuget.config.intern
```

