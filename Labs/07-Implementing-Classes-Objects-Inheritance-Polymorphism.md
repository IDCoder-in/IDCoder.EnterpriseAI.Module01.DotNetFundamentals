# Lab 07 – Implementing Classes, Objects, Inheritance and Polymorphism

## 1. Context

Northwind Retail sells standard counter orders and priority wholesale orders. Both orders have an identifier, a customer, and a total. Priority orders also add a handling fee and a promised ship window. If the team copies the shared fields into two unrelated classes, every receipt change must be made twice.

A **class** is a blueprint. An **object** is one instance created from that blueprint. `Order` can define shared state and behavior. `PriorityOrder` can **inherit** from `Order` and add wholesale rules.

**Polymorphism** means code can work with the base type and still run the derived behavior. If `PrintReceipt` is `virtual` on `Order` and `override` on `PriorityOrder`, a method that receives `Order` still prints the priority receipt when the object is a `PriorityOrder`.

Use inheritance when the derived type is a specialized form of the base type. A priority order is an order. A receipt printer is not an order, so it should not inherit from `Order`.

In this lab you will model standard order `ORD-1001` and priority order `ORD-1003`, then print both receipts through the base `Order` type.

## 2. Goal

Create a .NET 10 console application named `OrderInheritanceLab`.

When the application runs, it must:

- Create a standard order for Northwind Retail with total `32.08`.
- Create a priority order for Fabrikam Foods with merchandise total `13.50` and handling fee `4.00`.
- Print both receipts through a method that accepts `Order`.
- Show that the priority receipt includes the handling fee and a promised ship window.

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
mkdir C:\LearnPath\Module01\Lab07
cd C:\LearnPath\Module01\Lab07
dotnet new console -n OrderInheritanceLab -f net10.0
cd OrderInheritanceLab
```

### Step 2 – Create Order.cs

```csharp
public class Order
{
    public string OrderId { get; }
    public string CustomerName { get; }
    public decimal MerchandiseTotal { get; }

    public Order(string orderId, string customerName, decimal merchandiseTotal)
    {
        OrderId = orderId;
        CustomerName = customerName;
        MerchandiseTotal = merchandiseTotal;
    }

    public virtual decimal CalculateTotal()
    {
        return MerchandiseTotal;
    }

    public virtual void PrintReceipt()
    {
        Console.WriteLine($"Standard order {OrderId}");
        Console.WriteLine($"Customer : {CustomerName}");
        Console.WriteLine($"Total    : {CalculateTotal():0.00}");
    }
}
```

`virtual` allows a derived class to replace `CalculateTotal` and `PrintReceipt`.

### Step 3 – Create PriorityOrder.cs

```csharp
public class PriorityOrder : Order
{
    public decimal HandlingFee { get; }
    public string ShipWindow { get; }

    public PriorityOrder(
        string orderId,
        string customerName,
        decimal merchandiseTotal,
        decimal handlingFee,
        string shipWindow)
        : base(orderId, customerName, merchandiseTotal)
    {
        HandlingFee = handlingFee;
        ShipWindow = shipWindow;
    }

    public override decimal CalculateTotal()
    {
        return MerchandiseTotal + HandlingFee;
    }

    public override void PrintReceipt()
    {
        Console.WriteLine($"Priority order {OrderId}");
        Console.WriteLine($"Customer     : {CustomerName}");
        Console.WriteLine($"Merchandise  : {MerchandiseTotal:0.00}");
        Console.WriteLine($"Handling fee : {HandlingFee:0.00}");
        Console.WriteLine($"Ship window  : {ShipWindow}");
        Console.WriteLine($"Total        : {CalculateTotal():0.00}");
    }
}
```

`PriorityOrder : Order` means a priority order is an order. `base(...)` calls the `Order` constructor. `override` replaces the base receipt behavior.

### Step 4 – Write Program.cs

```csharp
Console.WriteLine("Northwind Retail inheritance and polymorphism lab");
Console.WriteLine();

Order standardOrder = new("ORD-1001", "Northwind Retail", 32.08m);
Order priorityOrder = new PriorityOrder(
    "ORD-1003",
    "Fabrikam Foods",
    13.50m,
    4.00m,
    "Next business morning");

PrintOrder(standardOrder);
Console.WriteLine();
PrintOrder(priorityOrder);

static void PrintOrder(Order order)
{
    Console.WriteLine($"Runtime type: {order.GetType().Name}");
    order.PrintReceipt();
}
```

`PrintOrder` accepts `Order`. When the object is a `PriorityOrder`, the runtime calls `PriorityOrder.PrintReceipt`. That is polymorphism.

Save the files.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

From the `OrderInheritanceLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail inheritance and polymorphism lab

Runtime type: Order
Standard order ORD-1001
Customer : Northwind Retail
Total    : 32.08

Runtime type: PriorityOrder
Priority order ORD-1003
Customer     : Fabrikam Foods
Merchandise  : 13.50
Handling fee : 4.00
Ship window  : Next business morning
Total        : 17.50
```

## 7. Verification

1. Run the application.
2. Confirm that `ORD-1001` prints total `32.08`.
3. Confirm that `ORD-1003` prints handling fee `4.00` and total `17.50`.
4. Confirm that the second runtime type is `PriorityOrder` even though `PrintOrder` accepts `Order`.
5. If the priority order prints the standard receipt, `PrintReceipt` is missing `virtual` or `override`. Correct the methods and rebuild.
