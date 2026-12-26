# Lab 12 – Understanding Async and Await

## 1. Context

Inventory for Northwind Retail will later come from a file share, a database, or an HTTP service. Those operations wait on I/O. If a future API thread blocks while the warehouse disk responds, the server can handle fewer requests.

**Asynchronous** code starts an operation and yields the thread until the operation finishes. In C#, an async method returns `Task` or `Task<T>`. The `await` keyword waits for that task without blocking the thread in the same way `Task.Wait()` or `.Result` does.

Important rules:

- Use `async` and `await` for I/O such as file, database, and HTTP calls.
- Name async methods with an `Async` suffix.
- Do not block on async code with `.Result` or `.Wait()` in application code. Blocking can cause deadlocks in some hosts.
- `await` unwraps the result of `Task<T>`.

`File.ReadAllTextAsync` reads a file asynchronously. While the read is outstanding, the thread can do other work.

In this lab you will write `inventory.json`, read it asynchronously, and print stock for `SKU-TEA` and `SKU-MUG`.

## 2. Goal

Create a .NET 10 console application named `AsyncInventoryLab`.

When the application runs, it must:

- Create `inventory.json` with tea and mug stock.
- Read the file with `File.ReadAllTextAsync`.
- Deserialize the JSON asynchronously in method `LoadInventoryAsync`.
- Print on-hand quantities `10` and `2`.
- Print `Inventory load completed` after the await finishes.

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
mkdir C:\LearnPath\Module01\Lab12
cd C:\LearnPath\Module01\Lab12
dotnet new console -n AsyncInventoryLab -f net10.0
cd AsyncInventoryLab
```

### Step 2 – Create InventoryItem.cs

```csharp
public sealed class InventoryItem
{
    public string Sku { get; set; } = "";
    public string Name { get; set; } = "";
    public int QuantityOnHand { get; set; }
}
```

The serializer needs a parameterless shape with public properties.

### Step 3 – Write Program.cs

```csharp
using System.Text.Json;

string inventoryPath = Path.Combine(AppContext.BaseDirectory, "inventory.json");

Console.WriteLine("Northwind Retail async inventory lab");
Console.WriteLine("Starting inventory load...");

await File.WriteAllTextAsync(
    inventoryPath,
    """
    [
      { "Sku": "SKU-TEA", "Name": "Assam Tea 250g", "QuantityOnHand": 10 },
      { "Sku": "SKU-MUG", "Name": "Ceramic Mug", "QuantityOnHand": 2 }
    ]
    """);

List<InventoryItem> inventory = await LoadInventoryAsync(inventoryPath);

foreach (InventoryItem item in inventory.OrderBy(item => item.Sku))
{
    Console.WriteLine($"{item.Sku} | {item.Name} | on hand {item.QuantityOnHand}");
}

Console.WriteLine("Inventory load completed");

static async Task<List<InventoryItem>> LoadInventoryAsync(string path)
{
    await using FileStream stream = File.OpenRead(path);
    List<InventoryItem>? items = await JsonSerializer.DeserializeAsync<List<InventoryItem>>(stream);
    return items ?? [];
}
```

`await File.WriteAllTextAsync` creates the sample file without blocking. `LoadInventoryAsync` opens the file and deserializes JSON asynchronously. Top-level `await` is allowed in `Program.cs`.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `AsyncInventoryLab` project folder:

```powershell
dotnet build
dotnet run
```

## 6. Expected Output

```text
Northwind Retail async inventory lab
Starting inventory load...
SKU-MUG | Ceramic Mug | on hand 2
SKU-TEA | Assam Tea 250g | on hand 10
Inventory load completed
```

## 7. Verification

1. Run the application.
2. Confirm both SKUs print with quantities `2` and `10`.
3. Confirm the last line is `Inventory load completed`.
4. Confirm `inventory.json` exists under `bin\Debug\net10.0\`:

```powershell
Test-Path .\bin\Debug\net10.0\inventory.json
```

5. If the program prints `Inventory load completed` before the SKU lines, the load call is missing `await`. Add `await` and run again.
