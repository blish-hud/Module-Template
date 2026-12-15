# Blish HUD Module Template for Visual Studio

[![](https://img.shields.io/badge/Release-ModuleTemplateDeployment.vsix-Blue)](https://github.com/blish-hud/Module-Template/releases)
[![Discord](https://img.shields.io/badge/Join_Our_Discord-??module_discussion-Green)](https://discord.gg/HzAV82d)

## Overview

This package, once installed, adds a new project type to Visual Studio to help with creating .NET 10 Blish HUD modules.

Instructions for creating a module without using this template can be found below.

You can review our [example module](https://github.com/blish-hud/Example-Blish-HUD-Module/blob/master/README.md) (note: the example module targets an older .NET Framework version - the instructions below will be your best source when you are first getting started making a module).

## Prerequisites

- [Visual Studio 2022 / 2026](https://visualstudio.microsoft.com/vs/) with the `.NET desktop development` workload installed.
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (version `10.0.100` or newer). Install this manually if it is not already available in the Visual Studio Installer, then verify with `dotnet --list-sdks`.
- A .NET 10 build of Blish HUD. The project references the `BlishHUD` NuGet package; update the version in `ModuleTemplate.csproj` if you are using a different build.

### Using a Local Blish HUD 1.4.0 Build

If `BlishHUD` version `1.4.0` is not yet available on nuget.org, you can build a local NuGet package from the Blish HUD `feat/net10` branch:

1. Clone Blish HUD and switch to the .NET 10 branch:
   ```powershell
   git clone https://github.com/blish-hud/Blish-HUD.git
   cd Blish-HUD
   git switch feat/net10
   ```
2. Build the NuGet package into a local folder:
   ```powershell
   dotnet pack "Blish HUD/Blish HUD.csproj" -c Release -p:VERSIONED_BUILD=1.4.0 -p:Platform=x64 -o local-nuget
   ```
3. Add that folder as a NuGet package source in Visual Studio:
   - Open `Tools` -> `NuGet Package Manager` -> `Package Manager Settings`.
   - Go to `Package Sources`, click `+`, and add a source named `Blish HUD Local` pointing to `<path-to-Blish-HUD>\local-nuget`.
   - Make sure the new source is checked and click `OK`.
   - Alternatively, add it from the command line:
     ```powershell
     dotnet nuget add source "<path-to-Blish-HUD>\local-nuget" --name "Blish HUD Local"
     ```
4. Restore and build your module. With the local source enabled, `BlishHUD` `1.4.0` will be restored from your local build.

## Module Workflow

Use either step A or step B below based on your preference.  Do not perform both sets of instructions.

### A. Setup Using the Module Template

1. Download `ModuleTemplateDeployment.vsix` from [Releases](https://github.com/blish-hud/Module-Template/releases) and install it by double-clicking the file (or run it with the Visual Studio Installer / `VSIXInstaller.exe`). Restart Visual Studio after installation.
2. Create a new project in Visual Studio using the template.
   - *Note: When doing this, you **must** select "Place solution and project in the same directory" while on the "Configure your new project" step of the project wizard.*
3. Restore the NuGet packages. With `Allow NuGet to download missing packages` and `Automatically check for missing packages during build in Visual Studio` enabled in `Tools` -> `NuGet Package Manager` -> `Package Manager Settings` -> `General`, this happens automatically on build. You can also run `dotnet restore` or `Update-Package -reinstall` in the Package Manager Console.

### B. Setup Without the Module Template

1. Create a new .NET Class Library project targeting `net10.0-windows` and `x64`.
2. Add a reference to the latest .NET 10 version of Blish HUD to your project (`dotnet add package BlishHUD --version 1.4.0` or `Install-Package BlishHUD`).
3. Ensure the Blish HUD and all dependent references have **Copy Local** set to **False** in the properties of the reference (or `Private="false"` on the `PackageReference` in the project file).
   - If you don't do this, your module will package these assemblies with your module.
     - This will make your modules unnecessarily large (it'll contain the entire Blish HUD assembly!).
     - Blish HUD will already have all of these assemblies loaded (since it naturally depends on them), so you don't need to include them.

### Update Your Manifest

1. Most importantly, ensure that the "package" attribute in your *manifest.json* matches your projects assembly name.  If this is not done, your module will fail to enable.
2. Ensure the `bh.blishhud` dependency in *manifest.json* matches the version of Blish HUD you are targeting (for example `>=1.4.0`).
3. [Review the manifest format (currently v1)](https://github.com/blish-hud/manifest.json/blob/master/manifest-v1.md) for other manifest options.

If you have problems getting the "package" attribute correct, open your module's .bhm with a utility such as 7-Zip and check to see what the compiled .dll file is named inside of it.  This is what the value of your "package" attribute should be set to.

### Debugging Your Module

The template includes two debug launch profiles: **Run with Blish HUD**, which runs `C:\Projects\Blish.HUD\Blish HUD.exe` with `--debug --module "C:\Projects\<ProjectName>\bin\x64\Debug\net10.0-windows\<ProjectName>.bhm"`, and **Run with Powershell HUD**, which adds `-p powershell -w ConsoleWindowClass`.

> **Note:** Both paths — the Blish HUD executable path (`C:\Projects\Blish.HUD\Blish HUD.exe`) and the module output path (`C:\Projects\<ProjectName>\...`) — are defaults that might need to be adjusted in `Properties\launchSettings.json` (or the **Debug** settings) depending on where Blish HUD and your module are located.

1. In your module's **Debug** settings, set the **Start action** to *Start external program* and specify the path of **Blish HUD.exe**.
2. Under the same settings, set **Command line arguments** to `--debug --module "C:\Projects\<ProjectName>\bin\x64\Debug\net10.0-windows\<ProjectName>.bhm"`

By default, you should now be able to run your application - it'll generate the *.bhm* file automatically for you when the project is built.  The command line arguments you specified will launch Blish HUD and allow you to debug your module (the debugger will be attached).

As long as your project generates a PDB file, it will be packaged into your bhm and loaded by the module loader at runtime.

If your project contains references to assemblies that Blish HUD will not already have loaded, these will need to be copied locally (which is the default behavior) or embedded into your module assembly using ILMerge or Costura.Fody.  Assemblies that are copied locally will be packaged into the bhm and, when referenced by your module, Blish HUD will automatically attempt to load their assembly.
