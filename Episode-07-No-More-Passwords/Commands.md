# Episode 7 – No More Passwords 

## Objective

Configure Managed Identity for the TastyBite App Service to connect to Azure SQL Database without storing SQL usernames and passwords.

## 1. Enable System-Assigned Managed Identity

1. Open the Azure Portal.
2. Navigate to the TastyBite App Service.
3. Under **Settings**, select **Identity**.
4. Open the **System assigned** tab.
5. Change the Status to **On**.
6. Select **Save**.
7. Confirm the changes.

The App Service now has its own managed identity.

## 2. Configure Microsoft Entra ID Administrator

1. Open your Azure SQL Server in the Azure Portal.
2. Navigate to **Microsoft Entra ID**.
3. Select **Set admin**.
4. Choose your user account as the Microsoft Entra administrator.
5. Select **Save**.

## 3. Create a Database User for the App Service

1. Open the Azure SQL Database Query Editor.
2. Sign in using the Microsoft Entra administrator account configured in the previous step.
3. Execute the following SQL commands:

``` id="r3k2jm"
CREATE USER [<your-web-app-name>]
FROM EXTERNAL PROVIDER;

GRANT SELECT, INSERT
ON dbo.Orders
TO [<your-web-app-name>];
```

Replace `<your-web-app-name>` with the name of your TastyBite App Service.

## 4. Update the SQL Connection String

1. Open your App Service in the Azure Portal.
2. Navigate to **Environment variables**.
3. Open **App settings**.
4. Find the existing SQL connection string setting.
5. Replace its value with the following:

``` id="w7j3px"
Server=tcp:<sql-server-name>.database.windows.net,1433;Initial Catalog=<database-name>;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Authentication=Active Directory Managed Identity;
```

Replace the SQL Server name and database name with your actual values.

Save the changes.

## 5. Update the Project Packages

Open the project file (`.csproj`) in VS Code.

Add the following package references:

``` id="b8p4qy"
<PackageReference Include="Microsoft.Bcl.Cryptography" Version="11.0.0-rc.3.26522.148" />
<PackageReference Include="Microsoft.Data.SqlClient.Extensions.Azure" Version="8.0.0" />
```

Save the file.

## 6. Clean and Restore the Project

Run the following commands in the terminal, one by one:

``` id="c4n6sz"
dotnet clean
```

``` id="d2m5vk"
dotnet restore
```

## 7. Build the Application

``` id="f6q9jw"
dotnet build
```

Ensure the build completes successfully.

## 8. Publish the Application

``` id="h3t8rx"
dotnet publish -c Release -o ./publish
```

## 9. Deploy the Application

1. Open the `publish` folder.
2. Use the Azure App Service extension in VS Code.
3. Right-click the publish folder and select **Deploy to Web App**.
4. Select your TastyBite App Service.
5. Confirm the deployment.
6. Open the public website URL.

## 10. Test the Application

1. Open the TastyBite website.
2. Place a test order.
3. Open the orders page.
4. Verify that the order is displayed.
5. Check the Azure SQL Database to confirm that the order is stored successfully.

## Outcome

Successfully configured System-Assigned Managed Identity for the TastyBite App Service and connected to Azure SQL Database without using SQL username and password credentials.
