# Lab 02 – Creating and Running Your First C# Console Application

## 1. Context

Northwind Retail receives a daily order file from store managers. Before the company builds a web API, the operations team wants a small console application that can print one order receipt. That first application teaches the project layout, build commands, and execution flow you will reuse in every later lab.

A C# console application is a program that starts at an entry point, runs on the .NET runtime, and writes text to the terminal. In modern .NET, the entry point can be top-level statements in `Program.cs`. The compiler still creates a `Main` method behind the scenes.

The important project files are:

- `OrderReceipt.csproj` – tells the SDK the target framework and output type
- `Program.cs` – contains the C# statements that run when the application starts

`dotnet build` compiles the source. `dotnet run` builds if needed and then executes the application. These two commands are the standard way to verify a .NET lab.

This lab uses a realistic receipt: customer `CUST-01` Northwind Retail places order `ORD-1001` for tea and a mug. The program calculates line totals and prints a warehouse receipt. The same identifiers appear in later modules.

## 2. Goal

Create a .NET 10 console application named `OrderReceipt`.

When the application runs, it must:

- Print a receipt header for order `ORD-1001`
- Print the customer name `Northwind Retail`
- Print two order lines with SKU, quantity, unit price, and line total
- Print the order subtotal
- Print `Receipt status: Ready for warehouse`

The expected subtotal is `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor

Confirm the SDK:

```powershell
dotnet --version
```

The version must start with `10.`.

This lab does not depend on Lab 01. You can complete it on its own.

## 4. Step-by-Step Practice

### Step 1 – Create a working folder

```powershell
mkdir C:\LearnPath\Module01\Lab02
cd C:\LearnPath\Module01\Lab02
```

Use this folder for every command in the lab unless a step says otherwise.

### Step 2 – Create the console project

```powershell
dotnet new console -n OrderReceipt -f net10.0
cd OrderReceipt
```

Confirm that `OrderReceipt.csproj` targets `net10.0`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

### Step 3 – Write the receipt program

Open `Program.cs`, delete the template text, and paste this complete program.

```csharp
string orderId = "ORD-1001";
string customerId = "CUST-01";
string customerName = "Northwind Retail";

string sku1 = "SKU-TEA";
string product1 = "Assam Tea 250g";
int quantity1 = 2;
decimal unitPrice1 = 12.50m;

string sku2 = "SKU-MUG";
string product2 = "Ceramic Mug";
int quantity2 = 1;
decimal unitPrice2 = 7.08m;

decimal lineTotal1 = quantity1 * unitPrice1;
decimal lineTotal2 = quantity2 * unitPrice2;
decimal subtotal = lineTotal1 + lineTotal2;

Console.WriteLine("Northwind Retail order receipt");
Console.WriteLine($"Order     : {orderId}");
Console.WriteLine($"Customer  : {customerId} | {customerName}");
Console.WriteLine("----------------------------------------");
Console.WriteLine($"{sku1} | {product1} | qty {quantity1} | {unitPrice1:0.00} | line {lineTotal1:0.00}");
Console.WriteLine($"{sku2} | {product2} | qty {quantity2} | {unitPrice2:0.00} | line {lineTotal2:0.00}");
Console.WriteLine("----------------------------------------");
Console.WriteLine($"Subtotal  : {subtotal:0.00}");
Console.WriteLine("Receipt status: Ready for warehouse");
```

Why this code is written this way:

- `decimal` is the correct type for money. Do not use `double` for prices.
- The `m` suffix marks a decimal literal, as in `12.50m`.
- `{unitPrice1:0.00}` formats money with two decimal places.
- The program uses named variables so each business value is visible before it is printed.

Save `Program.cs`.

### Step 4 – Build the application

From the `OrderReceipt` project folder:

```powershell
dotnet build
```

The build must finish with `Build succeeded` and `0 Error(s)`. If the compiler reports an error, compare `Program.cs` with the listing above, including semicolons and the `m` suffixes.

## 5. Execution

Run these commands from the `OrderReceipt` folder, the folder that contains `OrderReceipt.csproj`:

```powershell
dotnet build
dotnet run
```

`dotnet run` prints the receipt to the terminal.

## 6. Expected Output

```text
Northwind Retail order receipt
Order     : ORD-1001
Customer  : CUST-01 | Northwind Retail
----------------------------------------
SKU-TEA | Assam Tea 250g | qty 2 | 12.50 | line 25.00
SKU-MUG | Ceramic Mug | qty 1 | 7.08 | line 7.08
----------------------------------------
Subtotal  : 32.08
Receipt status: Ready for warehouse
```

## 7. Verification

1. Confirm the project targets .NET 10:

```powershell
Select-String -Path .\OrderReceipt.csproj -Pattern "net10.0"
```

2. Confirm the application runs and prints the subtotal:

```powershell
dotnet run --no-build
```

If you have not built yet, run `dotnet run` instead.

3. Check that the output contains:

- `ORD-1001`
- `Northwind Retail`
- `line 25.00`
- `line 7.08`
- `Subtotal  : 32.08`
- `Receipt status: Ready for warehouse`

4. Change `quantity1` from `2` to `3`, save the file, and run `dotnet run` again. The tea line total must become `37.50` and the subtotal must become `44.58`. Change the quantity back to `2` before you finish, then run the application once more and confirm the original subtotal `32.08`.
