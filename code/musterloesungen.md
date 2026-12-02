# Musterlösungen (Stil-Vorlage)

Drei komplett geloeste Probe-PLUes. Das ist der Stil, in dem du schreiben sollst: Ordner- und Dateiaufteilung, Namensgebung, Konstruktor-Validierung, Value Objects als record, EF-Konfiguration (HasConversion ueber statische Helfer, PrimitiveCollection/OwnsMany), Service-Aufbau mit LINQ, Controller mit Statuscodes und FluentValidation, Testaufbau (TestWebApplicationFactory + NSubstitute, [Theory]/[InlineData], Shouldly). Mach es generell genau so. Wenn die aktuelle Aufgabe etwas Neues verlangt, loese es sinngemaess im selben Stil.

## Probe-PLÜ 1 — Loesung

Dateien:
```
src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs
src/Aufgabe1_ORMapping/Model/Dtos.cs
src/Aufgabe1_ORMapping/Model/Entities.cs
src/Aufgabe1_ORMapping/Model/Enums.cs
src/Aufgabe1_ORMapping/Model/RichTypes.cs
src/Aufgabe2_BusinessServices/Model/Dtos.cs
src/Aufgabe2_BusinessServices/Model/Entities.cs
src/Aufgabe2_BusinessServices/Model/Enums.cs
src/Aufgabe2_BusinessServices/Model/RichTypes.cs
src/Aufgabe2_BusinessServices/Services/CompensationService.cs
src/Aufgabe3_RestfulApi/Controllers/DemosController.cs
src/Aufgabe3_RestfulApi/Program.cs
src/Aufgabe3_RestfulApi/Services/DemoService.cs
src/SPG_Helper/SpgHelperRequestExtensions.cs
tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs
tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs
tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs
tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs
tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs
```

### Probe-PLÜ 1 · src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs

```csharp
using Aufgabe1_ORMapping.Model;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Query.Internal;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

namespace Aufgabe1_ORMapping.Infrastructure;

public class EMailConverter() : ValueConverter<EMail, string>(mail => mail.Value, s => EMail.StringToEmail(s));
public class SerialConverter() : ValueConverter<SerialNumber, string>(serial => serial.Value, s => new SerialNumber(s));

public class AppDbContext : DbContext {
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Site> Sites => Set<Site>();
    public DbSet<Station> Stations => Set<Station>();
    public DbSet<Component> Components => Set<Component>();
    public DbSet<ChargePoint> ChargePoints => Set<ChargePoint>();
    public DbSet<PaymentTerminal> PaymentTerminals => Set<PaymentTerminal>();
    public DbSet<Display> Displays => Set<Display>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<Site>().HasIndex(s => s.Code).IsUnique();
        modelBuilder.Entity<Station>().HasIndex(s => s.SerialNumber).IsUnique();
        modelBuilder.Entity<Site>().ComplexProperty<GeoPosition>(s => s.Position);
        modelBuilder.Entity<Station>().PrimitiveCollection(s => s.Contacts).ElementType().HasConversion<EMailConverter>();
        modelBuilder.Entity<Station>().Property(s => s.SerialNumber).HasConversion<SerialConverter>();
        modelBuilder.Entity<Display>().ComplexCollection(d => d.Messages, b => b.ToJson());
        modelBuilder.Entity<Station>().Property(s => s.Status)
            .HasConversion(c => StationStatusToChar(c), s => CharToStationStatus(s));
        modelBuilder.Entity<ChargePoint>().Property(s => s.PlugType)
            .HasConversion(c => PlugTypeToString(c), s => StringToPlugType(s));
    }
    
    private static char StationStatusToChar(StationStatus s)
    {
        
        
        if (s == StationStatus.ACTIVE)
            return 'A';
        if (s == StationStatus.MAINTENANCE)
            return 'M';
        if (s == StationStatus.DEFECT)
            return 'D';

        throw new ArgumentException("ungültiger Wert");
    }
    
    private static string PlugTypeToString(PlugType s)
    {
        
        
        if (s == PlugType.CCS)
            return "CCS";
        if (s == PlugType.CHADEMO)
            return "CHA";
        if (s == PlugType.TYPE2)
            return "T2";

        throw new ArgumentException("ungültiger Wert");
    }
    
    private static StationStatus CharToStationStatus(char c)
    {
        
        if (c == 'A')
            return StationStatus.ACTIVE;
        
        if (c == 'M')
            return StationStatus.MAINTENANCE;
        
        if (c == 'D')
            return StationStatus.DEFECT;

        throw new ArgumentException("ungültiger Wert");
    }
    
    private static PlugType StringToPlugType(string s)
    {
        
        if (s == "T2")
            return PlugType.TYPE2;
        
        if (s == "CCS")
            return PlugType.CCS;
        
        if (s == "CHA")
            return PlugType.CHADEMO;

        throw new ArgumentException("ungültiger Wert");
    }

    // Todo: implement queries

    public List<Station> FindStationsByStatus(StationStatus st)
    {
        return Stations.Where(s => s.Status == st).ToList<Station>();
    }

    public List<Station> FindStationsByPlugType(PlugType p)
    {
        return Stations.Where(s => s.Components.OfType<ChargePoint>().Any(c => c.PlugType == p)).ToList();
    }

    public List<StationInfo> Infos()
    {
        return Stations.Include(s => s.Components).AsEnumerable().Select(s => new StationInfo(s.SerialNumber.Value,
            s.Contacts.Select(c => c.Value).ToList(),
            s.Components.Select(c => new ComponentInfo(c.Name, c.GetType().Name, c.Firmware)).ToList())).ToList();
    }

    public List<string> Steckertypen()
    {
        return ChargePoints.GroupBy(c => c.PlugType).Select(c => new { PlugType = c.Key, Count = c.Count() })
            .AsEnumerable().Select(x => $"{x.PlugType}: {x.Count}").ToList();
    }

    public List<string> SumPowerPerSite()
    {
        return Sites
            .Include(s => s.Stations)
            .ThenInclude(st => st.Components)
            .AsEnumerable()
            .Select(s => $"{s.Name}: {s.Stations
                .SelectMany(st => st.Components)
                .OfType<ChargePoint>()
                .Sum(c => c.MaxPowerInKw)} kW")
            .ToList();
    }
}
```

### Probe-PLÜ 1 · src/Aufgabe1_ORMapping/Model/Dtos.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public record StationInfo(string SerialNumber, List<String> Contacts, List<ComponentInfo> Components);

public record ComponentInfo(string Name, string Type, string? Firmware);
```

### Probe-PLÜ 1 · src/Aufgabe1_ORMapping/Model/Entities.cs

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace Aufgabe1_ORMapping.Model;

public class Site {
    public int Id { get; set; }
    public string Code { get; set; }
    public string Name { get; set; }
    public GeoPosition Position { get; set; }
    public bool Open24h { get; set; } = true;
    public string? OperatorName { get; set; }
    public int? ParkingSpaces { get; set; }
    public List<Station> Stations { get; set; } = new();
    
    protected Site(){}

    public Site(string code, string name, GeoPosition position, string? operatorName= null,int? parkingSpaces = null, bool open24h = true)
    {
        Code = code;
        Name = name;
        Position = position;
        Open24h = open24h;
        OperatorName = operatorName;
        ParkingSpaces = parkingSpaces;
    }
}

public class Station {
    public int Id { get; set; }
    public SerialNumber SerialNumber { get; set; }
    public string? Manufacturer { get; set; }
    public DateOnly InstalledOn { get; set; }
    public StationStatus Status { get; set; }
    public List<EMail> Contacts { get; set; }
    public int GridPowerInKw { get; set; }
    public List<Component> Components { get; set; } = new();
    public Site Site { get; set; }
    
    protected Station(){}

    public Station(SerialNumber serialNumber, DateOnly installedOn, StationStatus status,
        List<EMail> contacts, int gridPowerInKw, string? manufacturer = null)
    {
        if (gridPowerInKw <= 0)
            throw new ArgumentException("muss positiv sein");

        SerialNumber = serialNumber;
        Manufacturer = manufacturer;
        InstalledOn = installedOn;
        Status = status;
        Contacts = contacts;
        GridPowerInKw = gridPowerInKw;
    }
}

public abstract class Component
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string? Firmware { get; set; }
    public Station Station { get; set; }

    protected Component(){}
    protected Component(string name, string? firmware = null)
    {
        Name = name;
        Firmware = firmware;
    }
}

public class ChargePoint : Component
{
    public PlugType PlugType { get; set; }
    public int MaxPowerInKw { get; set; }
    public PaymentTerminal? Terminal { get; set; }
    
    protected ChargePoint(){}

    public ChargePoint(string name, PlugType plugType, int maxPowerInKw,
        PaymentTerminal? terminal = null, string? firmware = null ) : base(name, firmware)
    {
        if (maxPowerInKw <= 0)
            throw new ArgumentException("muss positiv sein");

        PlugType = plugType;
        MaxPowerInKw = maxPowerInKw;
        Terminal = terminal;
    }
}

public class PaymentTerminal : Component
{
    public bool Contactless { get; set; }
    public List<ChargePoint> ChargePoints { get; set; } = new();
    
    protected PaymentTerminal(){}

    public PaymentTerminal(string name, bool contactless, string? firmware = null) : base(name, firmware)
    {
        Contactless = contactless;

    }
}

public record DisplayMessage(string Language, string Text, bool Active = true);

public class Display : Component
{
    public int SizeInInch { get; set; }
    public List<DisplayMessage> Messages { get; set; } = new();
    
    protected Display(){}

    public Display(string name, int sizeInInch, string? firmware = null) : base(name, firmware)
    {
        if (sizeInInch <= 0)
            throw new ArgumentException("muss positiv sein");

        SizeInInch = sizeInInch;
    }
}
```

### Probe-PLÜ 1 · src/Aufgabe1_ORMapping/Model/Enums.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public enum StationStatus
{
    ACTIVE,
    MAINTENANCE,
    DEFECT,
}

