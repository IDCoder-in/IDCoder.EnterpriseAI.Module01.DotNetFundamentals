# Lab 04 – Exploring Stack and Heap Memory

## 1. Context

When Northwind Retail processes an order, the running program needs memory for method calls, local numbers, and order objects. .NET uses two main regions for that work: the **stack** and the **heap**.

The stack stores the current call sequence. Each method call creates a stack frame that holds local value-type data and references. When the method returns, that frame is released immediately. Stack allocation is fast and predictable.

The heap stores objects whose lifetime is not tied to a single method call. Class instances, arrays, and boxed values live on the heap. A local variable can hold a reference to a heap object. When the method returns, the reference disappears from the stack, but the object remains on the heap until the garbage collector decides nothing still points to it.

Important details for enterprise C# code:

- A local `int quantity` lives in the current stack frame.
- A local `Order order = new Order(...)` stores a reference on the stack and the `Order` object on the heap.
- Passing a class instance to another method copies the reference, not the object. Both methods can update the same order.
- Boxing copies a value type onto the heap as an object.

Understanding stack and heap behavior prevents two common defects: assuming a method received a private copy of an order, and assuming a large object graph disappears as soon as a method returns.

In this lab you will follow order `ORD-1002` for Contoso Cafe through two methods and print evidence of stack locals, heap objects, shared references, and boxing.

## 2. Goal

Create a .NET 10 console application named `MemoryExplorer`.

When the application runs, it must:

- Create order `ORD-1002` for `Contoso Cafe`.
- Pass the order to a warehouse method that changes the status to `Picking`.
- Show that the caller sees the updated status because both methods share one heap object.
- Box an `int` quantity and show that the boxed value is an object.
- Print a short memory map that names stack data and heap data.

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
mkdir C:\LearnPath\Module01\Lab04
cd C:\LearnPath\Module01\Lab04
dotnet new console -n MemoryExplorer -f net10.0
cd MemoryExplorer
```

### Step 2 – Create the Order class

Create `Order.cs` in the project folder:

```csharp
public class Order
{
    public string OrderId { get; }
    public string CustomerName { get; }
    public string Status { get; set; }
    public int MugQuantity { get; set; }

    public Order(string orderId, string customerName, int mugQuantity)
    {
        OrderId = orderId;
        CustomerName = customerName;
        MugQuantity = mugQuantity;
        Status = "Received";
    }
}
```

`Order` is a class, so `new Order(...)` allocates the object on the heap.

### Step 3 – Write Program.cs

Replace `Program.cs` with:

```csharp
Console.WriteLine("Northwind Retail stack and heap explorer");
Console.WriteLine();

int receivedQuantity = 2;
Order order = new("ORD-1002", "Contoso Cafe", receivedQuantity);

Console.WriteLine("After creating the order in Main");
Console.WriteLine($"Stack local receivedQuantity : {receivedQuantity}");
Console.WriteLine($"Heap order                  : {order.OrderId} | {order.CustomerName} | {order.Status}");
Console.WriteLine($"Order reference hash        : {order.GetHashCode()}");
Console.WriteLine();

StartPicking(order);

Console.WriteLine("After StartPicking returns to Main");
Console.WriteLine($"Heap order status           : {order.Status}");
Console.WriteLine($"Order reference hash        : {order.GetHashCode()}");
Console.WriteLine();

object boxedQuantity = receivedQuantity;
Console.WriteLine("Boxing a value type");
Console.WriteLine($"Boxed quantity type         : {boxedQuantity.GetType().FullName}");
Console.WriteLine($"Boxed quantity value        : {boxedQuantity}");
Console.WriteLine($"boxedQuantity is object     : {boxedQuantity is object}");
Console.WriteLine();

Console.WriteLine("Memory map");
Console.WriteLine("- Stack: Main frame holds receivedQuantity and the order reference.");
Console.WriteLine("- Heap : Order object ORD-1002 and the boxed Int32 object.");
Console.WriteLine("- StartPicking received a copy of the reference, not a copy of the order.");

static void StartPicking(Order warehouseOrder)
{
    int pickTicket = 4402;
    warehouseOrder.Status = "Picking";

    Console.WriteLine("Inside StartPicking");
    Console.WriteLine($"Stack local pickTicket      : {pickTicket}");
    Console.WriteLine($"Heap order status           : {warehouseOrder.Status}");
    Console.WriteLine($"Order reference hash        : {warehouseOrder.GetHashCode()}");
    Console.WriteLine();
}
```

How to read the program:

- `receivedQuantity` is a local value type in `Main`.
- `order` is a local reference that points to a heap object.
- `StartPicking` receives a copy of that reference. Updating `warehouseOrder.Status` updates the same heap object that `Main` holds.
- `pickTicket` exists only while `StartPicking` is running.
- `object boxedQuantity = receivedQuantity` boxes the integer onto the heap.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `MemoryExplorer` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

The hash number can differ between runs. The two hash lines for the order must match each other.

```text
Northwind Retail stack and heap explorer

After creating the order in Main
Stack local receivedQuantity : 2
Heap order                  : ORD-1002 | Contoso Cafe | Received
Order reference hash        : 37095509

Inside StartPicking
Stack local pickTicket      : 4402
Heap order status           : Picking
Order reference hash        : 37095509

After StartPicking returns to Main
Heap order status           : Picking
Order reference hash        : 37095509

Boxing a value type
Boxed quantity type         : System.Int32
Boxed quantity value        : 2
boxedQuantity is object     : True

Memory map
- Stack: Main frame holds receivedQuantity and the order reference.
- Heap : Order object ORD-1002 and the boxed Int32 object.
- StartPicking received a copy of the reference, not a copy of the order.
```

## 7. Verification

1. Run the application.
2. Confirm that the order status changes from `Received` to `Picking` and stays `Picking` after `StartPicking` returns.
3. Confirm that the order hash printed in `Main` matches the hash printed in `StartPicking`.
4. Confirm that the boxed type is `System.Int32`.
5. If `Main` still prints `Received` after the method call, `StartPicking` is not updating the shared `Order` object. Check that `Order` is a `class` and that the method parameter type is `Order`.
