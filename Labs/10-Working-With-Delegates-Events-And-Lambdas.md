# Lab 10 – Working with Delegates, Events and Lambda Expressions

## 1. Context

Operations wants a live console message when each Northwind Retail order finishes. Finance wants a separate handler that records completed revenue. The order processor should not hard-code those reactions. It should announce that an order finished and let other components respond.

A **delegate** is a type-safe method reference. `Action<string>` can point to any method that accepts a string and returns nothing. `Func<Order, decimal>` can point to a method that accepts an order and returns a decimal.

A **lambda expression** is a compact anonymous method. `order => order.Total` is a lambda that returns the order total.

An **event** is a delegate that only the declaring class can raise. Other classes can subscribe with `+=` and unsubscribe with `-=`. The order processor raises `OrderCompleted`. The console notifier and the revenue ledger subscribe.

This pattern keeps the processor focused on order rules. Notification and finance reactions stay outside the processor.

In this lab the processor completes `ORD-1001` and rejects `ORD-1002`. Subscribers print a warehouse message and add revenue only for completed orders.

## 2. Goal

Create a .NET 10 console application named `OrderEventsLab`.

When the application runs, it must:

- Raise an event when an order is completed or rejected.
- Use a lambda subscriber to print a warehouse notification.
- Use a second subscriber to add revenue only for completed orders.
- Use a `Func<OrderResult, decimal>` to calculate completed revenue.
- Print completed revenue `32.08` after processing both orders.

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
mkdir C:\LearnPath\Module01\Lab10
cd C:\LearnPath\Module01\Lab10
dotnet new console -n OrderEventsLab -f net10.0
cd OrderEventsLab
```

### Step 2 – Create OrderResult.cs

```csharp
public sealed record OrderResult(string OrderId, string CustomerName, string Status, decimal Total);
```

A record is a concise reference type for the event data.

### Step 3 – Create OrderProcessor.cs

```csharp
public class OrderProcessor
{
    public event EventHandler<OrderResult>? OrderProcessed;

    public void Process(OrderResult result)
    {
        Console.WriteLine($"Processor finished {result.OrderId} with status {result.Status}");
        OrderProcessed?.Invoke(this, result);
    }
}
```

`OrderProcessed?.Invoke` raises the event only when at least one subscriber exists.

### Step 4 – Write Program.cs

```csharp
OrderProcessor processor = new();
decimal completedRevenue = 0m;

processor.OrderProcessed += (sender, result) =>
{
    Console.WriteLine($"Warehouse notice: {result.OrderId} for {result.CustomerName} is {result.Status}.");
};

processor.OrderProcessed += (sender, result) =>
{
    if (result.Status == "Completed")
    {
        completedRevenue += result.Total;
    }
};

Func<OrderResult, decimal> completedTotal = result =>
    result.Status == "Completed" ? result.Total : 0m;

Console.WriteLine("Northwind Retail delegates, events, and lambdas lab");
Console.WriteLine();

OrderResult first = new("ORD-1001", "Northwind Retail", "Completed", 32.08m);
OrderResult second = new("ORD-1002", "Contoso Cafe", "Rejected", 0.00m);

processor.Process(first);
processor.Process(second);

Console.WriteLine();
Console.WriteLine($"Completed revenue from event ledger : {completedRevenue:0.00}");
Console.WriteLine($"Completed revenue from Func         : {completedTotal(first) + completedTotal(second):0.00}");
```

The first lambda prints every result. The second lambda updates revenue. The `Func` calculates the same completed total without using the event.

Save the files.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

From the `OrderEventsLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail delegates, events, and lambdas lab

Processor finished ORD-1001 with status Completed
Warehouse notice: ORD-1001 for Northwind Retail is Completed.
Processor finished ORD-1002 with status Rejected
Warehouse notice: ORD-1002 for Contoso Cafe is Rejected.

Completed revenue from event ledger : 32.08
Completed revenue from Func         : 32.08
```

## 7. Verification

1. Run the application.
2. Confirm that both orders raise a warehouse notice.
3. Confirm that rejected order `ORD-1002` does not increase revenue.
4. Confirm that both revenue lines print `32.08`.
5. Comment out both `+=` subscriptions and run again. The processor lines still print, and the warehouse notices disappear. Restore the subscriptions before you finish.
