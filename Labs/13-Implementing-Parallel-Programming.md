# Lab 13 – Implementing Parallel Programming

## 1. Context

At the end of the day, Northwind Retail prices hundreds of orders. Each order total is independent: the tea-and-mug total for `ORD-1001` does not depend on the Contoso Cafe order. Independent CPU work can run on more than one core at the same time.

**Parallel programming** splits work across threads so the process can use multiple CPU cores. In .NET, `Parallel.ForEach` is a common way to process a collection in parallel.

Parallel code is useful for CPU-bound work. It is the wrong tool for waiting on a single file or HTTP call. That waiting belongs to async I/O from Lab 12.

Parallel loops introduce a shared-state risk. If every worker adds to the same `decimal total` without synchronization, updates can be lost. Use a thread-safe approach such as `lock`, `Interlocked`, or a concurrent collection.

In this lab you will price six warehouse orders in parallel, protect the revenue total with `lock`, and print each order result. Because parallel workers finish in an unpredictable order, the verification checks totals and counts rather than a fixed print order.

## 2. Goal

Create a .NET 10 console application named `ParallelPricingLab`.

When the application runs, it must:

- Price six orders with `Parallel.ForEach`.
- Print one result line per order, including order ID and total.
- Protect the shared completed-revenue total with `lock`.
- Print processed count `6`.
- Print completed revenue `96.24`.

The six order totals are `32.08`, `14.16`, `13.50`, `25.00`, `7.08`, and `4.42`. Their sum is `96.24`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor
- A machine with .NET parallel support, which is included in the .NET runtime

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module01\Lab13
cd C:\LearnPath\Module01\Lab13
dotnet new console -n ParallelPricingLab -f net10.0
cd ParallelPricingLab
```

### Step 2 – Create SalesOrder.cs

```csharp
public sealed record SalesOrder(string OrderId, string CustomerName, decimal Total);
```

### Step 3 – Write Program.cs

```csharp
List<SalesOrder> orders =
[
    new("ORD-1001", "Northwind Retail", 32.08m),
    new("ORD-1002", "Contoso Cafe", 14.16m),
    new("ORD-1003", "Fabrikam Foods", 13.50m),
    new("ORD-1004", "Northwind Retail", 25.00m),
    new("ORD-1005", "Contoso Cafe", 7.08m),
    new("ORD-1006", "Fabrikam Foods", 4.42m)
];

object sync = new();
decimal completedRevenue = 0m;
int processedCount = 0;
List<string> resultLines = [];

Console.WriteLine("Northwind Retail parallel pricing lab");
Console.WriteLine($"Processor count: {Environment.ProcessorCount}");
Console.WriteLine();

Parallel.ForEach(orders, order =>
{
    decimal pricedTotal = PriceOrder(order);

    lock (sync)
    {
        completedRevenue += pricedTotal;
        processedCount++;
        resultLines.Add($"{order.OrderId} | {order.CustomerName} | {pricedTotal:0.00}");
    }
});

foreach (string line in resultLines.OrderBy(line => line))
{
    Console.WriteLine(line);
}

Console.WriteLine();
Console.WriteLine($"Processed orders : {processedCount}");
Console.WriteLine($"Completed revenue: {completedRevenue:0.00}");

static decimal PriceOrder(SalesOrder order)
{
    decimal tax = Math.Round(order.Total * 0.00m, 2);
    return order.Total + tax;
}
```

`Parallel.ForEach` may run several `PriceOrder` calls at the same time. The `lock` block makes the revenue update, count update, and result capture atomic. After the parallel loop finishes, the program sorts the result lines so the console output is stable.

`PriceOrder` currently adds zero tax. The method is the CPU-bound pricing step that later labs can extend.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `ParallelPricingLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

The processor count depends on the machine. The order lines are sorted, so they appear in ID order.

```text
Northwind Retail parallel pricing lab
Processor count: 8

ORD-1001 | Northwind Retail | 32.08
ORD-1002 | Contoso Cafe | 14.16
ORD-1003 | Fabrikam Foods | 13.50
ORD-1004 | Northwind Retail | 25.00
ORD-1005 | Contoso Cafe | 7.08
ORD-1006 | Fabrikam Foods | 4.42

Processed orders : 6
Completed revenue: 96.24
```

## 7. Verification

1. Run the application twice.
2. Confirm that both runs print `Processed orders : 6` and `Completed revenue: 96.24`.
3. Confirm that all six order IDs appear.
4. Temporarily remove the `lock` and run the lab several times. The revenue may become incorrect because parallel updates race. Restore the `lock` before you finish.
5. If the processed count is less than `6`, an exception inside the parallel loop stopped some work. Check `PriceOrder` and the order list.