public enum PlugType
{
    TYPE2,
    CCS,
    CHADEMO
}
```

### Probe-PLÜ 1 · src/Aufgabe1_ORMapping/Model/RichTypes.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public record SerialNumber
{
    public string Value { get; }

    public SerialNumber(string value)
    {
        string[] parts = value.Split('-');
        
        foreach (var s in parts)
        {
            if (string.IsNullOrEmpty(s))
                throw new ArgumentException("null oder leerer string");
        }
        if (parts.Length != 2)
            throw new ArgumentException("mehrere Bindestriche nicht erlaubt");

        if (!parts[0].All(char.IsAsciiLetterUpper) || parts[0].Length != 2)
        {
            throw new ArgumentException("kleinbuchstabe oder zahl oder nicht 2 buchstaben");
        }

        if (!parts[1].All(char.IsAsciiDigit) || parts[1].Length != 6)
        {
            throw new ArgumentException("nichT nur zahlen oder nicht genau 6");
        }

        Value = value;
    }
}

public record EMail
{
    public string Value { get; }

    public EMail(string value)
    {
        var split = value.Split('@');
        if(split.Length != 2)
            throw new ArgumentException("mehrere @");
        
        if(split[0].Length < 1 || split[1].Length < 1)
            throw new ArgumentException("zu wenig");

        Value = value;
    }

    public static EMail StringToEmail(string s)
    {
        return new EMail(s);
    }
}

public record GeoPosition
{
    public double Latitude { get; private set; }
    public double Longitude { get; private set; }

    public GeoPosition(double latitude, double longitude)
    {
        if (latitude < -90 || latitude > 90)
        {
            throw new ArgumentException("out of range");
        }
        
        if (longitude < -180 || longitude > 180)
        {
            throw new ArgumentException("out of range");
        }

        Latitude = latitude;
        Longitude = longitude;
    }
}
```

### Probe-PLÜ 1 · src/Aufgabe2_BusinessServices/Model/Dtos.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public record CompensationClaim(
    Booking Booking,
    ClaimLevel Level,
    long DelayInMinutes,
    Money Compensation,     // was insgesamt zusteht
    Money PaidAmount,       // was schon ausbezahlt wurde
    Money OpenAmount);      // was noch offen ist

public record PassengerSummary(
    Passenger Passenger,
    Money OpenAmount);
```

### Probe-PLÜ 1 · src/Aufgabe2_BusinessServices/Model/Entities.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public class Flight
{
    public string FlightNumber { get; set; }
    public int DistanceInKm { get; set; }
    public DateTime ScheduledArrival { get; set; }
    public DateTime? ActualArrival { get; set; }

    public Flight(string flightNumber, int distanceInKm, DateTime scheduledArrival, DateTime? actualArrival = null)
    {
        FlightNumber = flightNumber;
        DistanceInKm = distanceInKm;
        ScheduledArrival = scheduledArrival;
        ActualArrival = actualArrival;
    }
}

public class Payout
    {
        public string PayoutNumber { get; set; }
        public DateTime PaidAt { get; set; }
        public Money Amount { get; set; }

        public Payout(string payoutNumber, DateTime paidAt, Money amount)
        {
            PayoutNumber = payoutNumber;
            PaidAt = paidAt;
            Amount = amount;
        }
    }

    public class Passenger
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public LoyaltyTier LoyaltyTier { get; set; }
        public List<Booking> Bookings { get; set; } = new();

        public Passenger(string firstName, string lastName, LoyaltyTier tier)
        {
            FirstName = firstName;
            LastName = lastName;
            LoyaltyTier = tier;
        }
    }

    public class Booking
    {
        public string BookingCode { get; set; }
        public Money TicketPrice { get; set; }
        public BookingStatus Status { get; set; }
        public Passenger Passenger { get; set; }
        public Flight Flight { get; set; }
        public List<Payout> Payouts { get; set; } = new();

        public Booking(string bookingCode, Money ticketPrice, BookingStatus status, Passenger passenger, Flight flight)
        {
            BookingCode = bookingCode;
            TicketPrice = ticketPrice;
            Status = status;
            Passenger = passenger;
            Flight = flight;
            Passenger.Bookings.Add(this);
        }
    }
    
    
```

### Probe-PLÜ 1 · src/Aufgabe2_BusinessServices/Model/Enums.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public enum LoyaltyTier
{
    STANDARD,
    SILVER,
    GOLD
}

public enum BookingStatus
{
    CONFIRMED,
    CANCELLED,
    NO_SHOW,
    IN_COURT
}

public enum ClaimLevel
{
    VOUCHER,
    PARTIAL_REFUND,
    FULL_REFUND
}
```

### Probe-PLÜ 1 · src/Aufgabe2_BusinessServices/Model/RichTypes.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public record Money(long AmountInCencts, string CurrencyCode);
```

### Probe-PLÜ 1 · src/Aufgabe2_BusinessServices/Services/CompensationService.cs

```csharp
using System.Security.Claims;
using Aufgabe2_BusinessServices.Model;

namespace Aufgabe2_BusinessServices.Services;

public class CompensationService
{
    private readonly List<Booking> _bookings;
    
    public CompensationService(List<Booking> bookings)
    {
        _bookings = bookings;
    }

    public List<CompensationClaim> getOpenClaims(DateOnly referenceDate)
    {
        return _bookings.Where(b => b.Status == BookingStatus.CONFIRMED && b.Flight.ActualArrival != null &&
                             new DateOnly(b.Flight.ScheduledArrival.Year, b.Flight.ScheduledArrival.Month,
                                 b.Flight.ScheduledArrival.Day) <= referenceDate &&
                             referenceDate <= DateOnly.FromDateTime(b.Flight.ScheduledArrival).AddYears(3))
            .Select(b => getEverything(b)).Where(s => s != null).ToList();
    }

    public CompensationClaim? getEverything(Booking b)
    {
        ClaimLevel? l = null;
        // ... deine if-Blöcke bleiben genau gleichs
        var verspaetung = b.Flight.ActualArrival.Value.Subtract(b.Flight.ScheduledArrival);
        if (b.Passenger.LoyaltyTier == LoyaltyTier.STANDARD)
        {
            if (verspaetung.TotalMinutes >= 180 && verspaetung.TotalMinutes < 300)
            {
                l = ClaimLevel.VOUCHER;
            }
            if (verspaetung.TotalMinutes >= 300 && verspaetung.TotalMinutes < 480)
            {
                l = ClaimLevel.PARTIAL_REFUND;
            }
            if (verspaetung.TotalMinutes >= 480)
            {
                l = ClaimLevel.FULL_REFUND;
            }
        }
        
        if (b.Passenger.LoyaltyTier == LoyaltyTier.SILVER)
        {
            if (verspaetung.TotalMinutes >= 150 && verspaetung.TotalMinutes < 270)
            {
                l = ClaimLevel.VOUCHER;
            }
            if (verspaetung.TotalMinutes >= 270 && verspaetung.TotalMinutes < 420)
            {
                l = ClaimLevel.PARTIAL_REFUND;
            }
            if (verspaetung.TotalMinutes >= 420)
            {
                l = ClaimLevel.FULL_REFUND;
            }
        }
        
        if (b.Passenger.LoyaltyTier == LoyaltyTier.GOLD)
        {
            if (verspaetung.TotalMinutes >= 120 && verspaetung.TotalMinutes < 240)
            {
                l = ClaimLevel.VOUCHER;
            }
            if (verspaetung.TotalMinutes >= 240 && verspaetung.TotalMinutes < 360)
            {
                l = ClaimLevel.PARTIAL_REFUND;
            }
            if (verspaetung.TotalMinutes >= 360)
            {
                l = ClaimLevel.FULL_REFUND;
            }
        }

        if (l == null)
        {
            return null;
        }

        decimal rate = 0.25m;
        if (l == ClaimLevel.PARTIAL_REFUND)
            rate = 0.5m;
        
        if (l == ClaimLevel.FULL_REFUND)
            rate = 1m;
        
        long cents = (long)Math.Round(b.TicketPrice.AmountInCencts * rate, MidpointRounding.AwayFromZero);

        if (b.Flight.DistanceInKm > 3500)
            cents += 5000;

        if (b.Payouts.Any(p => p.Amount.CurrencyCode != b.TicketPrice.CurrencyCode))
        {
            throw new ArgumentException("unterschiedliche währungen");
        }

        var payouts = b.Payouts.Sum(p => p.Amount.AmountInCencts);
        if (payouts >= cents)
        {
            return null;
        }

        var open = cents - payouts;

        return new CompensationClaim(b, l.Value, (long)verspaetung.TotalMinutes, new Money(cents, b.TicketPrice.CurrencyCode),
            new Money(payouts, b.TicketPrice.CurrencyCode), new Money(open, b.TicketPrice.CurrencyCode));

    }
    
    public List<PassengerSummary> getOpenAmountPerPassenger(DateOnly referenceDate)
    {
        var list = getOpenClaims(referenceDate);
        
        return list
            .GroupBy(l => l.Booking.Passenger)
            .Select(g => new
            {
                Passenger = g.Key,
                OpenAmount = new Money(g.Sum(c => c.OpenAmount.AmountInCencts), g.First().OpenAmount.CurrencyCode)
            })
            .OrderByDescending(x => x.OpenAmount.AmountInCencts)
            .Select(x => new PassengerSummary(x.Passenger, x.OpenAmount))
            .ToList();
        
    }
}
```

### Probe-PLÜ 1 · src/Aufgabe3_RestfulApi/Controllers/DemosController.cs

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

### Probe-PLÜ 1 · src/Aufgabe3_RestfulApi/Program.cs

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

### Probe-PLÜ 1 · src/Aufgabe3_RestfulApi/Services/DemoService.cs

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

### Probe-PLÜ 1 · src/SPG_Helper/SpgHelperRequestExtensions.cs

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

### Probe-PLÜ 1 · tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs

