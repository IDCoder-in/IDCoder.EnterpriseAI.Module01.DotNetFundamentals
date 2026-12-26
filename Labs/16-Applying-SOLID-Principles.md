# Lab 16 – Applying SOLID Principles in a Business Application

## 1. Context

Northwind Retail needs a small order-processing application that validates an order, reserves inventory, prices the order, and writes a receipt. If one class constructs the inventory store, tax rules, and file writer itself, every warehouse change rewrites that class. Tests also become hard because the class cannot run without the real file system.

**SOLID** is a set of five design principles:

- **S – Single Responsibility**: a class should have one reason to change. Validation, inventory, pricing, and receipt writing change for different reasons, so they belong in different types.
- **O – Open/Closed**: types should be open for extension and closed for modification. A new pricing rule should be a new class, not an edit to a growing `if` chain.
- **L – Liskov Substitution**: a derived type must be usable wherever the base type is expected. A `GoldCustomerPricing` rule must honor the `IPricingRule` contract.
- **I – Interface Segregation**: clients should not depend on methods they do not use. The processor needs `Reserve`, not a large warehouse interface that also exports spreadsheets.
- **D – Dependency Inversion**: high-level policy should depend on abstractions. `OrderProcessor` depends on `IInventoryStore` and `IPricingRule`, not on a concrete file or a concrete discount class.

In this lab you will build that design for order `ORD-1001` and print a completed receipt with total `32.08`.

## 2. Goal

Create a .NET 10 console application named `SolidOrderLab`.

When the application runs, it must:

- Validate order `ORD-1001` for customer `CUST-01`.
- Reserve 2 units of `SKU-TEA` and 1 unit of `SKU-MUG`.
- Price the order at `32.08` with standard pricing.
- Write `output\ORD-1001-receipt.txt`.
- Print `Completed ORD-1001 | total 32.08`.
- Keep validation, inventory, pricing, receipt writing, and orchestration in separate types.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor
- Permission to create files in the lab folder

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module01\Lab16
cd C:\LearnPath\Module01\Lab16
dotnet new console -n SolidOrderLab -f net10.0
cd SolidOrderLab
```

### Step 2 – Create the order models

Create `OrderLine.cs`:

```csharp
public sealed record OrderLine(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal LineTotal => Quantity * UnitPrice;
}
```

Create `SalesOrder.cs`:

```csharp
public sealed class SalesOrder
{
    public string OrderId { get; }
    public string CustomerId { get; }
    public string CustomerName { get; }
    public IReadOnlyList<OrderLine> Lines { get; }

    public SalesOrder(string orderId, string customerId, string customerName, IReadOnlyList<OrderLine> lines)
    {
        OrderId = orderId;
        CustomerId = customerId;
        CustomerName = customerName;
        Lines = lines;
    }
}
```

### Step 3 – Create the abstractions

Create `IOrderValidator.cs`:

```csharp
public interface IOrderValidator
{
    void Validate(SalesOrder order);
}
```

Create `IInventoryStore.cs`:

```csharp
public interface IInventoryStore
{
    void Reserve(string sku, int quantity);
}
```

Create `IPricingRule.cs`:

```csharp
public interface IPricingRule
{
    decimal CalculateTotal(SalesOrder order);
}
```

Create `IReceiptWriter.cs`:

```csharp
public interface IReceiptWriter
{
    void Write(SalesOrder order, decimal total);
}
```

These small interfaces apply Interface Segregation and Dependency Inversion.

### Step 4 – Create the implementations

Create `OrderValidator.cs`:

```csharp
public sealed class OrderValidator : IOrderValidator
{
    public void Validate(SalesOrder order)
    {
        if (string.IsNullOrWhiteSpace(order.OrderId))
        {
            throw new InvalidOperationException("Order ID is required.");
        }

        if (order.Lines.Count == 0)
        {
            throw new InvalidOperationException("An order must contain at least one line.");
        }

        foreach (OrderLine line in order.Lines)
        {
            if (line.Quantity <= 0)
            {
                throw new InvalidOperationException($"SKU {line.Sku} must have a positive quantity.");
            }
        }
    }
}
```

Create `InMemoryInventoryStore.cs`:

```csharp
public sealed class InMemoryInventoryStore : IInventoryStore
{
    private readonly Dictionary<string, int> _stock = new(StringComparer.OrdinalIgnoreCase)
    {
        ["SKU-TEA"] = 10,
        ["SKU-MUG"] = 2
    };

