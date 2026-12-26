# Lab 09 – Implementing Generics and Collections

## 1. Context

The warehouse looks up inventory by SKU thousands of times a day. A list of items can store the catalog, but finding `SKU-MUG` then requires scanning every item. A dictionary keyed by SKU finds the item directly.

A **collection** stores a group of values. Common collections include:

- `List<T>` – an ordered, growable list
- `Dictionary<TKey, TValue>` – a lookup table
- `HashSet<T>` – a set of unique values

**Generics** let one collection or class work with a specific type while remaining type-safe. `List<InventoryItem>` can store only inventory items. The compiler rejects an attempt to add an order to that list.

Without generics, older code used `ArrayList` and cast every item. A wrong cast failed at runtime. Generic collections catch that mistake at compile time.

In this lab you will load the Northwind Retail catalog into a dictionary, reserve stock for order `ORD-1001`, and reject order `ORD-1002` when Contoso Cafe requests more mugs than the warehouse has.

## 2. Goal

Create a .NET 10 console application named `InventoryCatalogLab`.

When the application runs, it must:

- Store inventory items in `Dictionary<string, InventoryItem>` keyed by SKU.
- Start with 10 units of `SKU-TEA` and 2 units of `SKU-MUG`.
- Reserve 2 units of `SKU-TEA` and 1 unit of `SKU-MUG` for `ORD-1001`.
- Reject `ORD-1002` because Contoso Cafe requests 2 units of `SKU-MUG` and only 1 remains.
- Print remaining stock after processing.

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
mkdir C:\LearnPath\Module01\Lab09
cd C:\LearnPath\Module01\Lab09
dotnet new console -n InventoryCatalogLab -f net10.0
cd InventoryCatalogLab
```

### Step 2 – Create InventoryItem.cs

```csharp
public class InventoryItem
{
    public string Sku { get; }
    public string Name { get; }
    public int QuantityOnHand { get; private set; }

    public InventoryItem(string sku, string name, int quantityOnHand)
    {
        Sku = sku;
        Name = name;
        QuantityOnHand = quantityOnHand;
    }

    public bool TryReserve(int quantity)
    {
        if (quantity <= 0 || quantity > QuantityOnHand)
        {
            return false;
        }

        QuantityOnHand -= quantity;
        return true;
    }
}
```

### Step 3 – Create InventoryCatalog.cs

```csharp
public class InventoryCatalog
{
    private readonly Dictionary<string, InventoryItem> _items = new(StringComparer.OrdinalIgnoreCase);

    public void Add(InventoryItem item)
    {
        _items[item.Sku] = item;
    }

    public bool TryGet(string sku, out InventoryItem? item)
    {
        return _items.TryGetValue(sku, out item);
    }

    public IReadOnlyCollection<InventoryItem> GetAll()
    {
        return _items.Values;
    }
}
```

`Dictionary<string, InventoryItem>` is a generic collection. The key is the SKU. The value is the inventory item.

### Step 4 – Write Program.cs

```csharp
InventoryCatalog catalog = new();
catalog.Add(new InventoryItem("SKU-TEA", "Assam Tea 250g", 10));
catalog.Add(new InventoryItem("SKU-MUG", "Ceramic Mug", 2));

Console.WriteLine("Northwind Retail inventory catalog lab");
Console.WriteLine();
PrintCatalog(catalog);

ProcessOrder(catalog, "ORD-1001", "Northwind Retail", [("SKU-TEA", 2), ("SKU-MUG", 1)]);
ProcessOrder(catalog, "ORD-1002", "Contoso Cafe", [("SKU-MUG", 2)]);

Console.WriteLine();
Console.WriteLine("Catalog after order processing");
PrintCatalog(catalog);

static void ProcessOrder(
    InventoryCatalog catalog,
    string orderId,
    string customerName,
    List<(string Sku, int Quantity)> lines)
{
    Console.WriteLine();
    Console.WriteLine($"Processing {orderId} for {customerName}");

    foreach ((string sku, int quantity) in lines)
    {
        if (!catalog.TryGet(sku, out InventoryItem? item) || item is null)
        {
            Console.WriteLine($"Rejected {orderId}: SKU {sku} was not found.");
            return;
        }

        if (item.QuantityOnHand < quantity)
        {
            Console.WriteLine($"Rejected {orderId}: SKU {sku} requested {quantity}, available {item.QuantityOnHand}.");
            return;
        }
    }

    foreach ((string sku, int quantity) in lines)
    {
        catalog.TryGet(sku, out InventoryItem? item);
        item!.TryReserve(quantity);
        Console.WriteLine($"Reserved {quantity} of {sku}");
    }

    Console.WriteLine($"Completed {orderId}");
}

static void PrintCatalog(InventoryCatalog catalog)
{
    foreach (InventoryItem item in catalog.GetAll().OrderBy(item => item.Sku))
    {
        Console.WriteLine($"{item.Sku} | {item.Name} | on hand {item.QuantityOnHand}");
    }
}
```

The first loop checks stock before any reservation. That prevents a partial reservation when a later line fails.

Save the files.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

From the `InventoryCatalogLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail inventory catalog lab

SKU-MUG | Ceramic Mug | on hand 2
SKU-TEA | Assam Tea 250g | on hand 10

Processing ORD-1001 for Northwind Retail
Reserved 2 of SKU-TEA
Reserved 1 of SKU-MUG
Completed ORD-1001

Processing ORD-1002 for Contoso Cafe
Rejected ORD-1002: SKU SKU-MUG requested 2, available 1.

Catalog after order processing
SKU-MUG | Ceramic Mug | on hand 1
SKU-TEA | Assam Tea 250g | on hand 8
```

## 7. Verification

1. Run the application.
2. Confirm `ORD-1001` completes and tea stock becomes `8`.
3. Confirm `ORD-1002` is rejected and mug stock stays `1`.
4. Confirm the dictionary lookup succeeds for `SKU-TEA` and `SKU-MUG`.
5. If `ORD-1002` reserves stock before failing, the availability check is missing. Keep the first loop as a check-only pass.
