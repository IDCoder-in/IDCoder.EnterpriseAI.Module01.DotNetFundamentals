# Lab 01 – Understanding .NET Architecture, CLR and Program Execution

## 1. Context

Northwind Retail is preparing an order-processing service that must run on a developer laptop today and on a warehouse server later. Before the team writes pricing rules, they need a shared understanding of what actually happens when a C# program starts.

.NET is the application platform. The **SDK** contains the compiler and tools that build your code. The **runtime** is the software that executes the compiled application. Inside the runtime, the **Common Language Runtime (CLR)** loads assemblies, checks type safety, manages memory, and starts your `Main` method.

C# source code is not executed directly by the CPU. The compiler translates `Program.cs` into **Intermediate Language (IL)** and stores that IL in an assembly, typically a `.dll` file. When the process starts, the CLR loads the assembly. The first time a method runs, the **Just-In-Time (JIT)** compiler translates that method's IL into machine code for the current CPU. Later calls reuse the machine code until the process exits.

Two related terms appear in enterprise .NET work:

- **CTS (Common Type System)** defines the types that .NET languages share, such as `System.Int32` and `System.String`.
- **CLS (Common Language Specification)** is the public subset of CTS that other .NET languages can consume safely.

This architecture matters because an order library compiled on Windows can run on another machine that has a compatible .NET runtime. The warehouse host does not need the original C# files. It needs the assembly and the runtime.

In this lab you will build a small inspection console for Northwind Retail. The program prints the runtime that will execute order code, the assembly that was loaded, and evidence that the process is running on .NET 10.

## 2. Goal

Create a .NET 10 console application named `RuntimeInspector`.

When the application runs, it must:

- Print a Northwind Retail banner.
- Print the .NET runtime description, which must start with `.NET 10`.
- Print the operating system, process architecture, and runtime directory.
- Print the entry assembly name and the loaded assembly location.
- Print the target framework name stored in the assembly.
- Confirm that the process is using the CoreCLR runtime.

## 3. Prerequisites

Install the following software before you start:

- .NET 10 SDK
- A terminal such as PowerShell
- Visual Studio 2022, Visual Studio Code, or another C# editor

Confirm the SDK from any folder:

```powershell
dotnet --version
```

The version must start with `10.`. If it does not, install the .NET 10 SDK and open a new terminal.

You should be able to create folders, open a terminal in a folder, and paste commands. No previous .NET project is required. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create a working folder

Create a folder for this lab so the project files stay together.

```powershell
mkdir C:\LearnPath\Module01\Lab01
cd C:\LearnPath\Module01\Lab01
```

You may choose a different parent folder. Keep the remaining commands in the folder you created.

This step matters because `dotnet new` writes project files into the current directory.

### Step 2 – Create the console project

Create a .NET 10 console application named `RuntimeInspector`.

```powershell
dotnet new console -n RuntimeInspector -f net10.0
cd RuntimeInspector
```

`dotnet new console` creates:

- `RuntimeInspector.csproj` – project file that targets .NET 10
- `Program.cs` – entry point of the application

Open `RuntimeInspector.csproj` and confirm that it contains:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

`TargetFramework` `net10.0` tells the SDK to compile for .NET 10. `OutputType` `Exe` tells the SDK to produce a runnable application.

### Step 3 – Replace Program.cs with the inspection program

Open `Program.cs`. Delete the template contents. Paste the following complete program.

