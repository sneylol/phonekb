# Prüfungs-Seed: Aufbau, Konventionen, Gerüste

Das Prüfungsprojekt `POS_exam_dotnet_seed` ist die Vorlage jeder Lösung. Die drei
Aufgaben-Projekte sind schon angelegt; Lösungen und Tests kommen in die vorhandenen
Ordner, sonst wird nichts umgebaut.

```
POS_exam_dotnet_seed/
  Directory.Build.props          net10.0, Nullable enable, ImplicitUsings enable
  Directory.Packages.props       zentrale Paketversionen (siehe unten)
  nuget.config.nexus
  src/Aufgabe1_ORMapping/        Model/  Infrastructure/AppDbContext.cs   (Demo Person/People ersetzen)
  src/Aufgabe2_BusinessServices/
  src/Aufgabe3_RestfulApi/       Program.cs, Controllers/ (Demo DemosController ersetzen), Services/
  src/SPG_Helper/                nicht ändern, nur benutzen
  tests/Aufgabe1_ORMapping.Test/ GlobalUsings.cs (global using Xunit), Aufgabe1Test.cs
  tests/Aufgabe2_BusinessServices.Test/
  tests/Aufgabe3_RestfulApi.Test/ TestWebApplicationFactory.cs, Aufgabe3Tests.cs
  YOUR-CLASS_YOUR-NAME.txt
  YOUR-NAME-answers-to-theory-questions.md   (Theoriefragen, umbenennen)
```

Vorhandene Pakete, nur diese verwenden (Versionen sind zentral gesetzt):
Microsoft.EntityFrameworkCore.Sqlite 10.0.14, Microsoft.EntityFrameworkCore.Tools,
FluentValidation 12.2.0, FluentValidation.DependencyInjectionExtensions,
Swashbuckle.AspNetCore, Microsoft.AspNetCore.OpenApi, Scalar.AspNetCore, Bogus,
Microsoft.NET.Test.Sdk, xunit.v3 4.0.3, xunit.runner.visualstudio, Shouldly 4.3.0,
coverlet.collector, NSubstitute 6.2.0, MockQueryable.NSubstitute,
Microsoft.Extensions.TimeProvider.Testing, Microsoft.AspNetCore.Mvc.Testing.

## Program.cs (Auszug, so bleibt es)

```csharp
using Aufgabe3_RestfulApi.Services;
using FluentValidation;

namespace Aufgabe3_RestfulApi;

public class Program {
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddEndpointsApiExplorer();
        builder.Services.AddSwaggerGen();
        builder.Services.AddControllers();
        builder.Services.AddValidation();
        builder.Services.AddScoped<IDemoService, DemoService>();   // eigenen Service hier registrieren

        var app = builder.Build();
        if (app.Environment.IsDevelopment() || app.Environment.IsEnvironment("Testing"))
        {
            app.UseSwagger();
            app.UseSwaggerUI();
        }
        app.MapControllers();
        app.Run();
    }
}
```

Minimal-APIs stehen als Kommentar darunter: für Controller `MapControllers()` benutzen,
die `app.MapGet(...)`-Zeilen auskommentiert lassen.

## TestWebApplicationFactory.cs (Muster)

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
            var descriptor = services.First(d => d.ServiceType == typeof(IDemoService));
            services.Remove(descriptor);
            services.AddSingleton(DemoServiceMock);
        });
        builder.UseEnvironment("Testing");
    }

    public HttpClient Client => CreateClient();
    public IDemoService DemoServiceMock { get; private set; } = Substitute.For<IDemoService>();
}
```

Beim Umbau auf einen anderen Service: `typeof(...)` **und** Mock-Property umbenennen, in
`Program.cs` die Registrierung ersetzen, den Demo-Test in `Aufgabe3Tests.cs` löschen.

## Aufgabe3Tests.cs (Muster mit SPG_Helper)

```csharp
using Aufgabe3_RestfulApi;
using NSubstitute;
using SPG_Helper;
using System.Net;
using System.Text.Json;

namespace Aufgabe3_RestfulApi.Test;

[CollectionDefinition("Sequential")]
public class SequentialCollection { }

[Collection("Sequential")]
public class Aufgabe3Tests : IDisposable {
    private readonly TestWebApplicationFactory _factory;
    public Aufgabe3Tests() { _factory = new TestWebApplicationFactory(); }
    public void Dispose() { _factory?.Dispose(); }

    [Fact]
    public async Task Get_ReturnsAll()
    {
        List<string> data = ["Test", "Aufgabe3"];
        _factory.DemoServiceMock.GetAll().Returns(data);

        using HttpClient client = _factory.Client;
        var (status, result) = await client.GetHttpContent<string[]>("/api/demos");

        status.StatusCode.ShouldBe(HttpStatusCode.OK);
        result.ShouldNotBeNull();
        result.ShouldBe(data);
    }
}
```

SPG_Helper-Erweiterungen: `GetHttpContent<T>`, `GetHttpContent`, `PostHttpContent<T>`,
`PatchHttpContent<T>`, `PutHttpContent<T>` (liefern Status und deserialisierten Inhalt),
dazu `DeleteAsync` direkt auf dem `HttpClient`.

## AppDbContext (Gerüst)

```csharp
using Aufgabe1_ORMapping.Model;
using Microsoft.EntityFrameworkCore;

namespace Aufgabe1_ORMapping.Infrastructure;

public class AppDbContext : DbContext {
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Person> People => Set<Person>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Entities konfigurieren
        base.OnModelCreating(modelBuilder);
    }
}
```

`using Bogus;` im Context macht `Database` mehrdeutig (CS0104) → weglassen.

## Aufgabe1Test.cs (Muster)

```csharp
[Collection("Sequential")]
public class Aufgabe1Test
{
    private readonly ITestOutputHelper output;
    public Aufgabe1Test(ITestOutputHelper output) { this.output = output; }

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
}
```

Tests einer Aufgabe laufen mit `dotnet run --project tests/<Projekt>`, nicht als einzelne Datei.

## Stil des Seeds

Datei-scoped Namespaces, 4 Leerzeichen, eine öffentliche Klasse je Datei, `var` für lokale
Variablen, Primary Constructors bei Controllern und Services
(`class XService(IY y) : IX`), Records für DTOs und Commands, `sealed` wo möglich.
Deutsche Kommentare nur wo sie erklären, keine XML-Doku überall.
