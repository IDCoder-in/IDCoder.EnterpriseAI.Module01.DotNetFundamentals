# Lab 06 – Implementing IDisposable and Deterministic Resource Management

## 1. Context

After nightly processing, Northwind Retail writes `receipts.txt` for the finance share. If the file handle stays open, finance cannot read or replace the file. Garbage collection will eventually reclaim the writer object, but "eventually" is too late for a shared folder.

**Deterministic resource management** means releasing a scarce resource at a known point, not whenever the GC happens to run. Files, database connections, sockets, and timers are scarce resources.

.NET uses `IDisposable` for this pattern. A type that owns a resource implements `Dispose()`. Callers use a `using` statement or `using` declaration so `Dispose()` runs even when an exception occurs.

Important rules:

- `Dispose()` must be safe to call more than once.
- After disposal, the object should reject further work.
- A `using` block calls `Dispose()` at the end of the block.
- GC and `IDisposable` solve different problems. The GC frees memory. `Dispose()` frees the file handle now.

In this lab you will write a `ReceiptWriter` that creates `receipts.txt` for order `ORD-1001`, dispose it with `using`, and prove that the file can be read after disposal.

## 2. Goal

Create a .NET 10 console application named `ResourceManagementLab`.

When the application runs, it must:

- Create `receipts.txt` in an `output` folder.
- Write a receipt for order `ORD-1001`.
- Dispose the writer at the end of a `using` block.
- Read the file successfully after disposal.
- Show that writing after disposal throws `ObjectDisposedException`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor
- Permission to create files in the lab folder

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module01\Lab06
cd C:\LearnPath\Module01\Lab06
dotnet new console -n ResourceManagementLab -f net10.0
cd ResourceManagementLab
```

### Step 2 – Create ReceiptWriter.cs

Create `ReceiptWriter.cs` in the project folder:

```csharp
public sealed class ReceiptWriter : IDisposable
{
    private readonly StreamWriter _writer;
    private bool _disposed;

    public ReceiptWriter(string path)
    {
        string? directory = Path.GetDirectoryName(path);
        if (!string.IsNullOrWhiteSpace(directory))
        {
            Directory.CreateDirectory(directory);
        }

        _writer = new StreamWriter(path, append: false);
    }

    public void WriteLine(string line)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        _writer.WriteLine(line);
    }

    public void Dispose()
    {
        if (_disposed)
        {
            return;
        }

        _writer.Dispose();
        _disposed = true;
    }
}
```

`ReceiptWriter` owns a `StreamWriter`. `Dispose()` closes that writer and marks the object as disposed. `WriteLine` refuses to run after disposal.

### Step 3 – Write Program.cs

Replace `Program.cs` with:

```csharp
string outputPath = Path.Combine("output", "receipts.txt");

Console.WriteLine("Northwind Retail resource management lab");
Console.WriteLine();

using (ReceiptWriter writer = new(outputPath))
{
    writer.WriteLine("Northwind Retail receipt");
    writer.WriteLine("Order: ORD-1001");
    writer.WriteLine("Customer: CUST-01 | Northwind Retail");
    writer.WriteLine("SKU-TEA qty 2 line 25.00");
    writer.WriteLine("SKU-MUG qty 1 line 7.08");
    writer.WriteLine("Subtotal: 32.08");
    Console.WriteLine($"Wrote receipt to {Path.GetFullPath(outputPath)}");
}

Console.WriteLine("ReceiptWriter disposed. File handle released.");
Console.WriteLine();

string[] lines = File.ReadAllLines(outputPath);
Console.WriteLine("File contents after disposal:");
foreach (string line in lines)
{
    Console.WriteLine(line);
}

Console.WriteLine();
Console.WriteLine("Attempting to write after disposal:");

ReceiptWriter disposedWriter = new(outputPath);
disposedWriter.Dispose();

try
{
    disposedWriter.WriteLine("This line must not be written.");
}
catch (ObjectDisposedException ex)
{
    Console.WriteLine($"Caught {ex.GetType().Name}: writer is already disposed.");
}
```

The `using` block guarantees disposal when the block ends. The second writer is disposed explicitly so the lab can show the exception.

Save the files.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

From the `ResourceManagementLab` project folder:

```powershell
dotnet build
dotnet run
```

The application creates `output\receipts.txt` under the project folder.

## 6. Expected Output

The full path depends on your folder. The file contents and disposal messages must match.

```text
Northwind Retail resource management lab

Wrote receipt to C:\LearnPath\Module01\Lab06\ResourceManagementLab\output\receipts.txt
ReceiptWriter disposed. File handle released.

File contents after disposal:
Northwind Retail receipt
Order: ORD-1001
Customer: CUST-01 | Northwind Retail
SKU-TEA qty 2 line 25.00
SKU-MUG qty 1 line 7.08
Subtotal: 32.08

Attempting to write after disposal:
Caught ObjectDisposedException: writer is already disposed.
```

## 7. Verification

1. Run the application.
2. Confirm that `output\receipts.txt` exists:

```powershell
Test-Path .\output\receipts.txt
Get-Content .\output\receipts.txt
```

3. Confirm that the file contains `ORD-1001` and `Subtotal: 32.08`.
4. Confirm that the console prints `Caught ObjectDisposedException`.
5. Open `receipts.txt` in an editor after the program exits. If Windows reports that the file is in use, disposal did not run. Check that `Dispose()` calls `_writer.Dispose()` and that `Program.cs` uses a `using` block.
