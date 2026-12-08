# NTDLS.SqliteDapperWrapper

NTDLS.SqliteDapperWrapper is a lightweight C# wrapper around SQLite (via Microsoft.Data.Sqlite) and [Dapper](https://github.com/DapperLib/Dapper). It gives you a simple, connection-managed interface to a SQLite database while adding a few conveniences on top: executing SQL from embedded resource scripts, passing parameters, building temporary tables from in-memory value lists (a `STRING_SPLIT` replacement), attaching other databases for cross-database joins, and inspecting schema information.

📦 Be sure to check out the NuGet package: https://www.nuget.org/packages/NTDLS.SqliteDapperWrapper

## When to use this package

Consider using NTDLS.SqliteDapperWrapper when:

- **You want Dapper's ergonomics with SQLite without managing connections yourself.** Every call opens a connection, executes, then closes and disposes it — no leaked or forgotten connections.
- **You keep your SQL in `.sql` files** as embedded resources and would rather pass `"MyScript.sql"` than load and inline the text yourself.
- **You need to pass a list of values into a query** (e.g. "give me all rows whose id is in this list"). `CreateTempTableFrom` builds a session-scoped temp table from strings, integers, or objects so you can simply `JOIN` against it.
- **You have multiple SQLite database files** and want to join across them — `Attach` lets you reference another database file by alias inside a query.
- **You need quick schema introspection** — listing tables, indexes, column definitions, or checking whether a table/column/index exists.

## Usage examples

### Creating a factory

A `SqliteManagedFactory` holds a default connection string and manages opening/closing a connection for every operation. A bare file path is accepted and converted to a `Data Source=` connection string automatically.

```csharp
using NTDLS.SqliteDapperWrapper;

// A factory per database file. A plain path works too: new SqliteManagedFactory(".\\databaseFile.db");
var myConnection = new SqliteManagedFactory("Data Source=.\\databaseFile.db");
var myOtherDatabase = new SqliteManagedFactory("Data Source=.\\otherDatabase.db");
```

### Executing statements and queries

Each call below opens a connection, runs the statement, and closes/disposes the connection. The argument may be raw SQL text or the name of an embedded `.sql` resource.

```csharp
// Inline SQL text.
myConnection.Execute("DROP TABLE IF EXISTS Test");

// An embedded resource script ("*.sql" names are loaded automatically).
myConnection.Execute("CreateTestTable.sql");

// Parameterized insert — note that Guid values are supported out of the box.
for (int i = 0; i < 100; i++)
{
    var param = new
    {
        Name = $"Name #{i}",
        Guid = Guid.NewGuid(),
        Description = Guid.NewGuid().ToString()
    };

    myConnection.Execute(
        "INSERT INTO Test (Name, Guid, Description) VALUES (@Name, @Guid, @Description)", param);
}

// Queries return typed results straight from Dapper.
List<TestModel> results = myConnection.Query<TestModel>("SELECT * FROM Test");
```

### Running multi-step work on one connection with `Ephemeral`

`Ephemeral` opens a single connection, hands it to your lambda, and closes/disposes it afterwards — ideal for transactions or sequences of statements that should share one connection.

```csharp
myConnection.Ephemeral(o =>
{
    // Begin a transaction on the shared connection.
    using var tx = o.BeginTransaction();

    try
    {
        for (int i = 0; i < 100; i++)
        {
            var param = new
            {
                Name = $"Name #{i}",
                Guid = Guid.NewGuid(),
                Description = Guid.NewGuid().ToString()
            };

            o.Execute(
                "INSERT INTO Test (Name, Guid, Description) VALUES (@Name, @Guid, @Description)", param);
        }

        tx.Commit();
    }
    catch
    {
        tx.Rollback();
        throw;
    }
});
```

There is also a generic overload that returns a value, plus async variants (`EphemeralAsync`).

### Passing a list of values into a query with a temp table

`CreateTempTableFrom` creates a session-scoped temp table containing your values. This is a simple replacement for `STRING_SPLIT`: just `JOIN` against the temp table. The returned object drops the temp table when disposed.

