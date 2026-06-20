# Fruit Shop Management System — Database Edition

This is the N-tier Fruit Shop Management System updated to store all data in a
**SQL Server** database instead of in memory. The layering is unchanged:

```
UI (FruitShop.UI)  ->  BLL (FruitShop.BLL)  ->  DAL (FruitShop.DAL)  ->  SQL Server (FruitShopDB)
```

* **UI** – Windows Forms; collects input and shows results. Never touches the DB directly.
* **BLL** – business rules: input validation, the 5% bulk discount (orders over 20 kg)
  and the net-profit formula.
* **DAL** – `DBHelper` (connection + parameterized commands) and `ShopDAL`
  (the actual SQL: purchases, sales, expenses, salaries, stock and totals).
* **Models** – plain classes that mirror the database tables.

## Setup

1. **Create the database.** Open SQL Server Management Studio (SSMS) and run
   `Database/FruitShopDB.sql`. It creates `FruitShopDB` and the four tables
   (Stock, Sales, Expenses, Salaries) plus two indexes.

2. **Check the connection string.** It lives in one place:
   `FruitShopManagementSystem.DAL/DBHelper.cs` →

   ```csharp
   public static string ConnectionString { get; set; } =
       "Server=.;Database=FruitShopDB;Integrated Security=True;TrustServerCertificate=True;";
   ```

   `Server=.` means the default local instance. If you use SQL Express, change it
   to `Server=localhost\\SQLEXPRESS;...`. For SQL authentication use
   `User Id=...;Password=...` instead of `Integrated Security=True`.

3. **Restore packages and build.** The DAL references the
   `Microsoft.Data.SqlClient` NuGet package (the modern SQL Server provider for
   .NET 8). Visual Studio restores it automatically on first build; an internet
   connection is needed the first time.

4. **Run** the `FruitShop.UI` project.

## What changed from the in-memory version

* `DAL/ShopDAL.cs` — was a `Dictionary` + running totals; now reads/writes the database.
* `DAL/DBHelper.cs` — owns the connection and runs parameterized commands.
* `BLL/ShopBLL.cs` — same business rules, delegates persistence to the DAL.
* `Models/` — added StockItem, Sale, Expense, Salary classes mirroring the tables.
* `Database/FruitShopDB.sql` — the schema creation script.

## Version 2.0 — production-grade refinements

* **Atomic transactions.** `ShopDAL.SellFruitAtomic` opens an explicit
  `SqlTransaction` (Serializable isolation), reads available stock, and inserts
  the sale inside the same transaction. If any step fails it rolls back, so the
  database can never record a sale that exceeded stock. The BLL still owns the
  business rules (discount, validation) and calls this atomic method.

* **Dependency inversion / testability.** The new `IShopDAL` interface
  abstracts the data layer. `ShopBLL` now takes an `IShopDAL` through its
  constructor (with a default constructor that wires in the real `ShopDAL` for
  the app). In a unit test you can inject a fake:

  ```csharp
  var fakeDal = new Mock<IShopDAL>();        // or a hand-written stub
  var bll = new ShopBLL(fakeDal.Object);     // no real database needed
  ```

* **UI overhaul.** Added a menu bar (File / Actions / Help), a header banner,
  flat teal buttons, and wired-up Expense and Salary panels that previously
  existed only as unplaced controls. A Summary panel shows live totals and the
  net profit/loss. All handlers use try/catch so DB errors show a message
  instead of crashing.

All queries are **parameterized** (no string concatenation), which prevents SQL injection.
