# Lab 01: Hosting a Static Website in Azure

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)


**Author:** Howells Ekwueme

## 🎥 Watch Me Complete This Lab Here!
👉 [![Watch the video](<img width="1225" height="569" alt="Lab1_thumbnail" src="https://github.com/user-attachments/assets/3f97f191-91df-421a-bc1e-88bfefe91885" />
)](<https://loom.com/share/ab204a2a12d34d48ab03b5030730259d>)



## 📌 Overview

This lab deploys a public website using the static website feature of Azure Blob Storage. There are no servers to build or patch: Azure runs the infrastructure, and I supply the content.

**Skills demonstrated**

- Organizing Azure resources with a resource group
- Creating and configuring a storage account
- Enabling static website hosting (PaaS, serverless)
- Publishing and validating web content
- Cleaning up resources to control cost

## Business Problem and Solution

**Problem:** An organization needs to publish web content, such as a product page, event site or documentation portal, quickly, affordably and reliably without running its own servers.

**Solution:** Azure Blob Storage static website hosting serves the content from a managed platform.

| Business need | How this solution helps |
|---|---|
| Control cost | No virtual machine runs around the clock; charges are mainly for storage, operations and outbound data. |
| Launch quickly | Enabling one setting and uploading a file puts a page online. |
| Reduce maintenance | Azure patches and runs the underlying platform. |
| Handle growth | Traffic increases can be absorbed without adding servers. |
| Reduce attack surface | There is no server operating system to secure, though account access and content still need protection. |

**Limitations:** This approach serves static content only (HTML, CSS, JavaScript and images). Features such as logins or payments need other services, for example Azure Functions and a database. A production site would likely also need a custom domain, caching, monitoring and possibly geo-redundant storage, because LRS keeps copies in a single datacenter.

## Architecture

```mermaid
flowchart LR
    User([User's browser])

    subgraph Azure["Azure subscription"]
        subgraph RG["Resource group: rg-lab01-yourname (East US)"]
            subgraph SA["Storage account: stlab01yourname (Standard, LRS)"]
                Endpoint["Static website endpoint<br/>*.web.core.windows.net"]
                Web[("$web container<br/>index.html")]
            end
        end
    end

    Admin([Administrator])

    User -- "1. HTTPS request" --> Endpoint
    Endpoint -- "2. Reads file" --> Web
    Endpoint -- "3. Returns page" --> User
    Admin -. "Configures and uploads via Azure Portal" .-> SA
```

The storage account's public endpoint receives the request, reads the file from the `$web` container, and returns it to the browser.

## Prerequisites

- An active Azure subscription (Free Tier is fine)
- Permission to create resource groups and storage accounts
- A text editor, such as VS Code, Notepad or TextEdit

## Resource Naming

Replace `yourname` with your own identifier.

| Resource | Value |
|---|---|
| Resource group | `rg-lab01-yourname` |
| Storage account | `stlab01yourname` |
| Region | East US |

> Storage account names must be globally unique, 3–24 characters, and contain only lowercase letters and numbers.

## Implementation

### 1. Create the resource group

1. Sign in to the [Azure Portal](https://portal.azure.com).
   <img width="1260" height="563" alt="1_Storage Accounts Search " src="https://github.com/user-attachments/assets/3f63d0bb-3706-4ae7-a532-6ff97380243b" />

2. Search for **Resource groups** and select **+ Create**.
   <img width="776" height="602" alt="2_Storage acct Project details" src="https://github.com/user-attachments/assets/ceb7ca3b-ad16-4d31-971b-9d6463d25b33" />

3. Choose your subscription, enter `rg-lab01-yourname`, and select **(US) East US**.

4. Select **Review + create**, then **Create**.

### 2. Create the storage account
<img width="1245" height="409" alt="3_Storage Account created" src="https://github.com/user-attachments/assets/1ab57d15-c2a4-48f8-8250-1cc40a6ff8b1" />

1. Search for **Storage accounts** and select **+ Create**.

2. On the **Basics** tab, enter:
   <img width="776" height="602" alt="2_Storage acct Project details" src="https://github.com/user-attachments/assets/cd9c3d57-5083-4b83-9dff-6ce0dbb91c46" />


    - **Resource group:** `rg-lab01-yourname`
   - **Storage account name:** `stlab01yourname`
   - **Region:** (US) East US
   - **Performance:** Standard
   - **Redundancy:** Locally-redundant storage (LRS)

4. Select **Review + create**, then **Create** once validation passes.

5. Select **Go to resource**.

### 3. Enable static website hosting
<img width="1264" height="535" alt="4_Static Website" src="https://github.com/user-attachments/assets/14768c0b-7c52-4b88-a890-31d52afe7fd2" />

1. In the storage account menu, under **Data management**, select **Static website**.

2. Set it to **Enabled**.

3. Set **Index document name** to `index.html`.

4. Set **Error document path** to `404.html`.

5. Select **Save**, then copy the **Primary endpoint** URL.

<img width="1251" height="533" alt="5_Enabling the Static website" src="https://github.com/user-attachments/assets/10249f7e-90d8-4f50-8743-2e081c26ee94" />

### 4. Create the website file

Save the following as `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: [Your Name]</p>
</body>
</html>
```
<img width="1038" height="548" alt="8_Sample Index html file" src="https://github.com/user-attachments/assets/4c88e2ef-c5e3-4537-9f4b-96b376428fc8" />

**Optional:** create a simple `404.html` to serve as a custom error page.

### 5. Upload the content

<img width="1245" height="470" alt="6_Containers_Web" src="https://github.com/user-attachments/assets/22186e00-8913-4854-b218-7b67bbdca1cd" />

1. In the storage account menu, under **Data storage**, select **Containers**.

2. Open the `$web` container, which Azure created automatically.

3. Select **Upload**, choose `index.html` (and `404.html` if you made one), then select **Upload**.

   
<img width="924" height="379" alt="7_Index html file" src="https://github.com/user-attachments/assets/7c57b93b-0c92-45b5-8259-144787d1d173" />

## Validation

Open the Primary endpoint URL in a new browser tab.

**Expected result:** the page displays "Hello from the Cloud!"

<img width="1045" height="305" alt="9_Static Website endpoint" src="https://github.com/user-attachments/assets/8ce7a9c7-1a16-4559-b4ca-1a44fa939438" />


## Security Considerations

- **Everything in `$web` is public** through the website endpoint. Never upload secrets, keys or private data there.
- **The website endpoint has no authentication**, even if anonymous blob access is disabled on the account.
- **Keep "Secure transfer required" enabled** so the site is served only over HTTPS.
- **Limit who can change content** by granting least-privilege Azure roles.
- **For production**, consider a CDN such as Azure Front Door (custom domain, caching, web application firewall) and enable logging.

## Troubleshooting

| Issue | Resolution |
|---|---|
| "404 - The requested content does not exist" | Confirm the file is named exactly `index.html` (case-sensitive) and is in the `$web` container. |
| "Storage account name is already taken" | Add numbers to the name, for example `stlab01yourname99`. |





