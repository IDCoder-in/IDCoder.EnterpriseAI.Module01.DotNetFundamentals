# Lab 11 – Performing Data Operations Using LINQ

## 1. Context

Finance asks for three answers from the daily order list: which orders completed, what revenue those orders produced, and which customer spent the most. A handwritten loop can answer each question, but the intent is easy to lose in counters and temporary lists.

**LINQ (Language Integrated Query)** lets you query collections in C#. The same operators work on lists, arrays, and later on databases through providers such as EF Core.

Common operators:

- `Where` filters items.
- `Select` projects a new shape.
- `OrderBy` sorts.
- `GroupBy` groups items that share a key.
- `Sum`, `Count`, and `Max` aggregate values.

LINQ queries are deferred until you enumerate them, unless you call an operator such as `ToList()` or `Sum()`. Deferred execution means the query runs when you read the results.

In this lab you will query three sample orders for Northwind Retail, Contoso Cafe, and Fabrikam Foods. You will list completed orders, calculate completed revenue, and find the top customer.

## 2. Goal

Create a .NET 10 console application named `OrderLinqLab`.

When the application runs, it must:

- Load orders `ORD-1001`, `ORD-1002`, and `ORD-1003`.
- Print only completed orders.
- Print completed revenue `45.58`.
- Print the top completed customer `Northwind Retail` with spend `32.08`.
- Print a SKU sales summary for completed orders.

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
mkdir C:\LearnPath\Module01\Lab11
cd C:\LearnPath\Module01\Lab11
dotnet new console -n OrderLinqLab -f net10.0
cd OrderLinqLab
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
    public string CustomerName { get; }
    public string Status { get; }
    public IReadOnlyList<OrderLine> Lines { get; }

    public SalesOrder(string orderId, string customerName, string status, IReadOnlyList<OrderLine> lines)
    {
        OrderId = orderId;
        CustomerName = customerName;
        Status = status;
        Lines = lines;
    }

    public decimal Total => Lines.Sum(line => line.LineTotal);
}
```

### Step 3 – Write Program.cs

```csharp
List<SalesOrder> orders =
[
    new("ORD-1001", "Northwind Retail", "Completed",
    [
        new OrderLine("SKU-TEA", 2, 12.50m),
        new OrderLine("SKU-MUG", 1, 7.08m)
    ]),
    new("ORD-1002", "Contoso Cafe", "Rejected",
    [
        new OrderLine("SKU-MUG", 2, 7.08m)
    ]),
    new("ORD-1003", "Fabrikam Foods", "Completed",
    [
        new OrderLine("SKU-TEA", 1, 12.50m),
        new OrderLine("SKU-MUG", 1, 1.00m)
    ])
];

Console.WriteLine("Northwind Retail LINQ lab");
Console.WriteLine();

List<SalesOrder> completedOrders = orders
    .Where(order => order.Status == "Completed")
    .OrderBy(order => order.OrderId)
    .ToList();

Console.WriteLine("Completed orders");
foreach (SalesOrder order in completedOrders)
{
    Console.WriteLine($"{order.OrderId} | {order.CustomerName} | {order.Total:0.00}");
}

decimal completedRevenue = completedOrders.Sum(order => order.Total);
Console.WriteLine();
Console.WriteLine($"Completed revenue: {completedRevenue:0.00}");

var topCustomer = completedOrders
    .GroupBy(order => order.CustomerName)
    .Select(group => new
    {
        CustomerName = group.Key,
        Spend = group.Sum(order => order.Total)
    })
    .OrderByDescending(item => item.Spend)
    .First();

Console.WriteLine($"Top customer: {topCustomer.CustomerName} | {topCustomer.Spend:0.00}");
Console.WriteLine();
Console.WriteLine("Completed SKU sales");

var skuSales = completedOrders
    .SelectMany(order => order.Lines)
    .GroupBy(line => line.Sku)
    .Select(group => new
    {
        Sku = group.Key,
        Quantity = group.Sum(line => line.Quantity),
        Revenue = group.Sum(line => line.LineTotal)
    })
    .OrderBy(item => item.Sku);

foreach (var item in skuSales)
{
    Console.WriteLine($"{item.Sku} | qty {item.Quantity} | revenue {item.Revenue:0.00}");
}
```

`SelectMany` flattens order lines from every completed order into one sequence. `GroupBy` then totals each SKU.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `OrderLinqLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail LINQ lab

Completed orders
ORD-1001 | Northwind Retail | 32.08
ORD-1003 | Fabrikam Foods | 13.50

Completed revenue: 45.58
Top customer: Northwind Retail | 32.08

Completed SKU sales
SKU-MUG | qty 2 | revenue 8.08
SKU-TEA | qty 3 | revenue 37.50
```

`ORD-1003` uses a mug price of `1.00` so the completed mug revenue is `7.08 + 1.00 = 8.08`. Tea quantity is `2 + 1 = 3`.

## 7. Verification

1. Run the application.
2. Confirm that `ORD-1002` does not appear in the completed list.
3. Confirm completed revenue is `45.58`.
4. Confirm the top customer is `Northwind Retail`.
5. Confirm SKU totals: tea quantity `3`, mug quantity `2`.
6. If rejected orders appear in revenue, the `Where` filter is missing or uses the wrong status text.
