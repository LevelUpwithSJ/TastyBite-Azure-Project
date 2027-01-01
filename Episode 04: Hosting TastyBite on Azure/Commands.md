# Episode 04 – Hosting TastyBite on Azure
 
## Objective

Deploy the locally developed TastyBite application to Azure App Service.

## 1. Application Code Changes

### Comment out localhost-specific URL configuration

Comment out the following line using //

builder.WebHost.UseUrls("http://localhost:5000");


- The hosted application will use its Azure website address instead of depending on the local development address.
- We do not manually replace localhost with the Azure URL.

### Database File Path

Active configuration:

var db = new OrderStore(Path.Combine(app.Environment.ContentRootPath, "tastybite.db"));

Alternative temporary storage configuration (commented):

var db = new OrderStore(Path.Combine(Path.GetTempPath(), "tastybite.db"));

Save the files by pressing `Ctrl + S`.

## 2. Commands Used

Build the application:

```bash
dotnet build
```

Publish the application:

```bash
dotnet publish -c Release -o ./publish
```

## 3. Azure App Service Deployment

1. Install Azure App Service extension in VS Code.
2. Sign in to Azure.
3. Open the publish folder.
4. Right-click and select Deploy to Web App.
5. Select the target Azure Web App.
6. Confirm the deployment.
7. Open the public website URL from Azure Portal.

## 4. Azure Resources Created

- Resource Group
- App Service Plan
- Azure App Service (Web App)

## 5. Outcome

Successfully deployed the TastyBite application to Azure App Service and accessed it using its public Azure website URL.
