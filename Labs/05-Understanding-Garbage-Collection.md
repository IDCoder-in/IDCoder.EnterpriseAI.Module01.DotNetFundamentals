# Lab 05 – Understanding Garbage Collection in .NET

## 1. Context

Northwind Retail creates many short-lived objects during nightly order processing: receipt builders, lookup results, and temporary order snapshots. The team does not free each of those objects by hand. The **garbage collector (GC)** reclaims heap memory that the application can no longer reach.

The GC is part of the CLR. It periodically searches for objects that are still reachable from roots such as local variables, static fields, and CPU registers. Unreachable objects become eligible for collection. The GC then frees that memory and, when useful, compacts the heap.

.NET uses **generations** to make collection cheaper:

- **Generation 0** holds newly allocated objects. Most order snapshots die here.
- **Generation 1** is a buffer between short-lived and long-lived objects.
- **Generation 2** holds objects that survived earlier collections, such as a long-lived cache.

`GC.Collect()` asks the runtime to collect. Production code rarely calls it. This lab calls it so you can observe generations and survival. In a real service, let the runtime decide when to collect.

A **weak reference** lets you observe an object without keeping it alive. After collection, a weak reference to an unreachable object reports that the target is gone.

Garbage collection manages memory. It does not close files or database connections. Those resources need deterministic disposal, which Lab 06 covers.

In this lab you will allocate temporary Contoso Cafe order snapshots, force a collection, and print generation counts before and after.

## 2. Goal

Create a .NET 10 console application named `GarbageCollectionLab`.

When the application runs, it must:

- Allocate a batch of temporary order snapshots.
- Print the generation of a surviving order object and a temporary object.
- Keep one order alive in a local variable and drop the temporary batch.
- Force a garbage collection.
- Show that the surviving order is still reachable.
- Show that a weak reference to a dropped snapshot no longer has a live target.
- Print collection counts for generations 0, 1, and 2.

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
mkdir C:\LearnPath\Module01\Lab05
cd C:\LearnPath\Module01\Lab05
dotnet new console -n GarbageCollectionLab -f net10.0
cd GarbageCollectionLab
```

### Step 2 – Create OrderSnapshot.cs

```csharp
public class OrderSnapshot
{
    public string OrderId { get; }
    public string CustomerName { get; }
    public byte[] AuditTrail { get; }

    public OrderSnapshot(string orderId, string customerName)
    {
        OrderId = orderId;
        CustomerName = customerName;
        AuditTrail = new byte[1024];
    }
}
```

The byte array makes each snapshot large enough to observe as a heap allocation.

### Step 3 – Write Program.cs

Replace `Program.cs` with:

```csharp
Console.WriteLine("Northwind Retail garbage collection lab");
Console.WriteLine();

OrderSnapshot survivingOrder = new("ORD-1002", "Contoso Cafe");
WeakReference weakTemporary;

AllocateTemporarySnapshots(out weakTemporary);

Console.WriteLine($"Surviving order generation before GC : {GC.GetGeneration(survivingOrder)}");
Console.WriteLine($"Temporary snapshot alive before GC   : {weakTemporary.IsAlive}");
Console.WriteLine($"Total memory before GC               : {GC.GetTotalMemory(false)}");
Console.WriteLine();

GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();

Console.WriteLine("After GC.Collect");
Console.WriteLine($"Surviving order                      : {survivingOrder.OrderId} | {survivingOrder.CustomerName}");
Console.WriteLine($"Surviving order generation after GC  : {GC.GetGeneration(survivingOrder)}");
Console.WriteLine($"Temporary snapshot alive after GC    : {weakTemporary.IsAlive}");
Console.WriteLine($"Total memory after GC                : {GC.GetTotalMemory(true)}");
Console.WriteLine($"Generation 0 collections             : {GC.CollectionCount(0)}");
Console.WriteLine($"Generation 1 collections             : {GC.CollectionCount(1)}");
Console.WriteLine($"Generation 2 collections             : {GC.CollectionCount(2)}");

static void AllocateTemporarySnapshots(out WeakReference weakTemporary)
{
    OrderSnapshot? firstTemporary = null;

    for (int i = 1; i <= 200; i++)
    {
        OrderSnapshot snapshot = new($"TMP-{i:000}", "Contoso Cafe");
        firstTemporary ??= snapshot;
    }

    weakTemporary = new WeakReference(firstTemporary);
    firstTemporary = null;
}
```

How to read the program:

- `survivingOrder` stays reachable from `Main`, so the GC must keep it.
- `AllocateTemporarySnapshots` creates 200 snapshots and then drops the local reference.
- The weak reference can observe the first temporary snapshot without keeping it alive.
- After collection, `weakTemporary.IsAlive` should be `False`.
- The surviving order often moves to a higher generation because it survived collection.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `GarbageCollectionLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

Memory numbers and generation numbers can vary. The required facts are: the surviving order remains available, and the temporary snapshot is no longer alive after collection.

```text
Northwind Retail garbage collection lab

Surviving order generation before GC : 0
Temporary snapshot alive before GC   : True
Total memory before GC               : 888856

After GC.Collect
Surviving order                      : ORD-1002 | Contoso Cafe
Surviving order generation after GC  : 2
Temporary snapshot alive after GC    : False
Total memory after GC                : 275256
Generation 0 collections             : 4
Generation 1 collections             : 4
Generation 2 collections             : 4
```

## 7. Verification

1. Run the application.
2. Confirm that the surviving order line still prints `ORD-1002 | Contoso Cafe`.
3. Confirm that `Temporary snapshot alive after GC` prints `False`.
4. Confirm that generation collection counts are greater than or equal to `1` after `GC.Collect`.
5. If the temporary snapshot is still alive, a strong reference is still holding it. Check that `firstTemporary` is set to `null` and that no other variable stores the temporary snapshots.
