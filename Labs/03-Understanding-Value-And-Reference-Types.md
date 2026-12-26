# Lab 03 – Understanding Value Types and Reference Types

## 1. Context

An order line is a small fact: SKU, quantity, and unit price. An order is a larger business object that changes status while the warehouse processes it. If developers store those two shapes the same way, billing defects appear. A copied quantity can change in two places at once, or a status update can fail to appear on the original order.

C# divides types into two families.

A **value type** stores its data directly. Common value types include `int`, `decimal`, `bool`, `DateTime`, and a `struct` that you define. When you assign one value-type variable to another, .NET copies the data. Changing the copy does not change the original.

A **reference type** stores a reference to an object. Common reference types include `string`, arrays, and any `class` that you define. When you assign one reference-type variable to another, both variables point to the same object. Changing the object through one variable is visible through the other.

`string` is a reference type with special behavior: strings are immutable. Replacing the text in one variable does not rewrite a second variable that still holds the old text.

This distinction matters in enterprise order code:

- Use a value type for a small, copy-friendly fact such as an order line.
- Use a reference type for an entity with identity, such as an order whose status changes from `Received` to `Completed`.

In this lab you will model Northwind Retail order `ORD-1001` with an `OrderLine` struct and an `Order` class, then prove copy behavior and shared-reference behavior in the console.

## 2. Goal

Create a .NET 10 console application named `TypeBehaviorLab`.

When the application runs, it must:

- Show that copying an `OrderLine` struct creates an independent quantity.
- Show that assigning an `Order` class variable shares the same order object.
- Show that changing `Status` through the second variable updates the original order.
- Print a final summary for order `ORD-1001` with status `Completed`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor

Confirm the SDK:

```powershell
dotnet --version
```

The version must start with `10.`.

This lab is self-contained. You do not need files from an earlier lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module01\Lab03
cd C:\LearnPath\Module01\Lab03
dotnet new console -n TypeBehaviorLab -f net10.0
cd TypeBehaviorLab
```

### Step 2 – Create the OrderLine value type

In the `TypeBehaviorLab` project folder, create a file named `OrderLine.cs`.

A struct is a value type. Use it here because an order line is a small set of values that should be copied, not shared.

```csharp
public struct OrderLine
{
    public string Sku;
    public int Quantity;
    public decimal UnitPrice;

    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        Sku = sku;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }

    public decimal LineTotal => Quantity * UnitPrice;
}
```

`Sku` is a string, and `string` is a reference type. The struct still copies as a value: the copy receives the same string reference, but changing `Quantity` on the copy does not change `Quantity` on the original.

### Step 3 – Create the Order reference type

Create a file named `Order.cs`.

A class is a reference type. Use it here because an order has identity and a status that other parts of the application must observe.

```csharp
public class Order
{
    public string OrderId { get; }
    public string CustomerName { get; }
    public string Status { get; set; }

    public Order(string orderId, string customerName)
    {
        OrderId = orderId;
        CustomerName = customerName;
        Status = "Received";
    }
}
```

### Step 4 – Write the demonstration in Program.cs

Replace the contents of `Program.cs` with:

```csharp
Console.WriteLine("Northwind Retail type behavior lab");
Console.WriteLine();

OrderLine originalLine = new("SKU-TEA", 2, 12.50m);
OrderLine copiedLine = originalLine;
copiedLine.Quantity = 5;

Console.WriteLine("Value type copy: OrderLine struct");
Console.WriteLine($"Original quantity : {originalLine.Quantity}");
Console.WriteLine($"Copied quantity   : {copiedLine.Quantity}");
Console.WriteLine($"Original line total remains {originalLine.LineTotal:0.00}");
Console.WriteLine();

Order originalOrder = new("ORD-1001", "Northwind Retail");
Order warehouseView = originalOrder;
warehouseView.Status = "Completed";

Console.WriteLine("Reference type assignment: Order class");
Console.WriteLine($"Original order status : {originalOrder.Status}");
Console.WriteLine($"Warehouse view status : {warehouseView.Status}");
Console.WriteLine($"Same object           : {ReferenceEquals(originalOrder, warehouseView)}");
Console.WriteLine();

Console.WriteLine($"Order {originalOrder.OrderId} for {originalOrder.CustomerName} is {originalOrder.Status}.");
```

What to notice:

- `copiedLine = originalLine` copies the struct. Changing `copiedLine.Quantity` leaves `originalLine.Quantity` at `2`.
- `warehouseView = originalOrder` copies the reference. Both variables point to order `ORD-1001`.
- `ReferenceEquals` returns `True` because both variables refer to the same object.

Save all three files.

### Step 5 – Build

From the `TypeBehaviorLab` folder:

```powershell
dotnet build
```

The build must succeed with `0 Error(s)`.

## 5. Execution

From the `TypeBehaviorLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail type behavior lab

Value type copy: OrderLine struct
Original quantity : 2
Copied quantity   : 5
Original line total remains 25.00

Reference type assignment: Order class
Original order status : Completed
Warehouse view status : Completed
Same object           : True

Order ORD-1001 for Northwind Retail is Completed.
```

## 7. Verification

1. Run the application and confirm that the original order-line quantity stays `2` after the copy is changed to `5`.
2. Confirm that both order status lines print `Completed`.
3. Confirm that `Same object` prints `True`.
4. In `Program.cs`, temporarily change `warehouseView.Status = "Completed"` to `warehouseView.Status = "Rejected"` and run again. Both status lines must print `Rejected`. Restore `Completed` and run once more.
5. If the original quantity changes to `5`, `OrderLine` was declared as a `class` instead of a `struct`. Correct the type and rebuild.