```csharp
myConnection.Ephemeral(o =>
{
    List<int> ids = [10, 20, 30, 40, 50, 60, 70, 80];

    // Temp table "id_temp" gets a single Value column holding each id.
    // It is dropped automatically when the variable is disposed.
    using var id_temp = o.CreateTempTableFrom("id_temp", ids);

    // Now select only the rows whose Id is in our list.
    var results = o.Query<TestModel>(
        "SELECT * FROM Test INNER JOIN id_temp ON id_temp.Value = Test.Id");

    foreach (var result in results)
    {
        Console.WriteLine($"{result.Id} {result.Name} {result.Description}");
    }
});
```

Overloads exist for `IEnumerable<string>`, `IEnumerable<int>`, and `IEnumerable<T>` where the temp table columns mirror the properties of `T` (all stored as `TEXT`). You can also use the transaction-aware overload to create the temp table inside an existing transaction.

### Bulk-inserting objects via a temp table

Because the generic `CreateTempTableFrom<T>` mirrors your object's properties, you can stage a whole list of records and bulk-copy it with a single `INSERT ... SELECT`.

```csharp
// Build some records in memory.
var values = new List<TestParamModel>();
for (int i = 0; i < 100; i++)
{
    values.Add(new TestParamModel
    {
        Name = $"Name #{i}",
        Guid = Guid.NewGuid(),
        Description = Guid.NewGuid().ToString()
    });
}

myOtherDatabase.Ephemeral(o =>
{
    // Temp table "temp_values" gets one column per property of TestParamModel.
    using var temp_values = o.CreateTempTableFrom("temp_values", values);

    // Bulk copy from the temp table into the real table.
    o.Execute("INSERT INTO Test (Name, Guid, Description) SELECT Name, Guid, Description FROM temp_values");
});
```

### Joining across two database files with `Attach`

`Attach` attaches another database file (from the same directory as the current one) under an alias so you can reference its tables in queries. The returned object detaches the database when disposed.

```csharp
myConnection.Ephemeral(o =>
{
    // Attach ".\\otherDatabase.db" under the alias "MyOtherDatabase".
    // It is detached automatically when the variable is disposed.
    using var otherDatabase = o.Attach("otherDatabase.db", "MyOtherDatabase");

    // Cross-database join: Test lives in both databases.
    var results = o.Query<JoinedModel>(
        "SELECT A.Id, A.Name AS NameA, B.Name AS NameB " +
        "FROM Test AS A INNER JOIN MyOtherDatabase.Test AS B ON A.Id = B.Id");

    foreach (var result in results)
    {
        Console.WriteLine($"{result.Id} {result.NameA} {result.NameB}");
    }
});
```

An async variant, `AttachAsync`, is also available.

### Inspecting the schema

Both `SqliteManagedFactory` and `SqliteManagedInstance` expose helpers for schema introspection:

```csharp
// List all tables in the database.
List<TableInfo> tables = myConnection.GetTables();

// List indexes, either for one table or for the whole database.
List<IndexInfo> indexesForTable = myConnection.GetIndexes("Test");
List<IndexInfo> allIndexes = myConnection.GetIndexes();

// Column-level details for a table (name, type, NOT NULL, default, primary key).
List<TableSchemaInfo> schema = myConnection.GetTableSchema("Test");

// Quick existence checks.
bool hasTable = myConnection.DoesTableExist("Test");
bool hasColumn = myConnection.DoesColumnExist("Test", "Name");
bool hasIndex = myConnection.DoesIndexExist("Test", "IX_Test_Name");
```

## Custom ordering and paging

Scripts can contain special comment blocks that are replaced at runtime with an `ORDER BY` clause and/or a `LIMIT ... OFFSET` clause, based on an order-by field name, sort direction, page size, and page number supplied by the caller. Because the blocks are SQL comments, the script still runs as-is in the `sqlite3` shell or any other tool.

### Example script

The examples in this section use this script, embedded in the project as `Scripts/MenuItems.sql`:

```sql
SELECT
	[Id] as [Id],
	[Name] as [Name],
	[Link] as [Link],
	[Ordinal] as [Ordinal]
FROM
	[MenuItem]
WHERE
	[ParentId] = @ParentId
/* CUSTOM_ORDER::
Id {tiebreaker}
Name
Link: Link, Name
Position: Ordinal {default}
::CUSTOM_ORDER */
/* CUSTOM_PAGING::
DefaultPageSize: 25
MaxPageSize: 100
::CUSTOM_PAGING */
```