```csharp
using Aufgabe1_ORMapping.Infrastructure;
using Aufgabe1_ORMapping.Model;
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
    
    private AppDbContext GetSeededDbContext()
    {
        var db = GetEmptyDbContext();

        var terminal = new PaymentTerminal("Terminal", true);
        var display = new Display("Display", 7);
        display.Messages.Add(new DisplayMessage("de", "Hallo"));

        var station1 = new Station(new SerialNumber("AT-000001"), new DateOnly(2026, 1, 1),
            StationStatus.ACTIVE, [new EMail("a@b.at")], 50);
        station1.Components.Add(terminal);
        station1.Components.Add(display);
        station1.Components.Add(new ChargePoint("CP1", PlugType.CCS, 150, terminal));

        var station2 = new Station(new SerialNumber("AT-000002"), new DateOnly(2026, 1, 1),
            StationStatus.DEFECT, [], 50);
        station2.Components.Add(new ChargePoint("CP2", PlugType.TYPE2, 22));

        var site = new Site("W1", "Wien Mitte", new GeoPosition(48.2, 16.37));
        site.Stations.Add(station1);
        site.Stations.Add(station2);

        db.Sites.Add(site);
        db.SaveChanges();
        db.ChangeTracker.Clear();
        return db;
    }

    [Fact]
    public void CreateDatabaseTest()
    {
        using var db = GetEmptyDbContext();
    }

    // --- Speichern, Laden, Verbindungen ---

    [Fact]
    public void SaveAndLoadAll()
    {
        using var db = GetSeededDbContext();

        var site = db.Sites.Include(s => s.Stations).ThenInclude(s => s.Components).Single();
        var station = site.Stations.Single(s => s.SerialNumber.Value == "AT-000001");
        var chargePoint = station.Components.OfType<ChargePoint>().Single();
        var terminal = station.Components.OfType<PaymentTerminal>().Single();
        var display = station.Components.OfType<Display>().Single();

        // Werte
        Assert.Equal("W1", site.Code);
        Assert.Equal(new GeoPosition(48.2, 16.37), site.Position);
        Assert.True(site.Open24h);
        Assert.Null(site.OperatorName);
        Assert.Equal(StationStatus.ACTIVE, station.Status);
        Assert.Equal("a@b.at", station.Contacts.Single().Value);
        Assert.Equal(PlugType.CCS, chargePoint.PlugType);
        Assert.True(terminal.Contactless);
        Assert.Equal(new DisplayMessage("de", "Hallo"), display.Messages.Single());

        // Verbindungen in beide Richtungen
        Assert.Equal(2, site.Stations.Count);
        Assert.Same(site, station.Site);
        Assert.Equal(3, station.Components.Count);
        Assert.Same(station, chargePoint.Station);
        Assert.Same(terminal, chargePoint.Terminal);
        Assert.Same(chargePoint, terminal.ChargePoints.Single());
    }

    [Fact]
    public void SiteCodeIsUnique()
    {
        using var db = GetSeededDbContext();

        db.Sites.Add(new Site("W1", "Graz Nord", new GeoPosition(47, 15)));

        Assert.Throws<DbUpdateException>(() => db.SaveChanges());
    }

    // --- Validierung ---

    [Theory]
    [InlineData("at-004711")]
    [InlineData("AT004711")]
    [InlineData("AT-00471")]
    [InlineData("")]
    public void InvalidSerialNumber(string value)
    {
        Assert.Throws<ArgumentException>(() => new SerialNumber(value));
    }

    [Theory]
    [InlineData("abc")]
    [InlineData("@x.at")]
    [InlineData("a@b@c")]
    public void InvalidEMail(string value)
    {
        Assert.Throws<ArgumentException>(() => new EMail(value));
    }

    [Theory]
    [InlineData(90.1, 0)]
    [InlineData(0, -180.1)]
    public void InvalidGeoPosition(double latitude, double longitude)
    {
        Assert.Throws<ArgumentException>(() => new GeoPosition(latitude, longitude));
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    public void ValuesMustBePositive(int value)
    {
        Assert.Throws<ArgumentException>(() => new ChargePoint("CP", PlugType.CCS, value));
        Assert.Throws<ArgumentException>(() => new Display("Display", value));
        Assert.Throws<ArgumentException>(() => new Station(new SerialNumber("AT-000003"),
            new DateOnly(2026, 1, 1), StationStatus.ACTIVE, [], value));
    }

    // --- Abfragen ---

    [Fact]
    public void FindStationsByStatusTest()
    {
        using var db = GetSeededDbContext();

        var station = Assert.Single(db.FindStationsByStatus(StationStatus.DEFECT));
        Assert.Equal("AT-000002", station.SerialNumber.Value);
        Assert.Empty(db.FindStationsByStatus(StationStatus.MAINTENANCE));
    }

    [Fact]
    public void FindStationsByPlugTypeTest()
    {
        using var db = GetSeededDbContext();

        var station = Assert.Single(db.FindStationsByPlugType(PlugType.CCS));
        Assert.Equal("AT-000001", station.SerialNumber.Value);
        Assert.Empty(db.FindStationsByPlugType(PlugType.CHADEMO));
    }

    [Fact]
    public void InfosTest()
    {
        using var db = GetSeededDbContext();

        var infos = db.Infos();

        Assert.Equal(2, infos.Count);
        var info = infos.Single(i => i.SerialNumber == "AT-000001");
        Assert.Equal("a@b.at", Assert.Single(info.Contacts));
        Assert.Equal(3, info.Components.Count);
        Assert.Contains(new ComponentInfo("CP1", "ChargePoint", null), info.Components);
    }

    [Fact]
    public void SteckertypenTest()
    {
        using var db = GetSeededDbContext();

        var result = db.Steckertypen();

        Assert.Equal(2, result.Count);
        Assert.Contains("CCS: 1", result);
        Assert.Contains("TYPE2: 1", result);
    }

    [Fact]
    public void SumPowerPerSiteTest()
    {
        using var db = GetSeededDbContext();

        Assert.Equal("Wien Mitte: 172 kW", Assert.Single(db.SumPowerPerSite()));
    }
}
```

### Probe-PLÜ 1 · tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs

```csharp
global using Xunit;
```

### Probe-PLÜ 1 · tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs

```csharp
using Aufgabe2_BusinessServices.Model;
using Aufgabe2_BusinessServices.Services;

namespace Aufgabe2_BusinessServices.Test;

public class UnitTest1
{
    private static readonly DateTime Scheduled = new(2026, 5, 1, 12, 0, 0);
    private static readonly DateOnly ReferenceDate = new(2026, 6, 1);
    
    private static Booking CreateBooking(int delay, LoyaltyTier tier = LoyaltyTier.STANDARD,
        BookingStatus status = BookingStatus.CONFIRMED, int km = 1000)
    {
        var passenger = new Passenger("Max", "Muster", tier);
        var flight = new Flight("OS1", km, Scheduled, Scheduled.AddMinutes(delay));
        return new Booking("B1", new Money(20000, "EUR"), status, passenger, flight);
    }
    
    [Theory]
    [InlineData(180, ClaimLevel.VOUCHER)]
    [InlineData(299, ClaimLevel.VOUCHER)]
    [InlineData(300, ClaimLevel.PARTIAL_REFUND)]
    [InlineData(480, ClaimLevel.FULL_REFUND)]
    public void Test1(int delay, ClaimLevel levels)
    {
        var booking = CreateBooking(delay);
        List<Booking> list = new();
        list.Add(booking);
        CompensationService s = new CompensationService(list);
        var compensationClaim = s.getOpenClaims(referenceDate: ReferenceDate);
        Assert.Equal(levels, compensationClaim.FirstOrDefault().Level);
    }
    
    // andere Tiers haben andere Grenzen
    [Theory]
    [InlineData(150, LoyaltyTier.SILVER, ClaimLevel.VOUCHER, 5000)]
    [InlineData(270, LoyaltyTier.SILVER, ClaimLevel.PARTIAL_REFUND, 10000)]
    [InlineData(420, LoyaltyTier.SILVER, ClaimLevel.FULL_REFUND, 20000)]
    [InlineData(120, LoyaltyTier.GOLD, ClaimLevel.VOUCHER, 5000)]
    [InlineData(240, LoyaltyTier.GOLD, ClaimLevel.PARTIAL_REFUND, 10000)]
    [InlineData(360, LoyaltyTier.GOLD, ClaimLevel.FULL_REFUND, 20000)]
    public void LevelAndAmountPerTier(int delay, LoyaltyTier tier, ClaimLevel level, long cents)
    {
        var booking = CreateBooking(delay, tier);
        var service = new CompensationService([booking]);

        var claim = Assert.Single(service.getOpenClaims(ReferenceDate));

        Assert.Same(booking, claim.Booking);
        Assert.Equal(level, claim.Level);
        Assert.Equal(delay, claim.DelayInMinutes);
        Assert.Equal(new Money(cents, "EUR"), claim.OpenAmount);
    }

    [Theory]
    [InlineData(179, LoyaltyTier.STANDARD)]
    [InlineData(149, LoyaltyTier.SILVER)]
    [InlineData(119, LoyaltyTier.GOLD)]
    public void NoClaimBelowFirstLevel(int delay, LoyaltyTier tier)
    {
        var service = new CompensationService([CreateBooking(delay, tier)]);

        Assert.Empty(service.getOpenClaims(ReferenceDate));
    }

    [Theory]
    [InlineData(BookingStatus.CANCELLED)]
    [InlineData(BookingStatus.NO_SHOW)]
    [InlineData(BookingStatus.IN_COURT)]
    public void OnlyConfirmedBookings(BookingStatus status)
    {
        var service = new CompensationService([CreateBooking(500, status: status)]);

        Assert.Empty(service.getOpenClaims(ReferenceDate));
    }

    [Fact]
    public void FlightNotLanded()
    {
        var booking = CreateBooking(500);
        booking.Flight.ActualArrival = null;
        var service = new CompensationService([booking]);

        Assert.Empty(service.getOpenClaims(ReferenceDate));
    }

    // Flug ist am 1.5.2026
    [Theory]
    [InlineData("2026-04-30", 0)] // Flug liegt in der Zukunft
    [InlineData("2026-05-01", 1)] // gleicher Tag
    [InlineData("2029-05-01", 1)] // genau 3 Jahre
    [InlineData("2029-05-02", 0)] // verjährt
    public void ReferenceDateLimits(string date, int expectedCount)
    {
        var service = new CompensationService([CreateBooking(200)]);

        Assert.Equal(expectedCount, service.getOpenClaims(DateOnly.Parse(date)).Count);
    }

    [Theory]
    [InlineData(3500, 5000)]
    [InlineData(3501, 10000)]
    public void LongDistanceBonus(int km, long cents)
    {
        var service = new CompensationService([CreateBooking(200, km: km)]);

        Assert.Equal(cents, service.getOpenClaims(ReferenceDate).Single().Compensation.AmountInCencts);
    }

    // 25 % von 2 Cent = 0,5 Cent -> aufgerundet 1 Cent
    [Fact]
    public void RoundsHalfCentUp()
    {
        var booking = CreateBooking(200);
        booking.TicketPrice = new Money(2, "EUR");
        var service = new CompensationService([booking]);

        Assert.Equal(1, service.getOpenClaims(ReferenceDate).Single().OpenAmount.AmountInCencts);
    }

    // bei 200 Minuten stehen 5000 Cent zu
    [Fact]
    public void PayoutIsSubtracted()
    {
        var booking = CreateBooking(200);
        booking.Payouts.Add(new Payout("P1", Scheduled, new Money(2000, "EUR")));
        var service = new CompensationService([booking]);

        var claim = service.getOpenClaims(ReferenceDate).Single();

        Assert.Equal(new Money(5000, "EUR"), claim.Compensation);
        Assert.Equal(new Money(2000, "EUR"), claim.PaidAmount);
        Assert.Equal(new Money(3000, "EUR"), claim.OpenAmount);
    }

    [Theory]
    [InlineData(5000)] // genau bezahlt
    [InlineData(9000)] // zu viel bezahlt
    public void NothingOpen(long paid)
    {
        var booking = CreateBooking(200);
        booking.Payouts.Add(new Payout("P1", Scheduled, new Money(paid, "EUR")));
        var service = new CompensationService([booking]);

        Assert.Empty(service.getOpenClaims(ReferenceDate));
    }

    [Fact]
    public void DifferentCurrencyThrows()
    {
        var booking = CreateBooking(200);
        booking.Payouts.Add(new Payout("P1", Scheduled, new Money(2000, "USD")));
        var service = new CompensationService([booking]);

        Assert.Throws<ArgumentException>(() => service.getOpenClaims(ReferenceDate));
    }

    [Fact]
    public void OpenAmountPerPassenger()
    {
        var first = CreateBooking(200); // 5000
        var second = new Booking("B2", new Money(20000, "EUR"), BookingStatus.CONFIRMED,
            first.Passenger, first.Flight); // gleicher Passagier, nochmal 5000
        var other = CreateBooking(500); // anderer Passagier, 20000
        var noClaim = CreateBooking(10); // scheint nicht auf
        var service = new CompensationService([first, second, other, noClaim]);

        var result = service.getOpenAmountPerPassenger(ReferenceDate);

        Assert.Equal(2, result.Count);
        Assert.Same(other.Passenger, result[0].Passenger);
        Assert.Equal(new Money(20000, "EUR"), result[0].OpenAmount);
        Assert.Same(first.Passenger, result[1].Passenger);
        Assert.Equal(new Money(10000, "EUR"), result[1].OpenAmount);
    }
}
```

