# Episode 6 – Making TastyBite's Database Private

## Objective 

Secure the connection between the TastyBite App Service and Azure SQL Database using private networking.

## 1. Upgrade the App Service Plan

1. Open the Azure Portal.
2. Navigate to the TastyBite App Service.
3. Under **App Service Plan**, open the plan.
4. Change the pricing tier from **Free (F1)** to **Basic (B1)**.
5. Apply the changes.

**Note:** The Basic B1 plan has a recurring cost. Review the pricing before upgrading.

## 2. Create a Virtual Network

1. Search for **Virtual networks** in the Azure Portal.
2. Select **Create**.
3. Configure the following details:

| Setting | Value |
|---|---|
| Resource Group | RG-TastyBite |
| Virtual Network Name | vnet-tastybite |
| Region | Same region as your App Service |
| Address Space | 10.20.0.0/16 |

4. Select **Review + create**.
5. Select **Create**.

## 3. Create the App Service Integration Subnet

1. Open the virtual network `vnet-tastybite`.
2. Select **Subnets**.
3. Select **Add subnet**.
4. Enter the following details:

| Setting | Value |
|---|---|
| Subnet Name | snet-appservice |
| Subnet Address Range | 10.20.1.0/26 |
| Subnet Delegation | Microsoft.Web/serverFarms |

5. Save the subnet configuration.

## 4. Configure VNet Integration for App Service

1. Open the TastyBite App Service.
2. Under **Networking**, find **VNet Integration**.
3. Select **Add VNet**.
4. Select the virtual network `vnet-tastybite`.
5. Select the subnet `snet-appservice`.
6. Confirm the integration.

## 5. Create a Private Endpoint for Azure SQL

1. Open your Azure SQL Database or SQL Server resource in the Azure Portal.
2. Navigate to **Networking** or **Private endpoint connections**.
3. Select **Create private endpoint**.
4. Select the same resource group and region as your virtual network.
5. Select the SQL Server resource as the target.
6. Select the virtual network `vnet-tastybite`.
7. Select the SQL private endpoint subnet created for this purpose.
8. Complete the private endpoint creation.

## 6. Configure Private DNS

1. During private endpoint creation, configure the private DNS integration.
2. Select or create the private DNS zone:

`privatelink.database.windows.net`

3. Link the private DNS zone to `vnet-tastybite`.
4. Complete the configuration.

## 7. Disable Public Network Access for Azure SQL

1. Open your Azure SQL Server.
2. Navigate to **Networking**.
3. Find **Public network access**.
4. Disable public network access.
5. Save the changes.

## 8. Test the Application

1. Open the TastyBite website using its public Azure App Service URL.
2. Place a test order.
3. Open the orders page and verify that the order is displayed.
4. Check the Azure SQL Database to confirm that the order is stored successfully.

## Outcome

Successfully configured private networking between the TastyBite App Service and Azure SQL Database using VNet Integration and a SQL Private Endpoint.