### Querying a page or a sorted list

```csharp
public class MenuItem
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Link { get; set; } = string.Empty;
    public int Ordinal { get; set; }
}

// One page plus the total row count: applies CUSTOM_ORDER and CUSTOM_PAGING, and runs a COUNT(*).
PagedResult<MenuItem> page = await myConnection.QueryPageAsync<MenuItem>(
    "Scripts/MenuItems.sql", new { ParentId = 5 },
    orderByFieldName: "Name", orderByDirection: "desc", pageSize: 20, pageNumber: 3);

Console.WriteLine($"Page {page.PageNumber} of {page.TotalPages} ({page.TotalCount} rows)");
foreach (var item in page.Items)
{
    Console.WriteLine($"{item.Id} {item.Name}");
}

// The script's defaults: ordered by Position (Ordinal), 25 rows per page, first page.
PagedResult<MenuItem> firstPage = await myConnection.QueryPageAsync<MenuItem>(
    "Scripts/MenuItems.sql", new { ParentId = 5 }, null, null, null, null);

// Every row in the requested order: applies CUSTOM_ORDER and removes CUSTOM_PAGING.
List<MenuItem> all = await myConnection.QuerySortedAsync<MenuItem>("Scripts/MenuItems.sql", new { ParentId = 5 }, "Link", "asc");

// The first 5 rows in the default order.
List<MenuItem> top5 = await myConnection.QuerySortedAsync<MenuItem>("Scripts/MenuItems.sql", new { ParentId = 5 }, null, null, top: 5);
```

- **`QueryPage` / `QueryPageAsync`** run two statements on one connection (and inside the current transaction, if any): a `SELECT COUNT(*)` over the script with its custom blocks removed, then the requested page. The page query is skipped when the page is past the last row. The script must contain a `CUSTOM_PAGING` block.
- **`QuerySorted` / `QuerySortedAsync`** return all rows, or the first `top` rows when `top` is supplied. `top` is not limited by `MaxPageSize`, but it needs an `ORDER BY` (a `{default}` line or an order-by field).
- Pass `null` for the field, direction, page size, or page number to use the script's defaults, and `null` for the parameters if the script has none.
- All four methods exist on both `SqliteManagedFactory` and `SqliteManagedInstance`, synchronous and `...Async`.

`PagedResult<T>` has `Items`, `PageNumber`, `PageSize`, `TotalCount`, `TotalPages`, `HasPreviousPage`, and `HasNextPage`.

For the row count, the script is wrapped as `SELECT COUNT(*) FROM (<script>) AS [__CountSource]`, so a paged script must be a single `SELECT` statement (no CTE, no `ORDER BY` outside the blocks). A trailing semicolon is allowed; it is removed for the count.

If you build your own queries, the transforms are also public: `ScriptHelpers.TransposeOrderby`, `ScriptHelpers.TransposePaging`, `ScriptHelpers.TransposeOrderbyAndPaging`, and `ScriptHelpers.RemoveCustomBlocks`. They write the paging values into the SQL as literals, while `QueryPage` passes them as the `@__PageOffset` / `@__PageSize` parameters so every page uses the same SQL text.

### Block syntax

Block tags are case-insensitive and tolerate any spacing or line breaks around them, so all of these are equivalent:

```sql
/* CUSTOM_ORDER:: ... ::CUSTOM_ORDER */

/*
CUSTOM_ORDER::
...
::CUSTOM_ORDER
*/

/*CUSTOM_ORDER:: ... ::CUSTOM_ORDER*/
```

Inside either block, blank lines and lines starting with `--` are ignored.

### Custom ordering (`CUSTOM_ORDER`)

Every line has the same shape — a field name, optionally the column(s) to sort by, and optionally markers at the end:

```
Field[: Column, Column...] {marker} {marker}
```

| Line | Meaning |
| --- | --- |
| `Id` | Field `Id` sorts by column `Id`. |
| `Position: Ordinal` | Field `Position` sorts by column `Ordinal`. |
| `Link: Link, Name` | Several columns; the requested direction is applied to each. |
| `Recent: CreatedDate DESC, Id` | A column with its own `ASC`/`DESC` keeps it; the others get the requested direction. |
| `Name: [First Name]` | Columns may be bracketed, qualified (`p.FirstName`), or expressions (`COALESCE(Nick, FirstName)`). |

