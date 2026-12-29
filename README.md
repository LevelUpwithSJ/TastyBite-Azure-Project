# TastyBite – Azure Infrastructure Project

A hands-on Azure Infrastructure project that demonstrates how to build, deploy, secure, and monitor a real-world web application using Microsoft Azure.

## Project Overview

TastyBite is a small online food business that wants to accept customer orders through its website.

In this project, we take TastyBite from a locally running application to a cloud-hosted solution on Microsoft Azure.

Instead of learning Azure services only through theory, we explore each service through practical implementation and connect it to a real business requirement.

## Project Architecture

The project follows this implementation journey:

1. Build the TastyBite application locally.
2. Host the application on Azure App Service.
3. Move order data to Azure SQL Database.
4. Secure database connectivity using VNet Integration and a Private Endpoint.
5. Configure Managed Identity to avoid SQL username and password authentication.
6. Store application secrets in Azure Key Vault.
7. Monitor application activity using Application Insights.

## Azure Services Covered

- Azure Resource Group
- Azure App Service
- Azure App Service Plan
- Azure SQL Database
- Azure Virtual Network
- Subnets and VNet Integration
- Azure Private Endpoint
- Azure Private DNS Zone
- Microsoft Entra ID
- Managed Identity
- Azure Key Vault
- Azure Application Insights
- Log Analytics and KQL

## Episode Roadmap

| Episode | Topic | What You Will Learn |
|---|---|---|
| 01 | Meet TastyBite | Understand the business scenario and project requirements. |
| 02 | How Website Works | Understand the basic working flow of a website. |
| 03 | Building TastyBite Application | Build and run the application locally using .NET. |
| 04 | Hosting TastyBite on Azure | Deploy the application to Azure App Service. |
| 05 | Moving TastyBite Orders to Azure SQL | Configure Azure SQL Database and connect the application. |
| 06 | Making TastyBite's Database Private | Configure VNet Integration and a SQL Private Endpoint. |
| 07 | No More Passwords | Use Managed Identity for secure database authentication. |
| 08 | Secure TastyBite Secrets Using Azure Key Vault | Store secrets securely and configure Key Vault references. |
| 09 | Monitor TastyBite Using Application Insights | Monitor application requests and response times using KQL. |

## Repository Structure

``` id="v8q2jm"
TastyBite-Azure-Project/
│
├── Episode-01-Meet-TastyBite/
│   └── README.md
│
├── Episode-02-How-Website-Works/
│   └── README.md
│
├── Episode-03-Building-TastyBite-Application/
│   ├── TastyBite.zip
│   └── Commands.md
│
├── Episode-04-Hosting-TastyBite-on-Azure/
│   └── Commands.md
│
├── Episode-05-Moving-Orders-to-Azure-SQL/
│   └── Commands.md
│
├── Episode-06-Making-Database-Private/
│   └── Commands.md
│
├── Episode-07-No-More-Passwords/
│   └── Commands.md
│
├── Episode-08-Azure-Key-Vault/
│   └── Commands.md
│
└── Episode-09-Application-Insights/
    └── Commands.md
```

## Learning Outcomes

By completing this project, you will gain practical experience in:

- Deploying a .NET application to Azure.
- Configuring Azure App Service and Azure SQL Database.
- Connecting applications to cloud databases.
- Implementing private network connectivity.
- Using Managed Identity for passwordless authentication.
- Managing application secrets using Azure Key Vault.
- Monitoring application performance using Application Insights.
- Writing basic KQL queries to analyze application requests.

## Who Is This Project For?

This project is useful for:

- Beginners learning Azure Infrastructure.
- Aspiring Azure Cloud Engineers.
- Azure Administrators and Delivery Engineers.
- Anyone interested in practical Azure implementation.

## YouTube Video Series

Follow the complete TastyBite Azure project series:

**YouTube Playlist:** [Add your YouTube playlist link here]

## Important Note

This is a learning and demonstration project. Azure services and pricing tiers are selected for practical implementation and may differ from production recommendations.

Always review Azure pricing before creating or upgrading resources.

## Author

Created as a hands-on Azure Infrastructure learning project.

If you find this project useful, feel free to ⭐ the repository!
