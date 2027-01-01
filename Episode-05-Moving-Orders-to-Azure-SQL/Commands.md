# Episode 5 – Moving TastyBite Orders to Azure SQL
 
## Objective

Move TastyBite order data from the local SQLite database to Azure SQL Database.

## 1. Create the Orders Table

Open the Azure SQL Database Query Editor and execute:

```
CREATE TABLE Orders
(
    Id BIGINT IDENTITY(101,1) PRIMARY KEY,
    Items NVARCHAR(500) NOT NULL,
    Total INT NOT NULL,
    CreatedAt NVARCHAR(30) NOT NULL
);
```

To verify the orders stored in the table, execute:

```
SELECT * FROM Orders ORDER BY Id DESC;
```

## 2. Update the Application Package

Open the project file (`.csproj`) in VS Code.

Remove the SQLite package reference:

```
<PackageReference Include="Microsoft.Data.Sqlite" Version="10.0" />
```

Add the SQL Client package reference:

```
<PackageReference Include="Microsoft.Data.SqlClient" Version="8.0.0*" />
```

Save the file and run:

```
dotnet restore
```

## 3. Update Program.cs

Open `Program.cs`.

Comment out the existing local database configuration and add the Azure SQL connection string configuration:

```
var connectionString =
    builder.Configuration.GetConnectionString("TastyBiteSql")
    ?? throw new InvalidOperationException("Database connection string not configured.");

var db = new OrderStore(connectionString);
```

Save the file.

## 4. Update OrderStore.cs

Replace the existing `OrderStore.cs` code with the following:

```
using Microsoft.Data.SqlClient;

namespace TastyBite;

public record Order(long Id, string Items, int Total, string CreatedAt);

public class OrderStore
{
    private readonly string _connectionString;

    public OrderStore(string connectionString)
    {
        _connectionString = connectionString;
    }

    private SqlConnection Open()
    {
        var connection = new SqlConnection(_connectionString);
        connection.Open();
        return connection;
    }

    public long Add(string items, int total)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();

        command.CommandText = """
            INSERT INTO Orders (Items, Total, CreatedAt)
            OUTPUT INSERTED.Id
            VALUES (@items, @total, @at);
            """;

        command.Parameters.AddWithValue("@items", items);
        command.Parameters.AddWithValue("@total", total);
        command.Parameters.AddWithValue(
            "@at",
            DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"));

        return Convert.ToInt64(command.ExecuteScalar());
    }

    public List<Order> All()
    {
        using var connection = Open();
        using var command = connection.CreateCommand();

        command.CommandText =
            "SELECT Id, Items, Total, CreatedAt FROM Orders ORDER BY Id DESC;";

        using var reader = command.ExecuteReader();

        var orders = new List<Order>();

        while (reader.Read())
        {
            orders.Add(new Order(
                reader.GetInt64(0),
                reader.GetString(1),
                reader.GetInt32(2),
                reader.GetString(3)
            ));
        }

        return orders;
    }
}
```

Save the file.

## 5. Build the Application

Run the following command in the terminal:

```
dotnet build
```

Ensure the build completes successfully.

## 6. Configure the Azure SQL Connection String

1. Open the Azure Portal.
2. Navigate to your App Service.
3. Under **Settings**, open **Environment variables**.
4. Go to **App settings** and select **Add**.
5. Enter the following details.

**Name:**

```
ConnectionStrings__TastyBiteSql
```
**Note:** Use a double underscore (`__`) between `ConnectionStrings` and `TastyBiteSql` in the app setting name. This maps the environment variable to the `ConnectionStrings:TastyBiteSql` configuration key used by `GetConnectionString("TastyBiteSql")` in `Program.cs`.
**Value:**

```
Server=tcp:<server-name>.database.windows.net,1433;Initial Catalog=<database-name>;Persist Security Info=False;User ID=<sql-username>;Password=<your-password>;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;
```

Replace the placeholders with your actual SQL Server name, database name, SQL username, and password.

Save the changes and restart the App Service if required.

## 7. Publish the Application

Return to the project folder in VS Code and run:

```
dotnet publish -c Release -o ./publish
```

## 8. Deploy the Application

1. Open the `publish` folder.
2. Use the Azure App Service extension in VS Code.
3. Right-click the publish folder and select **Deploy to Web App**.
4. Select your target Azure Web App.
5. Confirm the deployment.
6. Open the public website URL and test the application.

## 9. Verify Orders in Azure SQL

Place a test order through the TastyBite website.

Open the Azure SQL Database Query Editor and execute:

```
SELECT * FROM Orders ORDER BY Id DESC;
```

Verify that the newly placed order appears in the Orders table.

## Outcome

Successfully connected TastyBite to Azure SQL Database and moved order storage from the local SQLite database to Azure SQL.
