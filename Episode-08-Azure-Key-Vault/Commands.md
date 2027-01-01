# Episode 8 – Secure TastyBite Secrets Using Azure Key Vault 

## Objective

Store sensitive application information in Azure Key Vault and access it securely from the TastyBite App Service.

## 1. Create an Azure Key Vault

1. Open the Azure Portal.
2. Search for **Key Vaults**.
3. Select **Create**.
4. Configure the following details:

| Setting | Value |
|---|---|
| Resource Group | RG-TastyBite |
| Key Vault Name | kv-tastybite-<unique-number> |
| Region | Central India |
| Pricing Tier | Standard |
| Permission Model | Azure role-based access control (RBAC) |
| Soft Delete Retention | 7 days |
| Purge Protection | Enabled |

5. Select **Review + create**.
6. Select **Create**.

## 2. Assign Key Vault Secrets Officer Role to User

1. Open your Azure Key Vault.
2. Navigate to **Access control (IAM)**.
3. Select **Add → Add role assignment**.
4. Search for and select **Key Vault Secrets Officer**.
5. Select **Next**.
6. Under **Assign access to**, select **User, group, or service principal**.
7. Select **Select members**.
8. Search for and select your user account.
9. Select **Review + assign**.
10. Complete the role assignment.

**Note:** This role allows your user account to create, update, and manage secrets in the Key Vault.

## 3. Add a Secret to Key Vault

1. Open the Key Vault.
2. Under **Objects**, select **Secrets**.
3. Select **Generate/Import**.
4. Enter the following details:

| Setting | Value |
|---|---|
| Upload Options | Manual |
| Name | tbsecret |
| Secret Value | Enter your secret value |

5. Select **Create**.

## 4. Enable Managed Identity for App Service

1. Open your TastyBite App Service.
2. Navigate to **Identity**.
3. Open the **System assigned** tab.
4. Ensure the Status is **On**.
5. If it is not enabled, turn it on and select **Save**.

## 5. Grant Key Vault Access to App Service

1. Open your Key Vault.
2. Navigate to **Access control (IAM)**.
3. Select **Add → Add role assignment**.
4. Search for the **Key Vault Secrets User** role.
5. Select the role and proceed.
6. Under **Assign access to**, select **Managed identity**.
7. Select **Select members**.
8. Choose the subscription and select your TastyBite App Service managed identity.
9. Select **Review + assign**.
10. Complete the role assignment.

**Note:** Key Vault Secrets User allows the App Service managed identity to read secrets from Key Vault.

## 6. Configure a Key Vault Reference in App Service

1. Open your TastyBite App Service.
2. Navigate to **Environment variables**.
3. Open **App settings**.
4. Select **Add**.
5. Enter any suitable setting name that matches how your application reads the secret.

**Value:**

```
@Microsoft.KeyVault(SecretUri=https://<key-vault-name>.vault.azure.net/secrets/<secret-name>)
```

Replace the Key Vault name and secret name with your actual values.

6. Select **Apply** or **Save**.

## 7. Verify the Key Vault Reference

1. Return to the App Service **Environment variables** page.
2. Check the Key Vault reference status.
3. Wait for the reference to resolve.
4. Verify that the status changes to green after successful resolution.

**Note:** The secret value is not displayed as plain text in the App Service settings. This is expected because the application retrieves it securely through the Key Vault reference.

## Outcome

Successfully created Azure Key Vault, assigned the Key Vault Secrets Officer role to the user, stored a secret, granted the App Service managed identity permission to read it, and configured a Key Vault reference in the App Service.
