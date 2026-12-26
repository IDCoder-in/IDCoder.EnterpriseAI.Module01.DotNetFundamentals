# Lab 14 – Handling Exceptions and Creating Custom Exceptions

## 1. Context

A missing SKU or a short stock quantity must reject one order without crashing the nightly batch. If the processor lets an unexpected failure escape, later orders never run. If it swallows every error, finance cannot see why an order failed.

An **exception** is an object that represents a failure. `throw` raises it. `try`/`catch` handles it. `finally` runs whether the operation succeeded or failed.

A **custom exception** names a business failure. `InsufficientStockException` is clearer than a generic `InvalidOperationException` because callers can catch the business case separately from unexpected defects.

Good exception practice in enterprise code:

- Throw when the current method cannot complete its contract.
- Catch when the current layer can recover, translate, or record the failure.
- Include useful data such as SKU, requested quantity, and available quantity.
- Do not use exceptions for ordinary control flow such as a missing optional value that `TryGet` can return.

In this lab the processor completes `ORD-1001`, rejects `ORD-1002` with `InsufficientStockException`, and continues to `ORD-1003`.

## 2. Goal

Create a .NET 10 console application named `OrderExceptionLab`.

When the application runs, it must:

- Complete `ORD-1001`.
- Catch `InsufficientStockException` for `ORD-1002` and print the SKU, requested quantity, and available quantity.
- Continue and complete `ORD-1003`.
- Print a batch summary: 2 completed, 1 rejected.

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
mkdir C:\LearnPath\Module01\Lab14
cd C:\LearnPath\Module01\Lab14
dotnet new console -n OrderExceptionLab -f net10.0
cd OrderExceptionLab
```

### Step 2 – Create InsufficientStockException.cs

```csharp
public sealed class InsufficientStockException : Exception
{
    public string Sku { get; }
    public int Requested { get; }
    public int Available { get; }

    public InsufficientStockException(string sku, int requested, int available)
        : base($"SKU {sku} requested {requested}, available {available}.")
    {
        Sku = sku;
        Requested = requested;
        Available = available;
    }
}
```

The custom exception carries the business data the warehouse needs.

### Step 3 – Create InventoryService.cs

```csharp
public class InventoryService
{
    private readonly Dictionary<string, int> _stock = new(StringComparer.OrdinalIgnoreCase)
    {
        ["SKU-TEA"] = 10,
        ["SKU-MUG"] = 1
    };

    public void Reserve(string sku, int quantity)
    {
        if (!_stock.TryGetValue(sku, out int available))
        {
            throw new InvalidOperationException($"SKU {sku} was not found.");
        }

        if (quantity > available)
        {
            throw new InsufficientStockException(sku, quantity, available);
        }

        _stock[sku] = available - quantity;
    }
}
```

Mug stock starts at `1`, so a request for `2` mugs fails.

### Step 4 – Write Program.cs

```csharp
InventoryService inventory = new();
int completed = 0;
int rejected = 0;

Console.WriteLine("Northwind Retail exception handling lab");
Console.WriteLine();

ProcessOrder("ORD-1001", "Northwind Retail", "SKU-TEA", 2);
ProcessOrder("ORD-1002", "Contoso Cafe", "SKU-MUG", 2);
ProcessOrder("ORD-1003", "Fabrikam Foods", "SKU-MUG", 1);

Console.WriteLine();
Console.WriteLine($"Completed orders: {completed}");
Console.WriteLine($"Rejected orders : {rejected}");

void ProcessOrder(string orderId, string customerName, string sku, int quantity)
{
    try
    {
        inventory.Reserve(sku, quantity);
        completed++;
        Console.WriteLine($"Completed {orderId} for {customerName}: reserved {quantity} of {sku}");
    }
    catch (InsufficientStockException ex)
    {
        rejected++;
        Console.WriteLine($"Rejected {orderId} for {customerName}: {ex.Message}");
        Console.WriteLine($"  SKU={ex.Sku}, Requested={ex.Requested}, Available={ex.Available}");
    }
    catch (Exception ex)
    {
        rejected++;
        Console.WriteLine($"Failed {orderId}: unexpected error {ex.GetType().Name}: {ex.Message}");
    }
}
```

The batch catches the custom exception per order and continues. Unexpected exceptions are also contained so one defect does not hide the summary.

Save the files.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

From the `OrderExceptionLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail exception handling lab

Completed ORD-1001 for Northwind Retail: reserved 2 of SKU-TEA
Rejected ORD-1002 for Contoso Cafe: SKU SKU-MUG requested 2, available 1.
  SKU=SKU-MUG, Requested=2, Available=1
Completed ORD-1003 for Fabrikam Foods: reserved 1 of SKU-MUG

Completed orders: 2
Rejected orders : 1
```

## 7. Verification

1. Run the application.
2. Confirm `ORD-1002` is rejected with requested `2` and available `1`.
3. Confirm `ORD-1003` still completes after the rejection.
4. Confirm the summary is 2 completed and 1 rejected.
5. If the program crashes on `ORD-1002`, the `catch (InsufficientStockException)` block is missing or the thrown type does not match.
