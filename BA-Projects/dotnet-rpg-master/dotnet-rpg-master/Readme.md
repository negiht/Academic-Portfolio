[Software projects](../../) / C# / ASP.NET Core

# RPG character API

Trace HTTP requests through a controller, service and in-memory character collection.

This internship tutorial explores the structure of an ASP.NET Core application. The [project file](dotnet-rpg.csproj) targets .NET 6.

## Request flow

| Route | Action |
| --- | --- |
| `GET /api/Character/GetAll` | List characters |
| `GET /api/Character/{id}` | Look up one character |
| `POST /api/Character` | Add a character |

Read the [controller](Controllers/CharacterController.cs), [service contract](Services/CharacterService/ICharacterService.cs), [implementation](Services/CharacterService.cs) and [DTOs](Dtos/Character/) together. The service uses a static list, so changes last only for the process lifetime.

This is a learning snapshot. The service constructs responses with Character objects where the methods declare GetCharacterDto. Map the objects to DTOs before building.
