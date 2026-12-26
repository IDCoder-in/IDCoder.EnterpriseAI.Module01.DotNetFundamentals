# Lab 15 – Exploring Reflection and Attributes

## 1. Context

Finance wants a stable audit marker on the order processor type. The marker should travel with the compiled assembly so a support tool can discover which types must be audited, even when the tool was not compiled against the latest processor source.

**Reflection** inspects types at runtime. A program can list properties, read attributes, and invoke methods without hard-coding every type name in advance.

An **attribute** is metadata attached to a type, method, or property. `[Audited("finance")]` does not change pricing by itself. A tool can later find every type that carries that attribute.

Use reflection for tools, serializers, and diagnostics. Do not use it for ordinary order pricing. Direct method calls are clearer and faster.

In this lab you will mark `OrderProcessor` with an `Audited` attribute, discover that attribute with reflection, and print the public members of the processor.

## 2. Goal

Create a .NET 10 console application named `ReflectionAuditLab`.

When the application runs, it must:

- Define `AuditedAttribute` with a `Category` value.
- Mark `OrderProcessor` with `[Audited("finance")]`.
- Use reflection to find audited types in the executing assembly.
- Print the processor type name, audit category, and public methods.
- Invoke `Process` through reflection for order `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module01\Lab15
cd C:\LearnPath\Module01\Lab15
dotnet new console -n ReflectionAuditLab -f net10.0
cd ReflectionAuditLab
```

### Step 2 – Create AuditedAttribute.cs

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class AuditedAttribute : Attribute
{
    public string Category { get; }

    public AuditedAttribute(string category)
    {
        Category = category;
    }
}
```

`AttributeUsage` limits the attribute to classes.

### Step 3 – Create OrderProcessor.cs

```csharp
[Audited("finance")]
public class OrderProcessor
{
    public string Process(string orderId, decimal total)
    {
        return $"Audited order {orderId} with total {total:0.00}";
    }
}
```

### Step 4 – Write Program.cs

```csharp
using System.Reflection;

Console.WriteLine("Northwind Retail reflection and attributes lab");
Console.WriteLine();

Assembly assembly = Assembly.GetExecutingAssembly();
Type[] auditedTypes = assembly
    .GetTypes()
    .Where(type => type.GetCustomAttribute<AuditedAttribute>() is not null)
    .OrderBy(type => type.Name)
    .ToArray();

Console.WriteLine($"Audited types found: {auditedTypes.Length}");

foreach (Type type in auditedTypes)
{
    AuditedAttribute attribute = type.GetCustomAttribute<AuditedAttribute>()!;
    Console.WriteLine($"Type     : {type.FullName}");
    Console.WriteLine($"Category : {attribute.Category}");
    Console.WriteLine("Methods  :");

    foreach (MethodInfo method in type.GetMethods(BindingFlags.Public | BindingFlags.Instance | BindingFlags.DeclaredOnly))
    {
        Console.WriteLine($"- {method.Name}");
    }

    object processor = Activator.CreateInstance(type)!;
    MethodInfo processMethod = type.GetMethod("Process")!;
    object? result = processMethod.Invoke(processor, ["ORD-1001", 32.08m]);
    Console.WriteLine($"Invoke   : {result}");
}
```

`GetCustomAttribute<AuditedAttribute>()` reads the metadata. `Activator.CreateInstance` creates the processor. `Invoke` calls `Process` with order `ORD-1001`.

Save the files.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

From the `ReflectionAuditLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail reflection and attributes lab

Audited types found: 1
Type     : OrderProcessor
Category : finance
Methods  :
- Process
Invoke   : Audited order ORD-1001 with total 32.08
```

## 7. Verification

1. Run the application.
2. Confirm that one audited type is found.
3. Confirm that the category is `finance`.
4. Confirm that reflection invokes `Process` and prints total `32.08`.
5. Remove `[Audited("finance")]` from `OrderProcessor`, rebuild, and run again. The lab must print `Audited types found: 0`. Restore the attribute and rebuild.