### Probe-PLÜ 1 · tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs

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

### Probe-PLÜ 1 · tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs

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

## Probe-PLÜ 2 — Loesung

Dateien:
```
src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs
src/Aufgabe1_ORMapping/Model/Dtos.cs
src/Aufgabe1_ORMapping/Model/Entities.cs
src/Aufgabe1_ORMapping/Model/Enums.cs
src/Aufgabe1_ORMapping/Model/RichTypes.cs
src/Aufgabe2_BusinessServices/Model/Dtos.cs
src/Aufgabe2_BusinessServices/Model/Entities.cs
src/Aufgabe2_BusinessServices/Model/Enums.cs
src/Aufgabe2_BusinessServices/Model/RichTypes.cs
src/Aufgabe2_BusinessServices/Services/RefundService.cs
src/Aufgabe3_RestfulApi/Controllers/DemosController.cs
src/Aufgabe3_RestfulApi/Program.cs
src/Aufgabe3_RestfulApi/Services/DemoService.cs
src/SPG_Helper/SpgHelperRequestExtensions.cs
tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs
tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs
tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs
tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs
tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs
```

### Probe-PLÜ 2 · src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs

```csharp
using Aufgabe1_ORMapping.Model;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Query.Internal;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.EntityFrameworkCore.Infrastructure;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

namespace Aufgabe1_ORMapping.Infrastructure;

public class LicensePlateConverter() : ValueConverter<LicensePlate, string>(plate => plate.Value,
    s => new LicensePlate(s));

public class PhoneNumberConverter() : ValueConverter<PhoneNumber, string>(number => number.Value,
    s => new PhoneNumber(s));

public class AppDbContext : DbContext {
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    // Todo: DbSets
    public DbSet<Depot> Depots => Set<Depot>();
    public DbSet<Vehicle> Vehicles => Set<Vehicle>();
    public DbSet<Truck> Trucks => Set<Truck>();
    public DbSet<Trailer> Trailers => Set<Trailer>();
    public DbSet<Van> Vans => Set<Van>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.Entity<Depot>().HasIndex(d => d.Code).IsUnique();
        modelBuilder.Entity<Depot>().PrimitiveCollection(d => d.Phones).ElementType()
            .HasConversion<PhoneNumberConverter>();
        modelBuilder.Entity<Depot>().ComplexProperty(d => d.Address);
        modelBuilder.Entity<Vehicle>().HasIndex(d => d.LicensePlate).IsUnique();
        modelBuilder.Entity<Vehicle>().Property(v => v.Status)
            .HasConversion(status => VehicleStatusToChar(status), c => CharToVehicleStatus(c));
        modelBuilder.Entity<Vehicle>().ComplexCollection(v => v.Inspections, c => c.ToJson());
        modelBuilder.Entity<Vehicle>().Property(l => l.LicensePlate).HasConversion<LicensePlateConverter>();
        modelBuilder.Entity<Truck>().Property(t => t.FuelType)
            .HasConversion(type => FuelTypeToString(type), s => StringToFuelType(s));
        
        

    }

    public VehicleStatus CharToVehicleStatus(char c)
    {
        if (c == 'R')
            return VehicleStatus.READY;
        if (c == 'W')
            return VehicleStatus.IN_REPAIR;
        if (c == 'X')
            return VehicleStatus.RETIRED;

        throw new ArgumentException("ungültig");
    }
    
    public char VehicleStatusToChar(VehicleStatus v)
    {
        if (v == VehicleStatus.READY)
            return 'R';
        if (v == VehicleStatus.IN_REPAIR)
            return 'W';
        if (v == VehicleStatus.RETIRED)
            return 'X';

        throw new ArgumentException("ungültig");
    }
    
    public FuelType StringToFuelType(string s)
    {
        if (s == "DI")
            return FuelType.DIESEL;
        if (s == "EL")
            return FuelType.ELECTRIC;
        if (s == "H2")
            return FuelType.HYDROGEN;

        throw new ArgumentException("ungültig");
    }
    
    public string FuelTypeToString(FuelType v)
    {
        if (v == FuelType.DIESEL)
            return "DI";
        if (v == FuelType.ELECTRIC)
            return "EL";
        if (v == FuelType.HYDROGEN)
            return "H2";

        throw new ArgumentException("ungültig");
    }
    // Todo: implement queries

    public List<Vehicle> VehicleByVehicleSTatus(VehicleStatus status)
    {
        return Vehicles.Where(v => v.Status == status).ToList();
    }

    public List<Depot> DepotsByFuelTypeOfTheirTrucks(FuelType t)
    {
        return Depots.Where(s => s.Vehicles.OfType<Truck>().Any(c => c.FuelType == t)).ToList();
    }

    public List<DepotInfo> FillTheDtos()
    {
        return Depots.Include(d => d.Vehicles).AsEnumerable().Select(d => new DepotInfo(d.Code, d.Phones.Select(p => p.Value).ToList(),
                d.Vehicles.Select(v => new VehicleInfo(v.LicensePlate.Value, v.GetType().Name, v.Manufacturer))
                    .ToList()))
            .ToList();
    }

    public List<string> StatusMitAutos()
    {
        return Vehicles.GroupBy(v => v.Status).Select(v => $"{v.Key}: {v.Count()}").ToList();
    }

    public List<string> Ka()
    {
        return Depots.Include(d => d.Vehicles).AsEnumerable()
            .Select(v => $"{v.Name}: {v.Vehicles.OfType<Truck>().Sum(t => t.MaxLoadInKg)} kg").ToList();
        
    }
    
}
```

### Probe-PLÜ 2 · src/Aufgabe1_ORMapping/Model/Dtos.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public record DepotInfo(string Code, List<string> Phones, List<VehicleInfo> Vehicles);

public record VehicleInfo(string LicensePlate, string Type, string? Manufacturer);
```

### Probe-PLÜ 2 · src/Aufgabe1_ORMapping/Model/Entities.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public class Depot
{
    public int Id { get; set; }
    public string Code { get; set; } = null!;
    public string Name { get; set; } = null!;
    public Address Address { get; set; } = null!;
    public List<PhoneNumber> Phones { get; set; } = new();
    public string? ManagerName { get; set; }
    public List<Vehicle> Vehicles { get; set; } = new();

    protected Depot() { }

    public Depot(string code, string name, Address address, List<PhoneNumber> phones, string? managerName = null)
    {
        Code = code;
        Name = name;
        Address = address;
        Phones = phones;
        ManagerName = managerName;
    }
}

public abstract class Vehicle
{
    public int Id { get; set; }
    public LicensePlate LicensePlate { get; set; } = null!;
    public string? Manufacturer { get; set; }
    public VehicleStatus Status { get; set; }
    public List<Inspection> Inspections { get; set; } = new();
    public Depot Depot { get; set; } = null!;

    protected Vehicle() { }

    protected Vehicle(LicensePlate licensePlate, VehicleStatus status, string? manufacturer = null)
    {
        LicensePlate = licensePlate;
        Status = status;
        Manufacturer = manufacturer;
    }
}

public class Truck : Vehicle
{
    public FuelType FuelType { get; set; }
    public int MaxLoadInKg { get; set; }
    public Trailer? Trailer { get; set; }

    protected Truck() { }

    public Truck(LicensePlate licensePlate, VehicleStatus status, FuelType fuelType, int maxLoadInKg,
        Trailer? trailer = null, string? manufacturer = null) : base(licensePlate, status, manufacturer)
    {
        if (maxLoadInKg <= 0)
            throw new ArgumentException("muss positiv sein");

        FuelType = fuelType;
        MaxLoadInKg = maxLoadInKg;
        Trailer = trailer;
    }
}

public class Trailer : Vehicle
{
    public bool Covered { get; set; } = true;
    public List<Truck> Trucks { get; set; } = new();

    protected Trailer() { }

    public Trailer(LicensePlate licensePlate, VehicleStatus status, bool covered = true,
        string? manufacturer = null) : base(licensePlate, status, manufacturer)
    {
        Covered = covered;
    }
}

public class Van : Vehicle
{
    public int Seats { get; set; }

    protected Van() { }

    public Van(LicensePlate licensePlate, VehicleStatus status, int seats,
        string? manufacturer = null) : base(licensePlate, status, manufacturer)
    {
        if (seats <= 0)
            throw new ArgumentException("muss positiv sein");

        Seats = seats;
    }
}
```

### Probe-PLÜ 2 · src/Aufgabe1_ORMapping/Model/Enums.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public enum VehicleStatus
{
    READY,
    IN_REPAIR,
    RETIRED
}

public enum FuelType
{
    DIESEL,
    ELECTRIC,
    HYDROGEN
}
```

### Probe-PLÜ 2 · src/Aufgabe1_ORMapping/Model/RichTypes.cs

```csharp
namespace Aufgabe1_ORMapping.Model;

public record LicensePlate
{
    public string Value { get; }

