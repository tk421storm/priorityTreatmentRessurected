# Building Priority Treatment Ressurected

## Building

The game assemblies come from the `Krafs.Rimworld.Ref` NuGet package for every version, so each version builds
whatever version the RimWorld install is on. Needs the .NET 10 SDK (`dotnet --list-sdks`).
Harmony comes from the Workshop (2009463077), from its `<version>\Assemblies` folder.

| Game | Project | Command |
|---|---|---|
| 1.7 onwards (.NET 10) | `PriorityTreatmentRessurected.1.7.csproj` | `dotnet build PriorityTreatmentRessurected.1.7.csproj -c 1.7` |
| 1.4 to 1.6 (.NET Framework 4.8) | `PriorityTreatmentRessurected.csproj` | `dotnet build PriorityTreatmentRessurected.csproj -c 1.6` |

Run from this folder. The DLL and pdb are written to `<version>\Assemblies\`, and each configuration defines
`v1_x` (`v1_6`, `v1_7`...). Pass `-p:RimWorldRefVersion=...` to build against another package version.
`..\BuildForTesting.ps1` builds all the mods at once.

Visual Studio 2022 cannot build these projects (they need the .NET SDK and MSBuild 18); use the commands
above or Visual Studio 2026.

To add a new game version: add it to `<Configurations>` in the right project, with a matching
`<PropertyGroup Condition="'$(Configuration)' == '1.8'">` holding `v1_8` in `DefineConstants` and the
`RimWorldRefVersion` to build against.
