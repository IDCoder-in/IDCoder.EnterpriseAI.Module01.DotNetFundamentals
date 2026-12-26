# Lab 08 – Working with Interfaces and Abstract Classes

## 1. Context

Northwind Retail calculates shipping in more than one way. Counter orders use standard ground shipping. Priority wholesale orders use express shipping. The order processor should ask for a shipping cost without knowing which carrier rule is in use.

An **interface** defines a contract. `IShippingCalculator` can declare `Calculate(decimal merchandiseTotal)` and say nothing about how the cost is computed. Any class can implement the interface.

An **abstract class** is a base class that cannot be instantiated. It can store shared state and provide shared methods, while requiring derived classes to fill in the missing rule. `ShippingCalculator` can store the carrier name and force each derived class to implement `Calculate`.

Use an interface when unrelated types must offer the same capability. Use an abstract class when related types share data and a common algorithm, but one step varies.

In this lab the order processor depends on `IShippingCalculator`. Standard and express calculators inherit from an abstract base class and implement the interface through that base. The processor can price order `ORD-1001` with either rule.

## 2. Goal

Create a .NET 10 console application named `ShippingContractsLab`.

When the application runs, it must:

- Price order `ORD-1001` with merchandise total `32.08`.
- Calculate standard shipping as `5.00` when the merchandise total is below `50.00`.
- Calculate express shipping as `12.50`.
- Print both quotes through a method that accepts `IShippingCalculator`.
- Prevent creating the abstract `ShippingCalculator` directly. The lab demonstrates this by never constructing that type.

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
mkdir C:\LearnPath\Module01\Lab08
cd C:\LearnPath\Module01\Lab08
dotnet new console -n ShippingContractsLab -f net10.0
cd ShippingContractsLab
```

### Step 2 – Create IShippingCalculator.cs

```csharp
public interface IShippingCalculator
{
    string CarrierName { get; }
    decimal Calculate(decimal merchandiseTotal);
}
```

The interface is the contract used by the order processor.

### Step 3 – Create ShippingCalculator.cs

```csharp
public abstract class ShippingCalculator : IShippingCalculator
{
    public string CarrierName { get; }

    protected ShippingCalculator(string carrierName)
    {
        CarrierName = carrierName;
    }

    public abstract decimal Calculate(decimal merchandiseTotal);

    public void PrintQuote(string orderId, decimal merchandiseTotal)
    {
        decimal shipping = Calculate(merchandiseTotal);
        Console.WriteLine($"{CarrierName} quote for {orderId}");
        Console.WriteLine($"Merchandise : {merchandiseTotal:0.00}");
        Console.WriteLine($"Shipping    : {shipping:0.00}");
        Console.WriteLine($"Order total : {merchandiseTotal + shipping:0.00}");
    }
}
```

The abstract class implements the interface, stores the carrier name, and leaves `Calculate` for derived classes.

### Step 4 – Create the concrete calculators

Create `StandardShippingCalculator.cs`:

```csharp
public sealed class StandardShippingCalculator : ShippingCalculator
{
    public StandardShippingCalculator()
        : base("Standard Ground")
    {
    }

    public override decimal Calculate(decimal merchandiseTotal)
    {
        return merchandiseTotal >= 50.00m ? 0.00m : 5.00m;
    }
}
```

Create `ExpressShippingCalculator.cs`:

```csharp
public sealed class ExpressShippingCalculator : ShippingCalculator
{
    public ExpressShippingCalculator()
        : base("Express Courier")
    {
    }

    public override decimal Calculate(decimal merchandiseTotal)
    {
        return 12.50m;
    }
}
```

### Step 5 – Write Program.cs

```csharp
Console.WriteLine("Northwind Retail shipping contracts lab");
Console.WriteLine();

string orderId = "ORD-1001";
decimal merchandiseTotal = 32.08m;

IShippingCalculator standard = new StandardShippingCalculator();
IShippingCalculator express = new ExpressShippingCalculator();

PrintQuote(standard, orderId, merchandiseTotal);
Console.WriteLine();
PrintQuote(express, orderId, merchandiseTotal);

static void PrintQuote(IShippingCalculator calculator, string orderId, decimal merchandiseTotal)
{
    if (calculator is ShippingCalculator sharedCalculator)
    {
        sharedCalculator.PrintQuote(orderId, merchandiseTotal);
        return;
    }

    decimal shipping = calculator.Calculate(merchandiseTotal);
    Console.WriteLine($"{calculator.CarrierName}: {shipping:0.00}");
}
```

`PrintQuote` depends on the interface. The abstract class supplies the shared print format.

Save all files.

### Step 6 – Build

```powershell
dotnet build
```

## 5. Execution

From the `ShippingContractsLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail shipping contracts lab

Standard Ground quote for ORD-1001
Merchandise : 32.08
Shipping    : 5.00
Order total : 37.08

Express Courier quote for ORD-1001
Merchandise : 32.08
Shipping    : 12.50
Order total : 44.58
```

## 7. Verification

1. Run the application.
2. Confirm standard shipping is `5.00` and the order total is `37.08`.
3. Confirm express shipping is `12.50` and the order total is `44.58`.
4. Temporarily add `ShippingCalculator calculator = new ShippingCalculator("Test");` to `Program.cs` and build. The compiler must reject that line because `ShippingCalculator` is abstract. Remove the line and rebuild.
5. If `PrintQuote` cannot accept both calculators, one of the concrete classes does not inherit from `ShippingCalculator` or the abstract class does not implement `IShippingCalculator`.