    public LicensePlate(string value)
    {
        var parts = value.Split('-');

        if (parts.Length != 2)
            throw new ArgumentException("genau ein Bindestrich erlaubt");

        if (parts[0].Length < 1 || parts[0].Length > 2 || !parts[0].All(char.IsAsciiLetterUpper))
            throw new ArgumentException("1 bis 2 Großbuchstaben");

        if (parts[1].Length < 3 || parts[1].Length > 6 || !parts[1].All(char.IsAsciiDigit))
            throw new ArgumentException("3 bis 6 Ziffern");

        Value = value;
    }
}

public record PhoneNumber
{
    public string Value { get; }

    public PhoneNumber(string value)
    {
        if (!value.StartsWith('+'))
            throw new ArgumentException("muss mit + beginnen");

        var digits = value.Substring(1);

        if (digits.Length < 8 || digits.Length > 15 || !digits.All(char.IsAsciiDigit))
            throw new ArgumentException("8 bis 15 Ziffern");

        Value = value;
    }
}

public record Address
{
    public string Street { get; private set; }
    public int Zip { get; private set; }
    public string City { get; private set; }

    public Address(string street, int zip, string city)
    {
        if (zip < 1000 || zip > 9999)
            throw new ArgumentException("zip muss zwischen 1000 und 9999 liegen");

        Street = street;
        Zip = zip;
        City = city;
    }
}

public record Inspection(DateOnly Date, bool Passed = true);
```

### Probe-PLÜ 2 · src/Aufgabe2_BusinessServices/Model/Dtos.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public record RefundClaim(
    Reservation Reservation,
    FeeLevel Level,
    Money Fee,              // Stornogebühr inklusive Bearbeitungsgebühr
    Money PaidAmount,       // was der Gast bezahlt hat
    Money RefundAmount);    // was zurückzuzahlen ist

public record MembershipSummary(
    Membership Membership,
    int Count,
    Money RefundAmount);
```

### Probe-PLÜ 2 · src/Aufgabe2_BusinessServices/Model/Entities.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public class Guest
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public Membership Membership { get; set; }
    public List<Reservation> Reservations { get; set; } = new();

    public Guest(string firstName, string lastName, Membership membership)
    {
        FirstName = firstName;
        LastName = lastName;
        Membership = membership;
    }
}

public class Payment
{
    public string PaymentNumber { get; set; }
    public DateTime PaidAt { get; set; }
    public Money Amount { get; set; }

    public Payment(string paymentNumber, DateTime paidAt, Money amount)
    {
        PaymentNumber = paymentNumber;
        PaidAt = paidAt;
        Amount = amount;
    }
}

public class Reservation
{
    public string ReservationNumber { get; set; }
    public Money TotalPrice { get; set; }
    public ReservationStatus Status { get; set; }
    public DateOnly Arrival { get; set; }
    public DateOnly? CancelledOn { get; set; }
    public Guest Guest { get; set; }
    public List<Payment> Payments { get; set; } = new();

    public Reservation(string reservationNumber, Money totalPrice, ReservationStatus status, DateOnly arrival,
        Guest guest, DateOnly? cancelledOn = null)
    {
        ReservationNumber = reservationNumber;
        TotalPrice = totalPrice;
        Status = status;
        Arrival = arrival;
        Guest = guest;
        CancelledOn = cancelledOn;
        guest.Reservations.Add(this);
    }
}
```

### Probe-PLÜ 2 · src/Aufgabe2_BusinessServices/Model/Enums.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public enum Membership
{
    BASIC,
    PLUS,
    VIP
}

public enum ReservationStatus
{
    CONFIRMED,
    CHECKED_OUT,
    CANCELLED,
    REFUNDED
}

public enum FeeLevel
{
    FREE,
    PARTIAL,
    FULL
}
```

### Probe-PLÜ 2 · src/Aufgabe2_BusinessServices/Model/RichTypes.cs

```csharp
namespace Aufgabe2_BusinessServices.Model;

public record Money(long AmountInCents, string CurrencyCode)
{
    public Money Add(Money other)
    {
        CheckCurrency(other);
        return new Money(AmountInCents + other.AmountInCents, CurrencyCode);
    }

    public Money Subtract(Money other)
    {
        CheckCurrency(other);
        return new Money(AmountInCents - other.AmountInCents, CurrencyCode);
    }

    private void CheckCurrency(Money other)
    {
        if (CurrencyCode != other.CurrencyCode)
            throw new ArgumentException("unterschiedliche Währungen");
    }
}
```

### Probe-PLÜ 2 · src/Aufgabe2_BusinessServices/Services/RefundService.cs

```csharp
using Aufgabe2_BusinessServices.Model;

namespace Aufgabe2_BusinessServices.Services;

public class RefundService
{
    private readonly List<Reservation> _reservations;

    public RefundService(List<Reservation> reservations)
    {
        _reservations = reservations;
    }

    public List<RefundClaim?> getOpenRefunds(DateOnly referenceDate)
    {
        return _reservations
            .Where(r => r.Status == ReservationStatus.CANCELLED && r.CancelledOn != null &&
                        r.CancelledOn <= referenceDate && referenceDate <= r.CancelledOn.Value.AddYears(2))
            .Select(r => getEverything(r)).Where(c => c != null).ToList();
    }

    public RefundClaim? getEverything(Reservation r)
    {
        if (r.CancelledOn == null)
            return null;
        
        var howManyDays = r.Arrival.DayNumber - r.CancelledOn.Value.DayNumber;

        var membership = r.Guest.Membership;
        FeeLevel fee = new();
        if (membership == Membership.BASIC && howManyDays >= 30)
            fee = FeeLevel.FREE;
        if (membership == Membership.BASIC && howManyDays >= 14 && howManyDays < 30)
            fee = FeeLevel.PARTIAL;
        if (membership == Membership.BASIC && howManyDays < 14)
            fee = FeeLevel.FULL;
        
        if (membership == Membership.PLUS && howManyDays >= 21)
            fee = FeeLevel.FREE;
        if (membership == Membership.PLUS && howManyDays >= 7 && howManyDays < 21)
            fee = FeeLevel.PARTIAL;
        if (membership == Membership.PLUS && howManyDays < 7)
            fee = FeeLevel.FULL;
        
        if (membership == Membership.VIP && howManyDays >= 14)
            fee = FeeLevel.FREE;
        if (membership == Membership.VIP && howManyDays >= 3 && howManyDays < 14)
            fee = FeeLevel.PARTIAL;
        if (membership == Membership.VIP && howManyDays < 3)
            fee = FeeLevel.FULL;


        decimal rate = 0m;
        if (fee == FeeLevel.PARTIAL)
            rate = 0.35m;
        if (fee == FeeLevel.FULL)
            rate = 0.75m;

        long feeInCents = (long)Math.Round(r.TotalPrice.AmountInCents * rate, MidpointRounding.AwayFromZero);

        if (r.TotalPrice.AmountInCents > 100000)
        {
            if (fee == FeeLevel.PARTIAL || fee == FeeLevel.FULL)
            {
                feeInCents += 2500;
            }
        }

        if (r.Payments.Any(p => p.Amount.CurrencyCode != r.TotalPrice.CurrencyCode))
        {
            throw new ArgumentException("nicht gleiche währung");
        }
        
        var refund = r.Payments.Sum(p => p.Amount.AmountInCents) - feeInCents;
        if (refund <= 0)
        {
            return null;
        }

        return new RefundClaim(r, fee, new Money(feeInCents, r.TotalPrice.CurrencyCode),
            new Money(r.Payments.Sum(p => p.Amount.AmountInCents), r.TotalPrice.CurrencyCode),
            new Money(refund, r.TotalPrice.CurrencyCode));

    }

    public List<MembershipSummary> getRefundsPerMemership(DateOnly referenceDate)
    {
        var list = getOpenRefunds(referenceDate: referenceDate);
        return list.GroupBy(l => l.Reservation.Guest.Membership).Select(r => new MembershipSummary(r.Key, r.Count(),
                new Money(r.Sum(x => x.RefundAmount.AmountInCents), r.First().RefundAmount.CurrencyCode)))
            .OrderByDescending(r => r.RefundAmount.AmountInCents).ToList();
    }
}
```

### Probe-PLÜ 2 · src/Aufgabe3_RestfulApi/Controllers/DemosController.cs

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

### Probe-PLÜ 2 · src/Aufgabe3_RestfulApi/Program.cs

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

### Probe-PLÜ 2 · src/Aufgabe3_RestfulApi/Services/DemoService.cs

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

### Probe-PLÜ 2 · src/SPG_Helper/SpgHelperRequestExtensions.cs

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

### Probe-PLÜ 2 · tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs

```csharp
using Aufgabe1_ORMapping.Infrastructure;
using Aufgabe1_ORMapping.Model;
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
    
    private AppDbContext SeededDbContext()
    {
        var db = GetEmptyDbContext();
        List<PhoneNumber> numbers = new();
        PhoneNumber p1 = new PhoneNumber("+123456789");
        PhoneNumber p2 = new PhoneNumber("+2345678911");
        Inspection i1 = new Inspection(new DateOnly(2026, 5, 3), true);
        Inspection i2 = new Inspection(new DateOnly(2026, 7, 3), false);
        Inspection i3 = new Inspection(new DateOnly(2026, 7, 3), true);
        numbers.AddRange(p1,p2);
        var depot = new Depot("ayri", "wurmdepot", new Address("wurmgasse", 1120, "Wien"), numbers, "David Ayri");
        var trailer = new Trailer(new LicensePlate("W-12345"), VehicleStatus.READY, true, "ayruunterayri");
        trailer.Inspections.Add(i1);
        var truck1 = new Truck(new LicensePlate("W-64738"), VehicleStatus.IN_REPAIR, FuelType.DIESEL, 2000, trailer);
        truck1.Inspections.Add(i2);
        var truck2 = new Truck(new LicensePlate("W-67891"), VehicleStatus.READY, FuelType.HYDROGEN, 5000); 
        truck2.Inspections.Add(i3);
        var van = new Van(new LicensePlate("W-11111"), VehicleStatus.READY, 9);
        depot.Vehicles.AddRange(trailer, truck1, truck2, van);
        db.Depots.Add(depot);

        db.SaveChanges();
        db.ChangeTracker.Clear();
        
        return db;
    }

    [Fact]
    public void SaveAndLoadAll()
    {
        using var db = SeededDbContext();

        var depot = db.Depots.Include(d => d.Vehicles).Single();
        var truck1 = depot.Vehicles.OfType<Truck>().Single(t => t.LicensePlate.Value == "W-64738");
        var truck2 = depot.Vehicles.OfType<Truck>().Single(t => t.LicensePlate.Value == "W-67891");
        var trailer = depot.Vehicles.OfType<Trailer>().Single();
        var van = depot.Vehicles.OfType<Van>().Single();

        // Werte
        Assert.Equal(new Address("wurmgasse", 1120, "Wien"), depot.Address);
        Assert.Equal(2, depot.Phones.Count);
        Assert.Equal(FuelType.DIESEL, truck1.FuelType);
        Assert.Equal(VehicleStatus.IN_REPAIR, truck1.Status);
        Assert.Equal(new Inspection(new DateOnly(2026, 7, 3), false), truck1.Inspections.Single());
        Assert.Equal(9, van.Seats);

        // Verbindungen
        Assert.Equal(4, depot.Vehicles.Count);
        Assert.Same(depot, truck1.Depot);
        Assert.Same(trailer, truck1.Trailer);
        Assert.Same(truck1, Assert.Single(trailer.Trucks));
        Assert.Null(truck2.Trailer);
    }

    [Fact]
    public void DepotCodeIsUnique()
    {
        using var db = SeededDbContext();
        List<PhoneNumber> number = new();
        var p1 = new PhoneNumber("+123456678");
        number.Add(p1);
        var depot = new Depot("ayri", "wurm", new Address("wolfganggasse", 1120, "Wien"), number);
        db.Add(depot);
        Assert.Throws<DbUpdateException>(() => db.SaveChanges());
    }

    [Theory]
    [InlineData("kjfds-dkfjsdkfd")]
    [InlineData("AAA-3456")]    // 3 Buchstaben
    [InlineData("w-123")]       // Kleinbuchstabe
    [InlineData("W-12")]        // nur 2 Ziffern
    [InlineData("W-1234567")]   // 7 Ziffern
    [InlineData("W123")]        // kein Bindestrich
    public void InvalidLicensePlate(string licensePlate)
    {

        Assert.Throws<ArgumentException>(() => new LicensePlate(licensePlate));

    }

    [Fact]
    public void TestVehicleByVehicleSTatus()
    {
        using var db = SeededDbContext();
        var vehicle = db.Trucks.Single(t => t.Status == VehicleStatus.IN_REPAIR);
        Assert.Same(vehicle, db.VehicleByVehicleSTatus(VehicleStatus.IN_REPAIR).Single());
        
    }
    
    [Fact]
    public void TestDepotsByFuelTypeOfTheirTrucks()
    {
        using var db = SeededDbContext();

        Assert.Equal("ayri", Assert.Single(db.DepotsByFuelTypeOfTheirTrucks(FuelType.DIESEL)).Code);
        Assert.Empty(db.DepotsByFuelTypeOfTheirTrucks(FuelType.ELECTRIC));    // ← fängt beide Fehler
    }

    [Fact]
    public void TestFillTheDtos()
    {
        using var db = SeededDbContext();
        var result = db.FillTheDtos().Single();
        Assert.Equal("ayri", result.Code);
        Assert.Contains(new VehicleInfo("W-11111", "Van", null), result.Vehicles);
    }

    [Fact]
    public void TestStatusMitAutos()
    {
        using var db = SeededDbContext();

        var result = db.StatusMitAutos();

        Assert.Equal(2, result.Count);
        Assert.Contains("READY: 3", result);
        Assert.Contains("IN_REPAIR: 1", result);
    }
    
    [Fact]
    public void TestKa()
    {
        using var db = SeededDbContext();

        Assert.Equal("wurmdepot: 7000 kg", Assert.Single(db.Ka()));
    }

    [Theory]
    [InlineData("W-123")]       // Minimum: 1 Buchstabe, 3 Ziffern
    [InlineData("WU-123456")]   // Maximum: 2 Buchstaben, 6 Ziffern
    public void ValidLicensePlate(string licensePlate)
    {
        Assert.Equal(licensePlate, new LicensePlate(licensePlate).Value);
    }

    [Theory]
    [InlineData("4312345678")]         // kein +
    [InlineData("+1234567")]           // nur 7 Ziffern
    [InlineData("+1234567890123456")]  // 16 Ziffern
    [InlineData("+43a2345678")]        // Buchstabe
    public void InvalidPhoneNumber(string phoneNumber)
    {
        Assert.Throws<ArgumentException>(() => new PhoneNumber(phoneNumber));
    }

    [Theory]
    [InlineData(999)]
    [InlineData(10000)]
    public void InvalidZip(int zip)
    {
        Assert.Throws<ArgumentException>(() => new Address("wurmgasse", zip, "Wien"));
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    public void ValuesMustBePositive(int value)
    {
        Assert.Throws<ArgumentException>(() => new Van(new LicensePlate("W-11111"), VehicleStatus.READY, value));
        Assert.Throws<ArgumentException>(() => new Truck(new LicensePlate("W-22222"), VehicleStatus.READY,
            FuelType.DIESEL, value));
    }

    [Fact]
    public void LicensePlateIsUnique()
    {
        using var db = SeededDbContext();
        var depot = db.Depots.Single();

        // W-11111 gehört schon dem Van aus den Testdaten
        depot.Vehicles.Add(new Van(new LicensePlate("W-11111"), VehicleStatus.READY, 5));

        Assert.Throws<DbUpdateException>(() => db.SaveChanges());
    }
}
```

### Probe-PLÜ 2 · tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs

```csharp
global using Xunit;
```

### Probe-PLÜ 2 · tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs

```csharp
using Aufgabe2_BusinessServices.Model;
using Aufgabe2_BusinessServices.Services;

namespace Aufgabe2_BusinessServices.Test;

public class UnitTest1
{
    private static readonly DateOnly Arrival = new(2026, 7, 31);
    private static readonly DateOnly ReferenceDate = new(2026, 8, 31);

    // daysBefore = wie viele Tage vor der Anreise storniert wurde
    private static Reservation CreateReservation(int daysBefore, Membership membership = Membership.BASIC,
        ReservationStatus status = ReservationStatus.CANCELLED, long price = 100000, long paid = 100000,
        Guest? guest = null)
    {
        guest ??= new Guest("Max", "Muster", membership);
        var reservation = new Reservation("R1", new Money(price, "EUR"), status, Arrival,
            guest, Arrival.AddDays(-daysBefore));
        reservation.Payments.Add(new Payment("P1", new DateTime(2026, 1, 1), new Money(paid, "EUR")));
        return reservation;
    }

    // genau ein Claim erwartet
    private static RefundClaim GetSingleClaim(Reservation reservation)
    {
        var service = new RefundService([reservation]);
        return Assert.Single(service.getOpenRefunds(ReferenceDate))!;
    }

    // --- Gebührenstufe und Betrag (Preis 1000 €, voll bezahlt) ---
    // FREE: 0 Gebühr -> 100000 zurück, PARTIAL: 35000 -> 65000, FULL: 75000 -> 25000

    [Theory]
    [InlineData(Membership.BASIC, 30, FeeLevel.FREE, 100000)]
    [InlineData(Membership.BASIC, 29, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.BASIC, 14, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.BASIC, 13, FeeLevel.FULL, 25000)]
    [InlineData(Membership.PLUS, 21, FeeLevel.FREE, 100000)]
    [InlineData(Membership.PLUS, 20, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.PLUS, 7, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.PLUS, 6, FeeLevel.FULL, 25000)]
    [InlineData(Membership.VIP, 14, FeeLevel.FREE, 100000)]
    [InlineData(Membership.VIP, 13, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.VIP, 3, FeeLevel.PARTIAL, 65000)]
    [InlineData(Membership.VIP, 2, FeeLevel.FULL, 25000)]
    [InlineData(Membership.VIP, -5, FeeLevel.FULL, 25000)] // erst nach der Anreise storniert
    public void FeeLevelAndRefund(Membership membership, int daysBefore, FeeLevel level, long refund)
    {
        var reservation = CreateReservation(daysBefore, membership);

        var claim = GetSingleClaim(reservation);

        Assert.Same(reservation, claim.Reservation);
        Assert.Equal(level, claim.Level);
        Assert.Equal(new Money(100000 - refund, "EUR"), claim.Fee);
        Assert.Equal(new Money(100000, "EUR"), claim.PaidAmount);
        Assert.Equal(new Money(refund, "EUR"), claim.RefundAmount);
    }

    // --- was nicht berücksichtigt wird ---

    [Theory]
    [InlineData(ReservationStatus.CONFIRMED)]
    [InlineData(ReservationStatus.CHECKED_OUT)]
    [InlineData(ReservationStatus.REFUNDED)]
    public void OnlyCancelledReservations(ReservationStatus status)
    {
        var service = new RefundService([CreateReservation(40, status: status)]);

        Assert.Empty(service.getOpenRefunds(ReferenceDate));
    }

    [Fact]
    public void WithoutCancelledOnNothing()
    {
        var reservation = CreateReservation(40);
        reservation.CancelledOn = null;
        var service = new RefundService([reservation]);

        Assert.Empty(service.getOpenRefunds(ReferenceDate));
    }

    // storniert am 1.7.2026 (30 Tage vor der Anreise)
    [Theory]
    [InlineData("2026-06-30", 0)] // Storno liegt nach dem referenceDate
    [InlineData("2026-07-01", 1)] // gleicher Tag
    [InlineData("2028-07-01", 1)] // genau 2 Jahre
    [InlineData("2028-07-02", 0)] // verjährt
    public void ReferenceDateLimits(string referenceDate, int expectedCount)
    {
        var service = new RefundService([CreateReservation(30)]);

        Assert.Equal(expectedCount, service.getOpenRefunds(DateOnly.Parse(referenceDate)).Count);
    }

    // --- Beträge ---

    // 35 % von 30 Cent = 10,5 Cent -> kaufmännisch 11 Cent
    [Fact]
    public void FeeIsRoundedHalfUp()
    {
        var claim = GetSingleClaim(CreateReservation(20, price: 30, paid: 30));

        Assert.Equal(11, claim.Fee.AmountInCents);
        Assert.Equal(19, claim.RefundAmount.AmountInCents);
    }

    [Theory]
    [InlineData(40, 100002, 0)]       // FREE: keine Bearbeitungsgebühr
    [InlineData(20, 100000, 35000)]   // genau 100000: noch keine
    [InlineData(20, 100020, 37507)]   // 35007 + 2500
    [InlineData(5, 200000, 152500)]   // FULL: 150000 + 2500
    public void ProcessingFee(int daysBefore, long price, long expectedFee)
    {
        var claim = GetSingleClaim(CreateReservation(daysBefore, price: price, paid: price));

        Assert.Equal(expectedFee, claim.Fee.AmountInCents);
    }

    // PARTIAL bei 1000 €: Gebühr 35000
    [Theory]
    [InlineData(35000)] // genau die Gebühr bezahlt
    [InlineData(20000)] // weniger als die Gebühr bezahlt
    public void NothingToRefund(long paid)
    {
        var service = new RefundService([CreateReservation(20, paid: paid)]);

        Assert.Empty(service.getOpenRefunds(ReferenceDate));
    }

    [Fact]
    public void OneCentMoreThanFeeIsRefunded()
    {
        var claim = GetSingleClaim(CreateReservation(20, paid: 35001));

        Assert.Equal(1, claim.RefundAmount.AmountInCents);
    }

    [Fact]
    public void SeveralPaymentsAreAdded()
    {
        var reservation = CreateReservation(20, paid: 40000);
        reservation.Payments.Add(new Payment("P2", new DateTime(2026, 2, 1), new Money(60000, "EUR")));

        var claim = GetSingleClaim(reservation);

        Assert.Equal(new Money(100000, "EUR"), claim.PaidAmount);
        Assert.Equal(new Money(65000, "EUR"), claim.RefundAmount);
    }

    [Fact]
    public void DifferentCurrencyThrows()
    {
        var reservation = CreateReservation(20);
        reservation.Payments.Add(new Payment("P2", new DateTime(2026, 2, 1), new Money(1000, "USD")));
        var service = new RefundService([reservation]);

        Assert.Throws<ArgumentException>(() => service.getOpenRefunds(ReferenceDate));
    }

    // --- Summe je Membership ---

    [Fact]
    public void RefundsPerMembership()
    {
        var basicGuest = new Guest("Anna", "Basic", Membership.BASIC);
        var service = new RefundService([
            CreateReservation(40, guest: basicGuest),                          // BASIC 100000
            CreateReservation(20, guest: basicGuest),                          // BASIC  65000
            CreateReservation(40, Membership.VIP, price: 200000, paid: 200000), // VIP   200000
            CreateReservation(40, Membership.PLUS, status: ReservationStatus.CONFIRMED) // scheint nicht auf
        ]);

        var result = service.getRefundsPerMemership(ReferenceDate);

        Assert.Equal(2, result.Count);
        Assert.Equal(new MembershipSummary(Membership.VIP, 1, new Money(200000, "EUR")), result[0]);
        Assert.Equal(new MembershipSummary(Membership.BASIC, 2, new Money(165000, "EUR")), result[1]);
    }
}
```