    public void Reserve(string sku, int quantity)
    {
        if (!_stock.TryGetValue(sku, out int available) || quantity > available)
        {
            throw new InvalidOperationException($"Cannot reserve {quantity} of {sku}.");
        }

        _stock[sku] = available - quantity;
    }
}
```

Create `StandardPricingRule.cs`:

```csharp
public sealed class StandardPricingRule : IPricingRule
{
    public decimal CalculateTotal(SalesOrder order)
    {
        return order.Lines.Sum(line => line.LineTotal);
    }
}
```

Create `FileReceiptWriter.cs`:

```csharp
public sealed class FileReceiptWriter : IReceiptWriter
{
    private readonly string _outputFolder;

    public FileReceiptWriter(string outputFolder)
    {
        _outputFolder = outputFolder;
    }

    public void Write(SalesOrder order, decimal total)
    {
        Directory.CreateDirectory(_outputFolder);
        string path = Path.Combine(_outputFolder, $"{order.OrderId}-receipt.txt");

        using StreamWriter writer = new(path, append: false);
        writer.WriteLine($"Order: {order.OrderId}");
        writer.WriteLine($"Customer: {order.CustomerId} | {order.CustomerName}");
        foreach (OrderLine line in order.Lines)
        {
            writer.WriteLine($"{line.Sku} | qty {line.Quantity} | line {line.LineTotal:0.00}");
        }
        writer.WriteLine($"Total: {total:0.00}");
    }
}
```

Each class has one responsibility.

### Step 5 – Create OrderProcessor.cs

```csharp
public sealed class OrderProcessor
{
    private readonly IOrderValidator _validator;
    private readonly IInventoryStore _inventory;
    private readonly IPricingRule _pricing;
    private readonly IReceiptWriter _receipts;

    public OrderProcessor(
        IOrderValidator validator,
        IInventoryStore inventory,
        IPricingRule pricing,
        IReceiptWriter receipts)
    {
        _validator = validator;
        _inventory = inventory;
        _pricing = pricing;
        _receipts = receipts;
    }

    public decimal Process(SalesOrder order)
    {
        _validator.Validate(order);

        foreach (OrderLine line in order.Lines)
        {
            _inventory.Reserve(line.Sku, line.Quantity);
        }

        decimal total = _pricing.CalculateTotal(order);
        _receipts.Write(order, total);
        return total;
    }
}
```

`OrderProcessor` orchestrates the use case and depends only on abstractions. A gold-customer pricing rule can replace `StandardPricingRule` without changing the processor. That is Open/Closed and Liskov Substitution.

### Step 6 – Write Program.cs

```csharp
SalesOrder order = new(
    "ORD-1001",
    "CUST-01",
    "Northwind Retail",
    [
        new OrderLine("SKU-TEA", 2, 12.50m),
        new OrderLine("SKU-MUG", 1, 7.08m)
    ]);

OrderProcessor processor = new(
    new OrderValidator(),
    new InMemoryInventoryStore(),
    new StandardPricingRule(),
    new FileReceiptWriter("output"));

Console.WriteLine("Northwind Retail SOLID order lab");
decimal total = processor.Process(order);
Console.WriteLine($"Completed {order.OrderId} | total {total:0.00}");
Console.WriteLine($"Receipt written to {Path.GetFullPath(Path.Combine("output", "ORD-1001-receipt.txt"))}");
```

`Program.cs` is the composition root. It creates the concrete classes and injects them into the processor.

Save all files.

### Step 7 – Build

```powershell
dotnet build
```

## 5. Execution

From the `SolidOrderLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

The full receipt path depends on your folder.

```text
Northwind Retail SOLID order lab
Completed ORD-1001 | total 32.08
Receipt written to C:\LearnPath\Module01\Lab16\SolidOrderLab\output\ORD-1001-receipt.txt
```

The receipt file contains:

```text
Order: ORD-1001
Customer: CUST-01 | Northwind Retail
SKU-TEA | qty 2 | line 25.00
SKU-MUG | qty 1 | line 7.08
Total: 32.08
```

## 7. Verification

1. Run the application.
2. Confirm the console prints `Completed ORD-1001 | total 32.08`.
3. Read the receipt:

```powershell
Get-Content .\output\ORD-1001-receipt.txt
```

4. Confirm the receipt total is `32.08`.
5. Confirm that `OrderProcessor` does not create `InMemoryInventoryStore` or `FileReceiptWriter` itself. Those objects are passed into the constructor.
6. If the processor constructs its own dependencies, Dependency Inversion is broken. Move construction back to `Program.cs`.