```csharp
using System.Reflection;
using System.Runtime.InteropServices;
using System.Runtime.Versioning;

Console.WriteLine("Northwind Retail runtime inspection");
Console.WriteLine("Purpose: confirm the runtime that will execute order processing.");
Console.WriteLine();

Assembly entryAssembly = Assembly.GetExecutingAssembly();
TargetFrameworkAttribute? frameworkAttribute =
    entryAssembly.GetCustomAttribute<TargetFrameworkAttribute>();

Console.WriteLine($"Runtime description : {RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"Environment version : {Environment.Version}");
Console.WriteLine($"Operating system    : {RuntimeInformation.OSDescription}");
Console.WriteLine($"Process architecture: {RuntimeInformation.ProcessArchitecture}");
Console.WriteLine($"Runtime directory   : {RuntimeEnvironment.GetRuntimeDirectory()}");
Console.WriteLine($"Entry assembly      : {entryAssembly.GetName().Name}");
Console.WriteLine($"Assembly location   : {entryAssembly.Location}");
Console.WriteLine($"Target framework    : {frameworkAttribute?.FrameworkName ?? "unknown"}");
Console.WriteLine($"Is CoreCLR          : {RuntimeInformation.FrameworkDescription.StartsWith(".NET", StringComparison.Ordinal)}");
Console.WriteLine();
Console.WriteLine("Execution path:");
Console.WriteLine("1. C# source in Program.cs is compiled to IL.");
Console.WriteLine("2. IL is stored in RuntimeInspector.dll.");
Console.WriteLine("3. The CLR loads the assembly and JIT-compiles methods on first use.");
Console.WriteLine("4. Main writes this inspection report for the warehouse host.");
```

Important lines:

- `RuntimeInformation.FrameworkDescription` reports the runtime that is executing the process, for example `.NET 10.0.16`.
- `Assembly.GetExecutingAssembly()` returns the assembly that contains this program. That assembly is the compiled result of your C# files.
- `TargetFrameworkAttribute` records the framework the project was built for, such as `.NETCoreApp,Version=v10.0`.
- `RuntimeEnvironment.GetRuntimeDirectory()` shows where the runtime files live on disk.

Save `Program.cs`.

This program is the implementation for the lab. It does not process orders yet. It proves which runtime will later execute order-processing code.

### Step 4 – Build the project

Compile the application so the SDK produces IL in an assembly.

```powershell
dotnet build
```

A successful build creates files under `bin\Debug\net10.0\`, including:

- `RuntimeInspector.dll` – the assembly that contains IL
- `RuntimeInspector.runtimeconfig.json` – runtime settings, including the target framework

The `.dll` is the file the CLR loads. The C# source is not required at execution time.

## 5. Execution

Run these commands from the `RuntimeInspector` project folder, the folder that contains `RuntimeInspector.csproj`.

```powershell
dotnet --version
dotnet build
dotnet run
```

`dotnet run` builds the project if needed, then starts the application on the installed .NET runtime.

If you prefer to run the compiled assembly directly:

```powershell
dotnet bin\Debug\net10.0\RuntimeInspector.dll
```

## 6. Expected Output

The exact OS text, runtime directory, and assembly path depend on your machine. The runtime description must start with `.NET 10`. A typical Windows result looks like this:

```text
Northwind Retail runtime inspection
Purpose: confirm the runtime that will execute order processing.

Runtime description : .NET 10.0.16
Environment version : 10.0.16
Operating system    : Microsoft Windows 10.0.26300
Process architecture: X64
Runtime directory   : C:\Program Files\dotnet\shared\Microsoft.NETCore.App\10.0.16\
Entry assembly      : RuntimeInspector
Assembly location   : C:\LearnPath\Module01\Lab01\RuntimeInspector\bin\Debug\net10.0\RuntimeInspector.dll
Target framework    : .NETCoreApp,Version=v10.0
Is CoreCLR          : True

Execution path:
1. C# source in Program.cs is compiled to IL.
2. IL is stored in RuntimeInspector.dll.
3. The CLR loads the assembly and JIT-compiles methods on first use.
4. Main writes this inspection report for the warehouse host.
```

## 7. Verification

Confirm the lab succeeded with these checks.

1. The SDK version starts with `10.`:

```powershell
dotnet --version
```

2. The runtime list includes .NET 10:

```powershell
dotnet --list-runtimes
```

Look for a line similar to `Microsoft.NETCore.App 10.0.16`.

3. The compiled assembly exists:

```powershell
Test-Path .\bin\Debug\net10.0\RuntimeInspector.dll
```

The result must be `True`.

4. The program output contains all of the following:

- `Northwind Retail runtime inspection`
- `Runtime description : .NET 10.`
- `Entry assembly      : RuntimeInspector`
- `Target framework    : .NETCoreApp,Version=v10.0`
- `Is CoreCLR          : True`

5. If `Runtime description` shows `.NET 8` or another version, the process did not run on .NET 10. Rebuild with the .NET 10 SDK and run `dotnet run` again from the project folder.