### Probe-PLÜ 2 · tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs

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

### Probe-PLÜ 2 · tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs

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

## Probe-PLÜ 3 — Loesung

Dateien:
```
src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs
src/Aufgabe1_ORMapping/Model/Entities.cs
src/Aufgabe3_RestfulApi/Cmds/PetCmd.cs
src/Aufgabe3_RestfulApi/Controllers/PetsController.cs
src/Aufgabe3_RestfulApi/Exceptions/PetExceptions.cs
src/Aufgabe3_RestfulApi/Model/Enums.cs
src/Aufgabe3_RestfulApi/Model/Pet.cs
src/Aufgabe3_RestfulApi/Model/Visit.cs
src/Aufgabe3_RestfulApi/Program.cs
src/Aufgabe3_RestfulApi/Services/PetService.cs
src/SPG_Helper/SpgHelperRequestExtensions.cs
tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs
tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs
tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs
tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs
tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs
```

### Probe-PLÜ 3 · src/Aufgabe1_ORMapping/Infrastructure/AppDbContext.cs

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

### Probe-PLÜ 3 · src/Aufgabe1_ORMapping/Model/Entities.cs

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

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Cmds/PetCmd.cs

```csharp
using System.ComponentModel.DataAnnotations;
using Aufgabe3_RestfulApi.Model;

namespace Aufgabe3_RestfulApi.Cmds;

// kommt beim POST und PUT herein: ohne Id und ohne Visits
// ungültige Daten -> [ApiController] liefert automatisch 400
public record PetCmd(
    [Required, StringLength(50, MinimumLength = 2)]
    string Name,

    [Required]          // Species? damit ein fehlender Wert null ist und [Required] greift
    Species? Species,

    [RegularExpression("^[0-9]{15}$", ErrorMessage = "Die Chipnummer muss genau 15 Ziffern haben.")]
    string? ChipNumber, // optional: null ist erlaubt, wenn angegeben genau 15 Ziffern

    DateOnly? BirthDate,

    [Required]          // bool? aus demselben Grund wie oben
    bool? IsInsured);
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Controllers/PetsController.cs

```csharp
using Aufgabe3_RestfulApi.Cmds;
using Aufgabe3_RestfulApi.Exceptions;
using Aufgabe3_RestfulApi.Model;
using Aufgabe3_RestfulApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace Aufgabe3_RestfulApi.Controllers;

// [ApiController] prüft den PetCmd automatisch und liefert bei ungültigen Daten 400
[ApiController]
[Route("api/pets")]
public class PetsController(IPetService service) : ControllerBase
{
    // GET /api/pets  bzw.  GET /api/pets?species=DOG
    [HttpGet]
    public ActionResult<List<Pet>> GetAll([FromQuery] Species? species)
    {
        return Ok(service.GetAll(species));
    }

    // GET /api/pets/1
    [HttpGet("{id}")]
    public ActionResult<Pet> GetById(int id)
    {
        var pet = service.GetById(id);
        if (pet == null)
            return NotFound();

        return Ok(pet);
    }

    // POST /api/pets  -> 201 mit Location-Header /api/pets/{id}
    [HttpPost]
    public ActionResult<Pet> Create(PetCmd cmd)
    {
        try
        {
            var pet = service.Create(cmd);
            return CreatedAtAction(nameof(GetById), new { id = pet.Id }, pet);
        }
        catch (DuplicateChipNumberException e)
        {
            return Problem(e.Message, statusCode: StatusCodes.Status409Conflict);
        }
    }

    // PUT /api/pets/1  -> 204
    [HttpPut("{id}")]
    public IActionResult Update(int id, PetCmd cmd)
    {
        try
        {
            if (!service.Update(id, cmd))
                return NotFound();

            return NoContent();
        }
        catch (DuplicateChipNumberException e)
        {
            return Problem(e.Message, statusCode: StatusCodes.Status409Conflict);
        }
    }

    // DELETE /api/pets/1  -> 204
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        try
        {
            if (!service.Delete(id))
                return NotFound();

            return NoContent();
        }
        catch (PetHasVisitsException e)
        {
            return Problem(e.Message, statusCode: StatusCodes.Status409Conflict);
        }
    }

    // GET /api/pets/1/visits
    [HttpGet("{id}/visits")]
    public ActionResult<List<Visit>> GetVisits(int id)
    {
        var pet = service.GetById(id);
        if (pet == null)
            return NotFound();

        return Ok(pet.Visits);
    }
}
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Exceptions/PetExceptions.cs

```csharp
namespace Aufgabe3_RestfulApi.Exceptions;

// Der Service wirft diese Exceptions, der Controller macht daraus 409 Conflict.

public class DuplicateChipNumberException(string chipNumber)
    : Exception($"Die Chipnummer {chipNumber} ist bereits vergeben.");

public class PetHasVisitsException(int id)
    : Exception($"Das Pet {id} hat bereits Visits und kann nicht gelöscht werden.");
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Model/Enums.cs

```csharp
using System.Text.Json.Serialization;

namespace Aufgabe3_RestfulApi.Model;

// im JSON als Text ("DOG") statt als Zahl (0)
[JsonConverter(typeof(JsonStringEnumConverter))]
public enum Species
{
    DOG,
    CAT,
    BIRD,
    RABBIT
}

[JsonConverter(typeof(JsonStringEnumConverter))]
public enum VisitType
{
    CHECKUP,
    VACCINATION,
    SURGERY,
    EMERGENCY
}
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Model/Pet.cs

```csharp
namespace Aufgabe3_RestfulApi.Model;

public record Pet(
    int Id,
    string Name,
    Species Species,
    string? ChipNumber,
    DateOnly? BirthDate,
    bool IsInsured,
    List<Visit> Visits);
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Model/Visit.cs

```csharp
namespace Aufgabe3_RestfulApi.Model;

public record Visit(
    int Id,
    VisitType VisitType,
    string Reason,
    string? Veterinarian,
    DateTime StartedAt,
    DateTime? FinishedAt);
```

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Program.cs

```csharp

using Aufgabe3_RestfulApi.Model;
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
        builder.Services.AddScoped<IPetService, PetService>();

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

### Probe-PLÜ 3 · src/Aufgabe3_RestfulApi/Services/PetService.cs

```csharp
using Aufgabe3_RestfulApi.Cmds;
using Aufgabe3_RestfulApi.Model;

namespace Aufgabe3_RestfulApi.Services;

public interface IPetService
{
    // species == null: alle Pets
    List<Pet> GetAll(Species? species);

    // null = nicht gefunden
    Pet? GetById(int id);

    // wirft DuplicateChipNumberException
    Pet Create(PetCmd cmd);

    // false = nicht gefunden, wirft DuplicateChipNumberException
    bool Update(int id, PetCmd cmd);

    // false = nicht gefunden, wirft PetHasVisitsException
    bool Delete(int id);
}

// Stub laut Angabe: wird im Test durch den Mock ersetzt
public class PetService : IPetService
{
    public List<Pet> GetAll(Species? species) => throw new NotImplementedException();
    public Pet? GetById(int id) => throw new NotImplementedException();
    public Pet Create(PetCmd cmd) => throw new NotImplementedException();
    public bool Update(int id, PetCmd cmd) => throw new NotImplementedException();
    public bool Delete(int id) => throw new NotImplementedException();
}
```

### Probe-PLÜ 3 · src/SPG_Helper/SpgHelperRequestExtensions.cs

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

### Probe-PLÜ 3 · tests/Aufgabe1_ORMapping.Test/Aufgabe1Test.cs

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

### Probe-PLÜ 3 · tests/Aufgabe1_ORMapping.Test/GlobalUsings.cs

```csharp
global using Xunit;
```

### Probe-PLÜ 3 · tests/Aufgabe2_BusinessServices.Test/UnitTest1.cs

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

### Probe-PLÜ 3 · tests/Aufgabe3_RestfulApi.Test/Aufgabe3Tests.cs