Markers use curly braces, so they never clash with `[bracketed]` column names:

| Marker | Meaning |
| --- | --- |
| `{default}` | This line is used when the caller requests no field. |
| `{default desc}` / `{default asc}` | The same, with its own direction when the caller requests none. |
| `{tiebreaker}` | This line's columns are appended to every `ORDER BY` (unless already in it) so rows with equal sort values page in a stable order. Use a unique column, or columns that are unique together (`Key: TenantId, Id {tiebreaker}`). |

Markers go at the end of the line, in any order, and can be combined: `Id {default desc} {tiebreaker}` sorts by `Id` when no field is requested and also keeps every other sort stable. A line with a marker is still a field the caller can request.

With the [example script](#example-script):

| Requested field / direction | Block is replaced with |
| --- | --- |
| `Name` / `asc` | `ORDER BY Name ASC, Id ASC` |
| `link` / `desc` | `ORDER BY Link DESC, Name DESC, Id DESC` (field names are case-insensitive) |
| `Id` / `desc` | `ORDER BY Id DESC` (the tie-breaker is already present) |
| *(none)* / *(none)* | `ORDER BY Ordinal ASC, Id ASC` (the `{default}` line) |
| `Ordinal` / `asc` | Throws — the field is named `Position`, not `Ordinal` |

The clauses are shown on one line here; the generated SQL puts each column on its own line.

Rules:

- Field names are matched case-insensitively. A requested field that isn't listed throws an exception — callers can only sort by what the script allows, so a user-supplied field name never ends up in the SQL text.
- Direction is `DESC` only when `desc` is requested; otherwise `ASC`. If no direction is requested, the `{default asc|desc}` direction is used, then `ASC`. The tie-breaker uses the same direction.
- If no field is requested and no line is marked `{default}`, the block is removed and no `ORDER BY` is emitted.
- Marker names are case-insensitive and tolerate extra spaces (`{ Default  DESC }`). These throw an exception: an unknown marker (e.g. a typo like `{defualt}`), a marker anywhere but the end of the line (`{default} Name`), a marker with no field or column before it (`Name: {default}`), the same marker twice on a line, more than one `{default}` or `{tiebreaker}` line in a block, or a line that can't be parsed.
- A marker written with square brackets after a field or column (`Name [default]`) throws with a hint to use `{default}`. A bracketed column on its own or after `:` or `,` is still a column, so `Def: [Default]` sorts by a column named `Default`.

### Custom paging (`CUSTOM_PAGING`)

The block is replaced with `LIMIT {pageSize} OFFSET {(pageNumber - 1) * pageSize}`. It accepts two optional settings:

| Setting | Meaning |
| --- | --- |
| `DefaultPageSize: 25` | Page size used when the caller doesn't supply one. |
| `MaxPageSize: 100` | Largest page size a caller may request; anything larger throws an exception. |

With the [example script](#example-script):

| Requested page size / page number | Block is replaced with |
| --- | --- |
| `10` / `2` | `LIMIT 10 OFFSET 10` |
| *(none)* / `3` | `LIMIT 25 OFFSET 50` (uses `DefaultPageSize`) |
| *(none)* / *(none)* | `LIMIT 25 OFFSET 0` (page number defaults to 1) |
| `500` / `1` | Throws — exceeds `MaxPageSize` |

`ScriptHelpers.TransposePaging` writes these values as shown; `QueryPage` uses `@__PageOffset` and `@__PageSize` parameters in their place.

Rules:

- Page numbers are 1-based. A page size below 1 or a page number below 1 throws an exception.
- If no page size is requested and the block has no `DefaultPageSize`, the block is removed and all rows are returned (`QueryPage` throws instead, since it needs a page size).
- An empty block (`/* CUSTOM_PAGING:: ::CUSTOM_PAGING */`) is valid: paging then happens only when the caller supplies a page size.
- SQLite allows `LIMIT/OFFSET` without an `ORDER BY`, but then the rows on each page are not guaranteed. Place the paging block after your `ORDER BY` or after a `CUSTOM_ORDER` block that has a `{default}` line, so an `ORDER BY` is always present when paging is applied.

## License

[MIT](https://choosealicense.com/licenses/mit/)