```csharp
using System.Net;
using System.Text.Json;
using Aufgabe3_RestfulApi.Cmds;
using Aufgabe3_RestfulApi.Exceptions;
using Aufgabe3_RestfulApi.Model;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using SPG_Helper;

namespace Aufgabe3_RestfulApi.Test;

[CollectionDefinition("Sequential")]
public class SequentialCollection {
    // Intentionally empty. Using a fixture type is optional here.
    // The presence of this definition allows using [Collection("Sequential")] on test classes.
}

[Collection("Sequential")]
public class Aufgabe3Tests : IDisposable
{
    private readonly TestWebApplicationFactory _factory = new();

    public void Dispose() => _factory.Dispose();

    // --- Testdaten ---

    private static Pet Bello => new(1, "Bello", Species.DOG, "040098765432109", new DateOnly(2020, 3, 1), true,
    [
        new Visit(1, VisitType.VACCINATION, "Tollwut-Impfung", "Dr. Huber",
            new DateTime(2026, 5, 15, 10, 0, 0), new DateTime(2026, 5, 15, 10, 20, 0)),
        new Visit(2, VisitType.EMERGENCY, "Pfote verletzt", null,
            new DateTime(2026, 6, 2, 18, 45, 0), null)
    ]);

    private static Pet Minka => new(2, "Minka", Species.CAT, null, null, false, []);

    private static PetCmd ValidCmd => new("Bello", Species.DOG, "040098765432109", new DateOnly(2020, 3, 1), true);

    // --- GET /api/pets ---

    [Fact]
    public async Task GetAll_ReturnsAllPets()
    {
        _factory.PetServiceMock.GetAll(null).Returns([Bello, Minka]);

        var (response, json) = await _factory.Client.GetHttpContent("/api/pets");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal(2, json.GetArrayLength());
        Assert.Equal("Bello", json[0].GetProperty("name").GetString());
        Assert.Equal("DOG", json[0].GetProperty("species").GetString());          // Enum als Text
        Assert.Equal("2020-03-01", json[0].GetProperty("birthDate").GetString());
        Assert.Equal(2, json[0].GetProperty("visits").GetArrayLength());          // inklusive Visits
    }

    [Fact]
    public async Task GetAll_NoPets_ReturnsEmptyList()
    {
        _factory.PetServiceMock.GetAll(null).Returns([]);

        var (response, json) = await _factory.Client.GetHttpContent("/api/pets");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal(0, json.GetArrayLength());
    }

    [Fact]
    public async Task GetAll_WithSpecies_PassesFilterToService()
    {
        _factory.PetServiceMock.GetAll(Species.CAT).Returns([Minka]);

        var (response, json) = await _factory.Client.GetHttpContent("/api/pets?species=CAT");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal("Minka", json[0].GetProperty("name").GetString());
        _factory.PetServiceMock.Received(1).GetAll(Species.CAT);
    }

    [Fact]
    public async Task GetAll_UnknownSpecies_Returns400()
    {
        var (response, _) = await _factory.Client.GetHttpContent("/api/pets?species=FISH");

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    // --- GET /api/pets/{id} ---

    [Fact]
    public async Task GetById_Found_ReturnsPet()
    {
        _factory.PetServiceMock.GetById(1).Returns(Bello);

        var (response, pet) = await _factory.Client.GetHttpContent<Pet>("/api/pets/1");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal("Bello", pet!.Name);
        Assert.Equal(Species.DOG, pet.Species);
        Assert.Equal("040098765432109", pet.ChipNumber);
        Assert.Equal(2, pet.Visits.Count);
    }

    [Fact]
    public async Task GetById_NotFound_Returns404()
    {
        _factory.PetServiceMock.GetById(99).Returns((Pet?)null);

        var (response, _) = await _factory.Client.GetHttpContent("/api/pets/99");

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    // --- POST /api/pets ---

    [Fact]
    public async Task Create_Valid_Returns201WithLocation()
    {
        _factory.PetServiceMock.Create(Arg.Any<PetCmd>()).Returns(Bello);

        var (response, json) = await _factory.Client.PostHttpContent("/api/pets", ValidCmd);

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        Assert.EndsWith("/api/pets/1", response.Headers.Location!.ToString());
        Assert.Equal(1, json.GetProperty("id").GetInt32());
        Assert.Equal("Bello", json.GetProperty("name").GetString());
        _factory.PetServiceMock.Received(1).Create(ValidCmd);                     // genau diese Daten
    }

    [Fact]
    public async Task Create_WithoutOptionalFields_Returns201()
    {
        _factory.PetServiceMock.Create(Arg.Any<PetCmd>()).Returns(Minka);

        var (response, _) = await _factory.Client.PostHttpContent("/api/pets",
            ValidCmd with { ChipNumber = null, BirthDate = null });

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
    }

    public static TheoryData<PetCmd> InvalidCmds =>
    [
        ValidCmd with { Name = null! },                 // Name fehlt
        ValidCmd with { Name = "" },
        ValidCmd with { Name = "B" },                   // zu kurz
        ValidCmd with { Name = new string('x', 51) },   // zu lang
        ValidCmd with { Species = null },               // Species fehlt
        ValidCmd with { IsInsured = null },             // IsInsured fehlt
        ValidCmd with { ChipNumber = "12345" },         // zu wenige Ziffern
        ValidCmd with { ChipNumber = "04009876543210A" } // Buchstabe
    ];

    [Theory]
    [MemberData(nameof(InvalidCmds))]
    public async Task Create_Invalid_Returns400(PetCmd cmd)
    {
        var (response, _) = await _factory.Client.PostHttpContent("/api/pets", cmd);

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        _factory.PetServiceMock.DidNotReceive().Create(Arg.Any<PetCmd>());       // Service nicht aufgerufen
    }

    [Fact]
    public async Task Create_UnknownSpeciesText_Returns400()
    {
        var body = new StringContent("""{"name":"Nemo","species":"FISH","isInsured":true}""",
            System.Text.Encoding.UTF8, "application/json");

        var response = await _factory.Client.PostAsync("/api/pets", body);

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Fact]
    public async Task Create_DuplicateChipNumber_Returns409()
    {
        _factory.PetServiceMock.Create(Arg.Any<PetCmd>())
            .Throws(new DuplicateChipNumberException("040098765432109"));

        var (response, json) = await _factory.Client.PostHttpContent("/api/pets", ValidCmd);

        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
        Assert.True(_factory.Client.ContentContainsErrorMessage(json, "bereits vergeben"));
    }

    // --- PUT /api/pets/{id} ---

    [Fact]
    public async Task Update_Valid_Returns204()
    {
        _factory.PetServiceMock.Update(1, Arg.Any<PetCmd>()).Returns(true);

        var (response, _) = await _factory.Client.PutHttpContent("/api/pets/1", ValidCmd);

        Assert.Equal(HttpStatusCode.NoContent, response.StatusCode);
        _factory.PetServiceMock.Received(1).Update(1, ValidCmd);
    }

    [Fact]
    public async Task Update_NotFound_Returns404()
    {
        _factory.PetServiceMock.Update(99, Arg.Any<PetCmd>()).Returns(false);

        var (response, _) = await _factory.Client.PutHttpContent("/api/pets/99", ValidCmd);

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    [Fact]
    public async Task Update_Invalid_Returns400()
    {
        var (response, _) = await _factory.Client.PutHttpContent("/api/pets/1", ValidCmd with { Name = "" });

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        _factory.PetServiceMock.DidNotReceive().Update(Arg.Any<int>(), Arg.Any<PetCmd>());
    }

    [Fact]
    public async Task Update_DuplicateChipNumber_Returns409()
    {
        _factory.PetServiceMock.Update(1, Arg.Any<PetCmd>())
            .Throws(new DuplicateChipNumberException("040098765432109"));

        var (response, _) = await _factory.Client.PutHttpContent("/api/pets/1", ValidCmd);

        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
    }

    // --- DELETE /api/pets/{id} ---

    [Fact]
    public async Task Delete_Existing_Returns204()
    {
        _factory.PetServiceMock.Delete(2).Returns(true);

        var (response, _) = await _factory.Client.DeleteHttpContent("/api/pets/2");

        Assert.Equal(HttpStatusCode.NoContent, response.StatusCode);
        _factory.PetServiceMock.Received(1).Delete(2);
    }

    [Fact]
    public async Task Delete_NotFound_Returns404()
    {
        _factory.PetServiceMock.Delete(99).Returns(false);

        var (response, _) = await _factory.Client.DeleteHttpContent("/api/pets/99");

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    [Fact]
    public async Task Delete_PetWithVisits_Returns409()
    {
        _factory.PetServiceMock.Delete(1).Throws(new PetHasVisitsException(1));

        var (response, json) = await _factory.Client.DeleteHttpContent("/api/pets/1");

        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
        Assert.True(_factory.Client.ContentContainsErrorMessage(json, "Visits"));
    }

    // --- GET /api/pets/{id}/visits ---

    [Fact]
    public async Task GetVisits_ReturnsVisitsOfPet()
    {
        _factory.PetServiceMock.GetById(1).Returns(Bello);

        var (response, visits) = await _factory.Client.GetHttpContent<Visit[]>("/api/pets/1/visits");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal(2, visits!.Length);
        Assert.Equal(Bello.Visits[0], visits[0]);                                // Record: Vergleich über Werte
        Assert.Null(visits[1].FinishedAt);
    }

    [Fact]
    public async Task GetVisits_VisitTypeAsText()
    {
        _factory.PetServiceMock.GetById(1).Returns(Bello);

        var (_, json) = await _factory.Client.GetHttpContent("/api/pets/1/visits");

        Assert.Equal("VACCINATION", json[0].GetProperty("visitType").GetString());
        Assert.Equal(JsonValueKind.Null, json[1].GetProperty("finishedAt").ValueKind);
    }

    [Fact]
    public async Task GetVisits_PetWithoutVisits_ReturnsEmptyList()
    {
        _factory.PetServiceMock.GetById(2).Returns(Minka);

        var (response, json) = await _factory.Client.GetHttpContent("/api/pets/2/visits");

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal(0, json.GetArrayLength());
    }

    [Fact]
    public async Task GetVisits_PetNotFound_Returns404()
    {
        _factory.PetServiceMock.GetById(99).Returns((Pet?)null);

        var (response, _) = await _factory.Client.GetHttpContent("/api/pets/99/visits");

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

### Probe-PLÜ 3 · tests/Aufgabe3_RestfulApi.Test/TestWebApplicationFactory.cs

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
            var descriptor = services.First(d => d.ServiceType == typeof(IPetService));
            services.Remove(descriptor);
            // Add service mock
            services.AddSingleton(PetServiceMock);

        });
        builder.UseEnvironment("Testing");
    }

    public HttpClient Client => CreateClient();

    // Expose the mock so tests can configure it
    public IPetService PetServiceMock { get; private set; } = Substitute.For<IPetService>();
}
```

